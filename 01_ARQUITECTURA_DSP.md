# Arquitectura DSP para Audífonos - Pipeline en Tiempo Real

**Versión:** 1.0  
**Fecha:** 2026-01-13  
**Target:** Procesamiento de audio para audífonos / personas con pérdida auditiva  
**Restricción:** Clean-room implementation - NO derivado de código GPL

---

## SUPUESTOS FUNDAMENTALES

- **Sample Rate (FS):** 16000 Hz (compromiso latencia/inteligibilidad habla)
- **Canales:** MONO (1 canal) - extensible a estéreo/binaural
- **Bit depth:** Float32 interno, preparado para fixed-point (Q15/Q31)
- **Latencia objetivo:** ≤ 1 sample (62.5 μs @ 16kHz) excepto donde explícitamente justificado
- **Rango entrada:** -1.0 a +1.0 (normalizado)
- **Headroom interno:** -6 dBFS mínimo antes de limitador final

---

## A) DIAGRAMA DE BLOQUES - PIPELINE COMPLETO

```
                    ┌─────────────────────────────────────────────┐
                    │         DELFINA DSP PIPELINE v1.0           │
                    │    (Sample-by-Sample Processing Flow)       │
                    └─────────────────────────────────────────────┘

INPUT (x_in)
    │
    │  Latency: 0 samples
    ├─────────────────────────────────────────────────────────────┐
    │  [1] INPUT_SAFETY                                           │
    │      - Denormal flush (|x| < 1e-20 → 0)                     │
    │      - NaN/Inf detection & replacement                      │
    │      - Pre-clip detection (warning flag)                    │
    │      State: 1 sample history                                │
    │      Cost: ~3 comparisons + 1 conditional                   │
    └─────────────────────────────────────────────────────────────┘
    │
    │  Latency: 0 samples
    ├─────────────────────────────────────────────────────────────┐
    │  [2] PRE_GAIN & AGC_FRONTEND                                │
    │      - Variable pre-gain (0.5 to 4.0)                       │
    │      - Smoothed gain ramping (avoid zipper noise)           │
    │      - Optional AGC: slow adaptation (τ ~ 100-500 ms)       │
    │      State: current_gain, target_gain, envelope             │
    │      Cost: 2 multiplies + exponential smoothing             │
    └─────────────────────────────────────────────────────────────┘
    │
    │  Latency: ~2-4 samples (filtros IIR)
    ├─────────────────────────────────────────────────────────────┐
    │  [3] EQUALIZATION_STAGE (WDRC preparación)                  │
    │      - High-pass IIR biquad (fc ~ 80-120 Hz)                │
    │        Propósito: eliminar ruido subsónico/DC               │
    │      - Perceptual EQ (opcional shelving 2-4 kHz)            │
    │        Propósito: realce frecuencias habla                  │
    │      Estado: 2 biquads × (2 delays + 2 coeff sets)          │
    │      Cost: 2 biquads = ~20 ops                              │
    └─────────────────────────────────────────────────────────────┘
    │
    │  Latency: 0 samples (instantáneo)
    ├─────────────────────────────────────────────────────────────┐
    │  [4] DYNAMIC_RANGE_COMPRESSOR (WDRC-style)                  │
    │      - Detector: RMS/peak smoothed (τ_attack ~ 5-10 ms)     │
    │      - Compressor: ratio 2:1 to 4:1, threshold -30 dBFS     │
    │      - Gain computer: smooth dB-to-linear conversion        │
    │      - Makeup gain: auto-compensación                       │
    │      Estado: envelope_detector, gain_smooth                 │
    │      Cost: 1 abs, 1 smooth, 1 nonlinear map, 2 mult         │
    └─────────────────────────────────────────────────────────────┘
    │
    │  Latency: 0 samples
    ├─────────────────────────────────────────────────────────────┐
    │  [5] SOFT_LIMITER (protección audición)                     │
    │      - Knee suave (threshold -3 dBFS, ratio ∞:1)            │
    │      - Attack instantáneo, release ~ 50-100 ms              │
    │      - Propósito: proteger de picos súbitos                 │
    │      Estado: gain_reduction_state                           │
    │      Cost: 1 comparison, 1 tanh/polynomial, 1 mult          │
    └─────────────────────────────────────────────────────────────┘
    │
    │  Latency: 0 samples
    ├─────────────────────────────────────────────────────────────┐
    │  [6] OUTPUT_CONDITIONING                                    │
    │      - Post-gain ajustable (-12 a +6 dB)                    │
    │      - Hard clip final (±1.0) con saturación suave          │
    │      - Dither (opcional, si salida a integer)               │
    │      Estado: post_gain_smooth                               │
    │      Cost: 1 multiply, 1 clamp                              │
    └─────────────────────────────────────────────────────────────┘
    │
OUTPUT (y_out)

═══════════════════════════════════════════════════════════════════
LATENCIA TOTAL PIPELINE: ~2-4 samples (125-250 μs @ 16kHz)
COSTE COMPUTACIONAL: ~40-50 ops/sample (FLOPs + comparisons)
MEMORIA ESTADO: ~20-30 floats (80-120 bytes)
═══════════════════════════════════════════════════════════════════
```

---

## DESCRIPCIÓN POR BLOQUE

### [1] INPUT_SAFETY
**Propósito:** Garantizar señal válida antes de procesamiento  
**Input:** x_in (float, rango esperado -1.0 a +1.0)  
**Output:** x_safe (float, libre de denormals/NaN/Inf)  
**Estado interno:**
- `x_prev` (1 float): muestra anterior para detección de discontinuidades
- `denormal_count`, `nan_count` (contadores diagnóstico, no afectan latencia)

**Coste:** Mínimo (~3-5 ops)

---

### [2] PRE_GAIN & AGC_FRONTEND
**Propósito:** Normalizar nivel de entrada y adaptar ganancia lenta a ambiente  
**Input:** x_safe  
**Output:** x_gained  
**Estado interno:**
- `current_gain` (float): ganancia aplicada en sample actual
- `target_gain` (float): ganancia objetivo (modificable por usuario/AGC)
- `envelope` (float): estimador RMS lento para AGC (opcional)
- `smoothing_coeff` (float): α para interpolación exponencial

**Parámetros controlables:**
- `pregain_db`: -20 a +20 dB
- `agc_enabled`: bool
- `agc_time_constant`: 100-500 ms

**Coste:** ~5-10 ops (con AGC activo)

---

### [3] EQUALIZATION_STAGE
**Propósito:** Conformar espectro para inteligibilidad del habla  
**Input:** x_gained  
**Output:** x_eq  
**Estado interno:**
- Biquad HPF: `[x_z1, x_z2, y_z1, y_z2]` (4 floats)
- Biquad Shelving/Peaking: `[x_z1, x_z2, y_z1, y_z2]` (4 floats)
- Coeficientes: `[b0, b1, b2, a1, a2]` × 2 filtros (10 floats)

**Parámetros controlables:**
- HPF: `fc_hp` (80-150 Hz), `Q` (0.5-0.707)
- Shelving: `fc_shelf` (2000-4000 Hz), `gain_db` (0-10 dB)

**Coste:** 2 biquads × 5 mults + 4 adds = ~18-20 ops

**Consideraciones estabilidad:**
- Coeficientes pre-calculados offline o con recalc protegida
- Verificación |pole| < 1 en diseño
- Warping bilinear para fc cerca de Nyquist

---

### [4] DYNAMIC_RANGE_COMPRESSOR (WDRC-style)
**Propósito:** Comprimir rango dinámico para audibilidad sin distorsión  
**Input:** x_eq  
**Output:** x_compressed  
**Estado interno:**
- `envelope_level` (float): nivel detectado suavizado
- `gain_reduction` (float): ganancia de compresión actual
- `attack_coeff`, `release_coeff` (floats): constantes tiempo

**Parámetros controlables:**
- `threshold_db`: -40 a -20 dBFS
- `ratio`: 1.5:1 a 4:1
- `attack_time_ms`: 5-20 ms
- `release_time_ms`: 50-300 ms
- `makeup_gain_db`: 0-20 dB

**Algoritmo simplificado (sample-by-sample):**
1. Detectar nivel: `env = α·|x| + (1-α)·env_prev`
2. Convertir a dB: `level_db = 20·log10(env + ε)`
3. Computar ganancia requerida:
   - Si `level_db > threshold`: `gr_db = (threshold - level_db)·(1 - 1/ratio)`
   - Sino: `gr_db = 0`
4. Suavizar ganancia: `gr = β·gr_target + (1-β)·gr_prev`
5. Aplicar: `y = x · (10^(gr_db/20)) · makeup_gain`

**Coste:** ~15-20 ops (log, exponencial amortizados con LUT)

**Consideraciones:**
- Evitar log(0): agregar ε = 1e-10
- Usar LUT para dB conversions (tradeoff precisión/velocidad)
- Smoothing de ganancia crítico para evitar modulación audible

---

### [5] SOFT_LIMITER
**Propósito:** Protección contra picos > -3 dBFS, prevenir daño auditivo  
**Input:** x_compressed  
**Output:** x_limited  
**Estado interno:**
- `gain_reduction` (float): atenuación actual
- `release_coeff` (float): constante de release

**Parámetros:**
- `threshold_lin`: 0.707 (-3 dBFS)
- `attack`: instantáneo (0 samples)
- `release_time_ms`: 50-100 ms

**Algoritmo (knee suave):**
1. `level = |x|`
2. Si `level > threshold`:
   - `overshoot = level / threshold`
   - `gr = tanh((overshoot - 1) · 3) · 0.5 + 0.5`  ← knee suave
   - `gain = threshold / (level + ε)`
3. Sino: `gain = 1.0`
4. Suavizar release: `gain = max(gain, gain_prev + release_coeff)`
5. `y = x · gain`

**Coste:** ~8-10 ops (tanh puede ser polynomial aprox.)

---

### [6] OUTPUT_CONDITIONING
**Propósito:** Ajuste final de nivel y protección hard-clip  
**Input:** x_limited  
**Output:** y_out  
**Estado interno:**
- `post_gain_current` (float): ganancia suavizada

**Parámetros:**
- `post_gain_db`: -12 a +6 dB

**Algoritmo:**
1. Aplicar post-gain suavizado
2. Saturación final: `y = clamp(x_gained, -1.0, +1.0)` con soft-knee opcional
3. Opcional: triangular dither si salida a int16

**Coste:** ~3-5 ops

---

## CARACTERÍSTICAS TRANSVERSALES

### Smoothing de Parámetros (anti-zipper noise)
Todos los parámetros modificables en tiempo real usan interpolación exponencial:
```
current = α · target + (1 - α) · previous
```
Con α calibrado para transición suave en ~10-50 ms.

### Manejo de Denormals
- Flush-to-zero en INPUT_SAFETY
- En biquads: agregar `+ 1e-20` a estados periódicamente

### Fixed-Point Readiness
- Headroom interno: mantener señales en rango [-0.5, +0.5] pre-limiter
- Escalado explícito en cada etapa
- Comentarios sobre posiciones de punto fijo (Q15/Q31)

### Control de Estabilidad
- Biquads: verificar diseño antes de actualizar coeficientes
- Compresores: limitar slew rate de ganancia
- Monitoreo interno: flags de saturación/clipping

---

## COSTE COMPUTACIONAL TOTAL

**Por sample (estimación conservadora):**
- INPUT_SAFETY: 5 ops
- PRE_GAIN: 10 ops
- EQUALIZATION: 20 ops
- COMPRESSOR: 20 ops
- LIMITER: 10 ops
- OUTPUT: 5 ops
**TOTAL: ~70 ops/sample**

**@ 16 kHz → 1.12 MOPS (millones de ops/segundo)**  
Factible en MCUs modernas (ARM Cortex-M4/M7 @ 100+ MHz con DSP extensions)

---

## EXTENSIBILIDAD

### Puntos de inserción previstos:
1. **Pre-EQ:** Cancelación de feedback (notch filters adaptativos)
2. **Post-EQ, Pre-Compressor:** Noise reduction (spectral subtraction ligera)
3. **Post-Compressor:** Multibanda (dividir en 2-3 bandas con crossovers IIR)
4. **Post-Limiter:** Binaural processing (si estéreo)

### Parámetros externalizables:
Todos los parámetros mencionados deben ser:
- Ajustables via protocolo de control (USB/BLE)
- Almacenables en presets
- Validados antes de aplicar (rango checking)

---

## DIAGRAMA FLUJO DE ESTADO

```
┌─────────────────────────────────────────────┐
│  INICIALIZACIÓN (una vez al arranque)       │
│  - Calcular coeficientes filtros            │
│  - Inicializar estados a 0                  │
│  - Cargar preset default                    │
│  - Verificar estabilidad de filtros         │
└─────────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────┐
│  LOOP PRINCIPAL (por cada sample)           │
│  ┌─────────────────────────────────────┐   │
│  │ 1. Leer sample de ADC/buffer        │   │
│  │ 2. Aplicar pipeline (6 bloques)     │   │
│  │ 3. Escribir a DAC/buffer            │   │
│  │ 4. Actualizar contadores/stats      │   │
│  └─────────────────────────────────────┘   │
│              ↓                              │
│  ¿Cambio parámetros pendiente?             │
│     SÍ → Aplicar smoothing                 │
│     NO → continuar                          │
└─────────────────────────────────────────────┘
              ↓ (repetir)
```

---

**FIN DOCUMENTO 01 - ARQUITECTURA DSP**

Continúa en: `02_DISEÑO_CONCEPTUAL.md`
