# Especificación Técnica Detallada - Pipeline DSP

**Objetivo:** Definir rangos, límites, fórmulas y estrategias numéricas para cada bloque

---

## PARÁMETROS GLOBALES

### Sample Rate y Timing
```
FS = 16000 Hz (sample rate)
T_sample = 62.5 μs (periodo)
Nyquist = 8000 Hz

Justificación FS = 16 kHz:
- Suficiente para habla (ancho banda 300-6000 Hz típico)
- Menor que audio "hi-fi" (44.1/48 kHz) → reduce coste computacional
- Mayor que telefonía (8 kHz) → mejor calidad, margen para filtros anti-aliasing
```

### Representación Numérica
```
Float32 interno:
  - Rango: ±3.4e38 (práctica: -1.0 a +1.0 normalizado)
  - Precisión: ~7 dígitos decimales
  - Denormal threshold: |x| < 1.175e-38 (flush-to-zero activo)

Preparación para Fixed-Point:
  - Q15: 16-bit signed, rango ±1.0 (resolución 1/32768 ≈ 30 μV @ 1V ref)
  - Q31: 32-bit signed, rango ±1.0 (resolución 1/2.1e9 ≈ 0.5 nV @ 1V ref)
  - Overflow protection: saturación en cada etapa
```

### Headroom Strategy
```
Stage                     Target Level    Headroom     Rationale
─────────────────────────────────────────────────────────────────────
Input (ADC)               -12 dBFS        12 dB        Margen para transitorios
Post-PreGain              -6 dBFS         6 dB         Pre-compressor
Post-EQ                   -6 dBFS         6 dB         (EQ puede boost)
Post-Compressor           -3 dBFS         3 dB         Pre-limiter
Post-Limiter              -1 dBFS         1 dB         Final safety
Output (DAC)              -0.5 dBFS       0.5 dB       Hard-clip margin
```

---

## [1] INPUT_SAFETY - ESPECIFICACIÓN

### Inputs/Outputs
```
Input:  x_in     (float, sin restricciones formales)
Output: x_safe   (float, garantizado: finito, |x| ≤ 2.0)
```

### Algoritmo Detallado
```python
# Paso 1: Denormal flush
if abs(x_in) < DENORMAL_THRESHOLD:
    x_in = 0.0
    denormal_count += 1

# Paso 2: NaN/Inf detection
if isnan(x_in) or isinf(x_in):
    x_safe = 0.0  # Reemplazo seguro
    nan_count += 1
    # Opcional: trigger warning flag
else:
    x_safe = x_in

# Paso 3: Pre-clip detection (warning, no modifica señal)
if abs(x_safe) > PRE_CLIP_THRESHOLD:
    pre_clip_count += 1

# Paso 4: Histórico (opcional, para discontinuity detection)
discontinuity = abs(x_safe - x_prev) > DISCONTINUITY_THRESHOLD
if discontinuity:
    discontinuity_count += 1

x_prev = x_safe
return x_safe
```

### Parámetros y Constantes
```
DENORMAL_THRESHOLD    = 1e-20  (float32: 1.175e-38, pero usamos margen)
PRE_CLIP_THRESHOLD    = 0.95   (warning si señal muy cercana a ±1.0)
DISCONTINUITY_THRESHOLD = 0.5  (detección de saltos > 0.5 entre samples)
```

### Estado Interno
```c
struct InputSafetyState {
    float x_prev;
    uint32_t denormal_count;
    uint32_t nan_count;
    uint32_t pre_clip_count;
    uint32_t discontinuity_count;
};
```

### Coste Computacional
```
Operaciones por sample:
- 1 abs (denormal check)
- 1 comparison (denormal)
- 1 isnan + 1 isinf (NaN/Inf check) → típicamente 2 ops en hardware
- 1 abs + 1 comparison (pre-clip)
- 1 subtraction + 1 abs + 1 comparison (discontinuity)
- 1 assignment (x_prev update)

TOTAL: ~8-10 ops (mayormente comparaciones, muy rápido)
```

---

## [2] PRE_GAIN & AGC_FRONTEND - ESPECIFICACIÓN

### Inputs/Outputs
```
Input:  x_safe (float)
Output: x_gained (float)
```

### Parámetros Controlables
```
pregain_db:        [-20.0, +20.0] dB    (default: 0.0 dB)
agc_enabled:       bool                 (default: true)
agc_threshold_db:  [-40.0, -20.0] dB    (default: -30.0 dB)
agc_time_constant: [50.0, 1000.0] ms    (default: 200.0 ms)
agc_max_gain_db:   [0.0, +30.0] dB      (default: +20.0 dB)
```

### Algoritmo Detallado

#### Paso 2.1: Smoothing de pregain (anti-zipper)
```python
# Conversión dB → linear
target_gain_linear = 10^(pregain_db / 20)

# Smoothing exponencial
alpha_gain = 1.0 - exp(-2.2 / (smoothing_time_ms * FS / 1000))
current_gain = alpha_gain * target_gain_linear + (1 - alpha_gain) * current_gain_prev

# Aplicar ganancia
x_pregained = x_safe * current_gain
```

#### Paso 2.2: AGC (si enabled)
```python
# Detector de envolvente (peak o RMS)
level_current = abs(x_pregained)  # Peak detector
# Alternativa RMS: level_current = sqrt(x_pregained^2) con smoothing

# Smoothing de envolvente (asimétrico: attack rápido, release lento)
if level_current > envelope_prev:
    # Attack
    alpha_attack = 1.0 - exp(-2.2 / (attack_time_ms * FS / 1000))
    envelope = alpha_attack * level_current + (1 - alpha_attack) * envelope_prev
else:
    # Release
    alpha_release = 1.0 - exp(-2.2 / (release_time_ms * FS / 1000))
    envelope = alpha_release * level_current + (1 - alpha_release) * envelope_prev

# Computar ganancia de AGC
level_db = 20 * log10(envelope + 1e-10)  # Evitar log(0)

if level_db < agc_threshold_db:
    # Señal débil: aplicar ganancia
    gain_needed_db = agc_threshold_db - level_db
    gain_needed_db = min(gain_needed_db, agc_max_gain_db)  # Limitar
    agc_gain_linear = 10^(gain_needed_db / 20)
else:
    # Señal fuerte: ganancia unitaria
    agc_gain_linear = 1.0

# Smoothing de ganancia AGC
agc_gain_smooth = alpha_gain * agc_gain_linear + (1 - alpha_gain) * agc_gain_prev

# Aplicar
x_gained = x_pregained * agc_gain_smooth
```

### Parámetros Internos Derivados
```
attack_time_ms  = 10.0 ms   (rápido para transitorios)
release_time_ms = 200.0 ms  (lento para estabilidad)
smoothing_time_ms = 20.0 ms (anti-zipper para cambios de parámetros)

Alpha calculations:
  alpha = 1 - exp(-2.2 / (time_constant_ms * FS / 1000))
  
  Ejemplo @ FS=16kHz, tau=20ms:
    alpha = 1 - exp(-2.2 / (20 * 16000 / 1000))
         = 1 - exp(-2.2 / 320)
         = 1 - exp(-0.006875)
         ≈ 0.00685
  
  Verificación: 63% de transición en ~tau ms ✓
```

### Estado Interno
```c
struct PreGainAGCState {
    float current_gain;         // Ganancia pregain actual
    float envelope;             // Nivel detectado (para AGC)
    float agc_gain_smooth;      // Ganancia AGC suavizada
    
    // Parámetros suavizados (anti-zipper)
    float target_gain_linear;   // Meta de ganancia
    
    // Constantes pre-calculadas
    float alpha_gain;
    float alpha_attack;
    float alpha_release;
};
```

### Consideraciones de Estabilidad
1. **Log10 con protección:** Siempre agregar epsilon (1e-10) antes de log
2. **Ganancia máxima limitada:** Evitar explosión en silencio (limitar a +30 dB)
3. **Smoothing obligatorio:** Sin él, cambios de ganancia causan clicks

### Coste Computacional
```
Sin AGC: ~5 ops (smoothing + multiplicación)
Con AGC: 
  - 1 abs/sqrt (detector)
  - 2 exp (attack/release smoothing)
  - 1 log10 (conversión a dB)
  - 2 comparisons (threshold, max gain)
  - 1 exp (dB→linear conversion, con LUT: 1 lookup)
  - 3 smooth steps (3 * 3 ops = 9 ops)
  - 2 multiplies

TOTAL con AGC: ~20-25 ops (LUT para exp/log recomendado)
```

---

## [3] EQUALIZATION_STAGE - ESPECIFICACIÓN

### Inputs/Outputs
```
Input:  x_gained (float)
Output: x_eq (float)
```

### Biquad IIR: Formulación General
```
Ecuación diferencias (Direct Form I):
  y[n] = b0*x[n] + b1*x[n-1] + b2*x[n-2] - a1*y[n-1] - a2*y[n-2]

Donde:
  x[n-1], x[n-2]: muestras entrada retardadas
  y[n-1], y[n-2]: muestras salida retardadas
  b0, b1, b2: coeficientes numerador
  a1, a2: coeficientes denominador (usualmente normalizados, a0=1)
```

### Filtro 1: High-Pass (HPF)

#### Parámetros
```
fc_hp:  [60.0, 200.0] Hz     (default: 100.0 Hz)
Q_hp:   [0.5, 1.0]           (default: 0.707, Butterworth)
```

#### Diseño (Bilinear Transform)
```python
# Frecuencia normalizada
omega = 2 * pi * fc_hp / FS
K = tan(omega / 2)

# Coeficientes High-Pass Butterworth 2nd order
norm = 1 / (1 + K/Q_hp + K^2)
b0 = 1 * norm
b1 = -2 * norm
b2 = 1 * norm
a1 = 2 * (K^2 - 1) * norm
a2 = (1 - K/Q_hp + K^2) * norm
```

#### Verificación de Estabilidad
```python
# Polos en z-domain deben estar dentro del círculo unitario
# Para biquad: verificar |a1| < 2 y |a2| < 1
assert abs(a1) < 2.0
assert abs(a2) < 1.0
```

### Filtro 2: Shelving (boost habla)

#### Parámetros
```
fc_shelf:    [1500.0, 4000.0] Hz    (default: 2500.0 Hz)
gain_shelf:  [0.0, +12.0] dB        (default: +6.0 dB)
Q_shelf:     [0.5, 1.5]             (default: 0.707)
```

#### Diseño (High-Shelf 2nd order)
```python
A = 10^(gain_shelf / 40)  # Amplitude (no dB)
omega = 2 * pi * fc_shelf / FS
K = tan(omega / 2)

# Coeficientes High-Shelf
norm = 1 / (1 + K/Q_shelf + K^2)
b0 = (A + A*K/Q_shelf + K^2) * norm
b1 = 2 * (K^2 - A) * norm
b2 = (A - A*K/Q_shelf + K^2) * norm
a1 = 2 * (K^2 - 1) * norm
a2 = (1 - K/Q_shelf + K^2) * norm
```

### Procesamiento Sample-by-Sample
```c
// Direct Form I (más estable numéricamente que Direct Form II)

// HPF
float x_hpf = b0_hpf * x_gained 
            + b1_hpf * x_z1_hpf 
            + b2_hpf * x_z2_hpf
            - a1_hpf * y_z1_hpf
            - a2_hpf * y_z2_hpf;

// Actualizar delays HPF
x_z2_hpf = x_z1_hpf;
x_z1_hpf = x_gained;
y_z2_hpf = y_z1_hpf;
y_z1_hpf = x_hpf;

// Shelving (cascaded)
float x_eq = b0_shelf * x_hpf 
           + b1_shelf * x_z1_shelf 
           + b2_shelf * x_z2_shelf
           - a1_shelf * y_z1_shelf
           - a2_shelf * y_z2_shelf;

// Actualizar delays Shelving
x_z2_shelf = x_z1_shelf;
x_z1_shelf = x_hpf;
y_z2_shelf = y_z1_shelf;
y_z1_shelf = x_eq;
```

### Estado Interno
```c
struct EqualizationState {
    // HPF state
    float x_z1_hpf, x_z2_hpf;
    float y_z1_hpf, y_z2_hpf;
    float b0_hpf, b1_hpf, b2_hpf, a1_hpf, a2_hpf;
    
    // Shelving state
    float x_z1_shelf, x_z2_shelf;
    float y_z1_shelf, y_z2_shelf;
    float b0_shelf, b1_shelf, b2_shelf, a1_shelf, a2_shelf;
};
```

### Manejo de Denormals en Biquads
```c
// Periódicamente (cada 1000 samples, o cuando |state| < threshold):
if (abs(y_z1_hpf) < 1e-20) y_z1_hpf = 0.0;
if (abs(y_z2_hpf) < 1e-20) y_z2_hpf = 0.0;
// Repetir para todos los delays
```

### Cambio de Parámetros en Tiempo Real
```
Estrategia: Crossfade
1. Calcular nuevos coeficientes (offline, fuera de callback)
2. Verificar estabilidad (poles check)
3. Si estable:
   - Fade-out con coeficientes viejos (20-50 ms)
   - Fade-in con coeficientes nuevos (20-50 ms)
   - Overlap lineal
4. Si inestable: rechazar cambio, mantener anterior
```

### Coste Computacional
```
Por biquad:
  - 5 multiplicaciones (b0, b1, b2, a1, a2)
  - 4 sumas
  - 4 asignaciones (actualizar delays)
  
TOTAL 2 biquads: ~18-20 ops
```

---

## [4] DYNAMIC_RANGE_COMPRESSOR - ESPECIFICACIÓN

### Inputs/Outputs
```
Input:  x_eq (float)
Output: x_compressed (float)
```

### Parámetros Controlables
```
threshold_db:   [-50.0, -15.0] dB    (default: -30.0 dB)
ratio:          [1.5, 6.0]           (default: 3.0)
attack_ms:      [1.0, 50.0] ms       (default: 10.0 ms)
release_ms:     [20.0, 500.0] ms     (default: 100.0 ms)
knee_width_db:  [0.0, 10.0] dB       (default: 6.0 dB, soft-knee)
makeup_gain_db: [0.0, +30.0] dB      (default: auto-computed)
```

### Algoritmo Detallado

#### Paso 4.1: Detector de Nivel (Envelope Follower)
```python
# Peak detector con smoothing asimétrico
level = abs(x_eq)

if level > envelope_prev:
    # Attack
    alpha_attack = 1.0 - exp(-2.2 / (attack_ms * FS / 1000))
    envelope = alpha_attack * level + (1 - alpha_attack) * envelope_prev
else:
    # Release
    alpha_release = 1.0 - exp(-2.2 / (release_ms * FS / 1000))
    envelope = alpha_release * level + (1 - alpha_release) * envelope_prev

# Protección contra log(0)
envelope = max(envelope, 1e-10)
```

#### Paso 4.2: Computar Ganancia de Compresión
```python
# Convertir a dB
level_db = 20 * log10(envelope)

# Soft-knee compression characteristic
if knee_width_db > 0:
    # Región de knee: transición suave
    knee_start = threshold_db - knee_width_db/2
    knee_end = threshold_db + knee_width_db/2
    
    if level_db < knee_start:
        # Por debajo de threshold: sin compresión
        gain_reduction_db = 0.0
    elif level_db > knee_end:
        # Por encima de knee: compresión total
        overshoot_db = level_db - threshold_db
        gain_reduction_db = overshoot_db * (1.0 - 1.0/ratio)
    else:
        # Dentro de knee: transición cuadrática suave
        x = (level_db - knee_start) / knee_width_db  # Normalizado [0,1]
        overshoot_db = level_db - threshold_db
        gain_reduction_db = overshoot_db * (1.0 - 1.0/ratio) * x^2
else:
    # Hard-knee (discontinuo)
    if level_db > threshold_db:
        overshoot_db = level_db - threshold_db
        gain_reduction_db = overshoot_db * (1.0 - 1.0/ratio)
    else:
        gain_reduction_db = 0.0

# Limitar gain reduction (paranoia)
gain_reduction_db = max(gain_reduction_db, -60.0)  # No más de -60 dB reducción
```

#### Paso 4.3: Smoothing de Ganancia (anti-modulación)
```python
# Ganancia en linear
target_gain = 10^(-gain_reduction_db / 20)

# Smoothing para evitar distorsión de modulación
alpha_smooth = 1.0 - exp(-2.2 / (5.0 * FS / 1000))  # τ ~ 5 ms
gain_smooth = alpha_smooth * target_gain + (1 - alpha_smooth) * gain_smooth_prev
```

#### Paso 4.4: Aplicar Compresión + Makeup Gain
```python
# Makeup gain (auto o manual)
if makeup_gain_auto:
    # Compensar pérdida promedio de ganancia
    # Aproximación: makeup = threshold_db * (1 - 1/ratio) / 2
    makeup_linear = 10^(makeup_gain_db / 20)
else:
    makeup_linear = 10^(makeup_gain_db_manual / 20)

# Aplicar
x_compressed = x_eq * gain_smooth * makeup_linear
```

### Estado Interno
```c
struct CompressorState {
    float envelope;
    float gain_smooth;
    
    // Parámetros derivados (pre-calculados)
    float threshold_linear;
    float ratio;
    float alpha_attack;
    float alpha_release;
    float alpha_smooth;
    float makeup_linear;
    float knee_start_db;
    float knee_end_db;
};
```

### Lookup Table para dB Conversions (optimización)
```c
// Pre-calcular LUT para 20*log10 y 10^(x/20)
// Rango típico: -60 dB a +20 dB, resolución 0.1 dB
// Tamaño: 800 entradas * 4 bytes = 3.2 KB

float db_to_linear_lut[800];
float linear_to_db_lut[1000];  // Para niveles 0.0 a 10.0 linear
```

### Coste Computacional
```
Sin LUT:
  - 1 abs (detector)
  - 3 exp (attack, release, smooth)
  - 1 log10 (conversión a dB)
  - 2-4 comparisons (knee logic)
  - 1 power (x^2 para knee)
  - 1 exp (dB→linear)
  - 4 multiplies
  
TOTAL: ~30-35 ops

Con LUT:
  - 1 abs
  - 3 exp (attack, release, smooth) → ~15 ops
  - 1 LUT lookup (log) → 2 ops
  - 2-4 comparisons → 4 ops
  - 1 multiply (x^2) → 1 op
  - 1 LUT lookup (exp) → 2 ops
  - 4 multiplies → 4 ops
  
TOTAL con LUT: ~18-20 ops
```

---

## [5] SOFT_LIMITER - ESPECIFICACIÓN

### Inputs/Outputs
```
Input:  x_compressed (float)
Output: x_limited (float)
```

### Parámetros Controlables
```
threshold_lin:   [0.5, 0.9]     (default: 0.707, -3 dBFS)
release_ms:      [30.0, 200.0]  (default: 80.0 ms)
knee_sharpness:  [1.0, 10.0]    (default: 3.0, controla suavidad de tanh)
```

### Algoritmo Detallado

#### Función de Transferencia (Soft-Clipping)
```python
level = abs(x_compressed)

if level <= threshold_lin:
    # Por debajo de threshold: sin atenuación
    gain = 1.0
else:
    # Por encima: limiting con knee suave
    overshoot = (level - threshold_lin) / threshold_lin  # Normalizado
    
    # Opción A: Tanh (muy suave)
    reduction = tanh(overshoot * knee_sharpness)
    gain = threshold_lin / level * (1.0 - 0.5 * reduction)
    
    # Opción B: Polynomial (más rápido)
    # reduction = overshoot / (1 + overshoot)
    # gain = threshold_lin / level * (1.0 / (1.0 + reduction))

# Release automático (ballistics)
if gain < gain_prev:
    # Attack instantáneo (limiting inmediato)
    gain_smooth = gain
else:
    # Release lento (recuperación gradual)
    alpha_release = 1.0 - exp(-2.2 / (release_ms * FS / 1000))
    gain_smooth = alpha_release * gain + (1 - alpha_release) * gain_prev

# Aplicar
sign = +1 if x_compressed >= 0 else -1
x_limited = sign * level * gain_smooth
```

### Comparación de Funciones de Transferencia

| Método | Ecuación | Continuidad | Coste |
|--------|----------|-------------|-------|
| Hard-clip | `y = clamp(x, -T, +T)` | C0 (discontinua derivada) | 2 ops |
| Tanh | `y = T·tanh(x/T)` | C∞ (infinitamente suave) | 10-15 ops |
| Polynomial | `y = x/(1+|x|/T)` | C1 (derivada continua) | 5 ops |
| Cubic | `y = (x<T) ? x : polynomial` | C2 | 8 ops |

**Recomendación:** Polynomial para compromiso velocidad/suavidad

### Estado Interno
```c
struct LimiterState {
    float gain_smooth;
    
    // Parámetros derivados
    float threshold_lin;
    float alpha_release;
    float knee_sharpness;
};
```

### Coste Computacional
```
Con polynomial:
  - 1 abs (nivel)
  - 1 comparison (threshold check)
  - 3 arithmetic ops (overshoot, reduction, gain)
  - 1 exp (release smoothing)
  - 1 comparison (attack vs release)
  - 2 multiplies (aplicar gain)
  
TOTAL: ~10-12 ops
```

---

## [6] OUTPUT_CONDITIONING - ESPECIFICACIÓN

### Inputs/Outputs
```
Input:  x_limited (float)
Output: y_out (float, garantizado: |y| ≤ 1.0)
```

### Parámetros Controlables
```
post_gain_db:   [-12.0, +6.0] dB    (default: 0.0 dB)
dither_enabled: bool                (default: false)
```

### Algoritmo

#### Paso 6.1: Post-Gain Suavizado
```python
# Conversión dB → linear
target_gain = 10^(post_gain_db / 20)

# Smoothing
alpha_smooth = 1.0 - exp(-2.2 / (20.0 * FS / 1000))
post_gain_smooth = alpha_smooth * target_gain + (1 - alpha_smooth) * post_gain_prev

# Aplicar
x_postgained = x_limited * post_gain_smooth
```

#### Paso 6.2: Hard-Clip Final (con soft-knee opcional)
```python
# Opción A: Hard-clip estricto
y_out = clamp(x_postgained, -1.0, +1.0)

# Opción B: Soft-clip con tanh (si se desea evitar discontinuidades)
if abs(x_postgained) > 0.95:
    sign = +1 if x_postgained >= 0 else -1
    overshoot = abs(x_postgained) - 0.95
    y_out = sign * (0.95 + 0.05 * tanh(overshoot * 10))
else:
    y_out = x_postgained
```

#### Paso 6.3: Dither (opcional, si salida a int16)
```python
if dither_enabled:
    # Triangular dither (TPDF)
    dither = (random() + random() - 1.0) * (1.0 / 32768)  # ±1 LSB @ 16-bit
    y_out = y_out + dither
    # Clip de nuevo después de dither
    y_out = clamp(y_out, -1.0, +1.0)
```

### Estado Interno
```c
struct OutputConditioningState {
    float post_gain_smooth;
    uint32_t rng_state;  // Para dither
};
```

### Coste Computacional
```
Sin dither:
  - 1 exp (dB→linear con LUT: 2 ops)
  - 2 smooth steps (6 ops)
  - 1 multiply (post-gain)
  - 2 comparisons (clamp)
  
TOTAL: ~10 ops

Con dither:
  + 2 random calls (~10 ops con LFSR)
  + 3 arithmetic ops
  + 2 comparisons (re-clamp)
  
TOTAL con dither: ~25 ops
```

---

## GESTIÓN DE PARÁMETROS EN TIEMPO REAL

### Problema: Zipper Noise
Cambiar parámetros abruptamente (ej. ganancia de 1.0 a 2.0 instantáneamente) causa click/pop audible.

### Solución: Smoothing Exponencial
```
Fórmula general:
  current = α · target + (1 - α) · previous
  
Donde:
  α = 1 - exp(-2.2 / (time_constant_ms · FS / 1000))
  
  α pequeño (→0): transición lenta
  α grande (→1): transición rápida
  
Tiempo de settling (63% del cambio): ≈ time_constant_ms
Tiempo de settling (99% del cambio): ≈ 5 · time_constant_ms
```

### Tiempos Recomendados
```
Parámetro               Smoothing Time    Rationale
─────────────────────────────────────────────────────────────
Ganancias (pre/post)    20-50 ms          Imperceptible
Threshold compressor    50-100 ms         Evita pumping
Ratio compressor        50-100 ms         Evita pumping
Coeficientes filtros    N/A               Ver crossfade
Attack/Release          100-200 ms        Raramente cambiados
```

### Protocolo de Actualización de Parámetros
```
1. Usuario/control externo envía nuevo valor
2. Validar rango (min/max checking)
3. Si inválido: rechazar, mantener actual
4. Si válido:
   a. Para ganancias: actualizar target, smoothing automático
   b. Para filtros: calcular coeficientes offline, verificar estabilidad, crossfade
   c. Para attack/release: re-calcular alphas, aplicar en próximo sample
5. Opcional: logging de cambio (timestamp + valor)
```

---

## CONSIDERACIONES DE ESTABILIDAD NUMÉRICA

### Biquads: Fuente Principal de Inestabilidad

#### Problemas Comunes
1. **Polos fuera del círculo unitario:** Filtro inestable (explosión)
2. **Denormals en estados:** Ruido de baja amplitud, consumo CPU
3. **Coeficientes mal condicionados:** Sensibilidad a redondeo

#### Soluciones
```python
# 1. Verificación de polos (antes de aplicar coeficientes)
def verify_biquad_stability(a1, a2):
    # Condición necesaria y suficiente para estabilidad:
    # |a2| < 1
    # |a1| < 1 + a2
    if abs(a2) >= 1.0:
        return False
    if abs(a1) >= (1.0 + a2):
        return False
    return True

# 2. Flush denormals periódicamente
if sample_count % 1000 == 0:
    for state in all_biquad_states:
        if abs(state.y_z1) < 1e-20:
            state.y_z1 = 0.0
        if abs(state.y_z2) < 1e-20:
            state.y_z2 = 0.0

# 3. Usar Direct Form I (no Direct Form II)
# Direct Form I: menos acumulación de errores, más estable
# Direct Form II: más eficiente (menos estados), pero menos estable
```

### Compresores: Evitar División por Cero
```python
# MAL: division directa
gain = threshold / level  # Si level=0 → Inf

# BIEN: agregar epsilon
epsilon = 1e-10
gain = threshold / (level + epsilon)

# MEJOR: clamp nivel mínimo
level = max(level, 1e-8)
gain = threshold / level
```

### Fixed-Point: Preparación

#### Escalado de Señal
```
Estrategia de headroom por etapa:

Stage             Esperado RMS    Peak    Scaling (Q15)
──────────────────────────────────────────────────────────
Input             -18 dBFS        -6 dBFS  ×16384 (0.5)
Post-PreGain      -12 dBFS        -3 dBFS  ×16384 (0.5)
Post-EQ           -12 dBFS        -3 dBFS  ×16384 (0.5)
Post-Compressor   -6 dBFS         -1 dBFS  ×24576 (0.75)
Post-Limiter      -3 dBFS         -1 dBFS  ×28672 (0.875)
Output            -1 dBFS         -0.5 dBFS ×32768 (1.0)

Nota: En Q15, rango es [-32768, +32767] representando [-1.0, +0.999969]
```

#### Saturación en Fixed-Point
```c
// Saturación segura para Q15
int16_t saturate_q15(int32_t x) {
    if (x > 32767) return 32767;
    if (x < -32768) return -32768;
    return (int16_t)x;
}

// Multiplicación Q15 × Q15 → Q15 con saturación
int16_t mult_q15(int16_t a, int16_t b) {
    int32_t result = ((int32_t)a * (int32_t)b) >> 15;
    return saturate_q15(result);
}
```

---

## MÉTRICAS DE CALIDAD ESPERADAS

### En Condiciones Normales (señal habla típica)

```
Métrica                    Target           Threshold Alarma
─────────────────────────────────────────────────────────────────
THD (Total Harmonic Dist)  < 1%             > 3%
Clipping rate              < 0.01%          > 0.1%
Denormal rate              0%               > 0% (indica bug)
NaN/Inf rate               0%               > 0 (indica bug)
Peak level output          -1 dBFS          > -0.1 dBFS
RMS output (habla)         -18 dBFS         < -30 dBFS o > -10 dBFS
Crest factor               10-14 dB         < 6 dB o > 20 dB
Latency                    < 5 ms           > 10 ms
CPU load                   < 50%            > 80%
```

### Señales de Test Específicas

```
Test                Métrica                  Valor Esperado
─────────────────────────────────────────────────────────────────
Impulso δ[n]        Peak output              ≈ unity gain
                    Ring-down                < 50 ms (biquads)
                    
Escalón u[n]        Settling time            < 100 ms
                    Final value              ≈ DC-blocked (≈0)
                    
Seno 1kHz           THD                      < 1%
                    Phase shift              < ±5°
                    
Sweep 100-6000Hz    Magnitude ripple         < ±3 dB
                    Group delay variation    < 5 ms
                    
Ruido blanco        Coloration               Espectro aproxima diseño EQ
                    Output RMS               Controlado por compressor
                    
Silence (x=0)       Output                   = 0.0 (no self-noise)
                    Denormal traps           0 activaciones
```

---

**FIN DOCUMENTO 03 - ESPECIFICACIÓN TÉCNICA**

Continúa en: `04_PSEUDOCÓDIGO.md`
