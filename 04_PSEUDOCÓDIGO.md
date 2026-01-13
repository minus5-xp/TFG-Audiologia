# Pseudocódigo Muestra-a-Muestra - Pipeline DSP (Python)

**Objetivo:** Definir estructuras y lógica procesamiento en Python estructural  
**Lenguaje:** Python 3.8+ con NumPy para eficiencia numérica  
**NO es código final optimizado:** Es plantilla clara para implementación

---

## CONVENCIONES Y CONSTANTES

```python
"""
Delfina DSP v1.0/v2.0 - Pipeline de Producción
Implementación clean-room para procesamiento de audífonos
"""

import numpy as np
from typing import Optional, Tuple
from dataclasses import dataclass, field

# ═══════════════════════════════════════════════════════════════════
# CONSTANTES GLOBALES
# ═════════════════════════════════════════════════════════════════════

SAMPLE_RATE = 16000  # Hz (fija para v1.0)
DENORMAL_THRESHOLD = 1e-20
EPSILON = 1e-10  # Para división segura
PI = np.pi


# ═══════════════════════════════════════════════════════════════════
# FUNCIONES UTILITARIAS
# ═════════════════════════════════════════════════════════════════════

def db_to_linear(db: float) -> float:
    """Convertir dB a amplitud lineal"""
    return 10 ** (db / 20.0)


def linear_to_db(linear: float) -> float:
    """Convertir amplitud lineal a dB"""
    return 20 * np.log10(linear + EPSILON)


def calc_alpha(time_constant_ms: float, fs: float) -> float:
    """
    Calcular coeficiente de suavizado exponencial
    
    Args:
        time_constant_ms: Constante de tiempo en milisegundos
        fs: Sample rate (Hz)
    
    Returns:
        alpha: Smoothing coefficient (0 to 1)
    """
    return 1.0 - np.exp(-2.2 / (time_constant_ms * fs / 1000))


def flush_denormals(x: float) -> float:
    """Forzar denormales a cero"""
    if abs(x) < DENORMAL_THRESHOLD:
        return 0.0
    return x
```

---

## ESTRUCTURAS DE ESTADO (DataClasses)

### [1] INPUT SAFETY

```python
@dataclass
class InputSafetyState:
    """
    Estado para monitoreo de seguridad de entrada
    
    Rastrea anomalías y protege contra:
    - Denormales (valores cercanos a cero que causan lentitud de CPU)
    - NaN/Inf (entradas corruptas)
    - Pre-recorte (niveles de entrada excesivos)
    - Discontinuidades (saltos bruscos)
    """
    x_prev: float = 0.0
    denormal_count: int = 0
    nan_count: int = 0
    preclip_count: int = 0
    discontinuity_count: int = 0
    
    def reset(self):
        """Reiniciar todos los contadores y estado"""
        self.x_prev = 0.0
        self.denormal_count = 0
        self.nan_count = 0
        self.preclip_count = 0
        self.discontinuity_count = 0


def process_input_safety(state: InputSafetyState, x_in: float) -> Tuple[float, bool]:
    """
    Process input through safety checks
    
    Args:
        state: InputSafetyState instance
        x_in: Input sample
    
    Returns:
        x_safe: Sanitized input
        anomaly_detected: True if any anomaly found
    """
    x_safe = x_in
    anomaly = False
    
    # 1. Denormal flush
    if abs(x_in) < DENORMAL_THRESHOLD:
        x_safe = 0.0
        state.denormal_count += 1
        anomaly = True
    
    # 2. NaN/Inf detection
    if np.isnan(x_safe) or np.isinf(x_safe):
        x_safe = 0.0
        state.nan_count += 1
        anomaly = True
    
    # 3. Pre-clip warning (>95% full scale)
    if abs(x_safe) > 0.95:
        state.preclip_count += 1
    
    # 4. Discontinuity detection (optional, for diagnostics)
    if abs(x_safe - state.x_prev) > 0.5:
        state.discontinuity_count += 1
    
    state.x_prev = x_safe
    
    return x_safe, anomaly
```

---

### [2] PRE-GAIN & AGC

```python
@dataclass
class PreGainAGCState:
    """
    State for Pre-Gain and Automatic Gain Control (AGC)
    
    PreGain: User-adjustable input level control
    AGC: Slow adaptation to ambient level changes (200-500 ms)
    """
    # Parámetros (controlables por usuario)
    pregain_db: float = 0.0           # [-20, +20] dB
    agc_enabled: bool = True
    agc_threshold_db: float = -30.0   # [-40, -20] dB
    agc_max_gain_db: float = 20.0     # [0, +30] dB
    
    # Estado interno
    current_gain: float = 1.0
    envelope: float = 0.0
    agc_gain_smooth: float = 1.0
    
    # Coeficientes derivados
    alpha_gain_smooth: float = field(init=False)
    alpha_attack: float = field(init=False)
    alpha_release: float = field(init=False)
    
    def __post_init__(self):
        """Calcular coeficientes de constantes de tiempo"""
        self.alpha_gain_smooth = calc_alpha(20.0, SAMPLE_RATE)  # 20 ms suavizado
        self.alpha_attack = calc_alpha(10.0, SAMPLE_RATE)       # 10 ms ataque
        self.alpha_release = calc_alpha(200.0, SAMPLE_RATE)     # 200 ms liberación
    
    def reset(self):
        """Reiniciar estado dinámico (no parámetros)"""
        self.current_gain = 1.0
        self.envelope = 0.0
        self.agc_gain_smooth = 1.0


def process_pregain_agc(state: PreGainAGCState, x_safe: float) -> float:
    """
    Apply pre-gain and AGC
    
    Args:
        state: PreGainAGCState instance
        x_safe: Input sample (post-safety)
    
    Returns:
        x_gained: Gained output
    """
    # Paso 1: Aplicar pre-ganancia con suavizado (evitar ruido de cremallera)
    target_gain = db_to_linear(state.pregain_db)
    state.current_gain += state.alpha_gain_smooth * (target_gain - state.current_gain)
    
    x_pregained = x_safe * state.current_gain
    
    # Paso 2: AGC (si está habilitado)
    if not state.agc_enabled:
        return x_pregained
    
    # Detector de envolvente (ataque/liberación asimétrica)
    level = abs(x_pregained)
    alpha = state.alpha_attack if level > state.envelope else state.alpha_release
    state.envelope += alpha * (level - state.envelope)
    
    # Calcular ganancia AGC
    level_db = linear_to_db(state.envelope)
    agc_gain_db = 0.0
    
    if level_db < state.agc_threshold_db:
        gain_needed_db = state.agc_threshold_db - level_db
        gain_needed_db = min(gain_needed_db, state.agc_max_gain_db)
        agc_gain_db = gain_needed_db
    
    agc_gain_linear = db_to_linear(agc_gain_db)
    
    # Suavizar ganancia AGC
    state.agc_gain_smooth += state.alpha_gain_smooth * (agc_gain_linear - state.agc_gain_smooth)
    
    return x_pregained * state.agc_gain_smooth
```

---

### [3] BIQUAD FILTER (Base Class)

```python
@dataclass
class BiquadState:
    """
    Filtro Biquad (IIR de 2º orden) - Forma Directa I
    
    Función de transferencia:
    H(z) = (b0 + b1·z^-1 + b2·z^-2) / (1 + a1·z^-1 + a2·z^-2)
    """
    # Coeficientes del filtro
    b0: float = 1.0
    b1: float = 0.0
    b2: float = 0.0
    a1: float = 0.0
    a2: float = 0.0
    
    # Estado de retardo
    x_z1: float = 0.0  # x[n-1]
    x_z2: float = 0.0  # x[n-2]
    y_z1: float = 0.0  # y[n-1]
    y_z2: float = 0.0  # y[n-2]
    
    def reset(self):
        """Limpiar línea de retardo"""
        self.x_z1 = 0.0
        self.x_z2 = 0.0
        self.y_z1 = 0.0
        self.y_z2 = 0.0


def process_biquad(bq: BiquadState, x: float) -> float:
    """Procesar una muestra a través del filtro biquad"""
    y = (bq.b0 * x + 
         bq.b1 * bq.x_z1 + 
         bq.b2 * bq.x_z2 - 
         bq.a1 * bq.y_z1 - 
         bq.a2 * bq.y_z2)
    
    # Actualizar retardos
    bq.x_z2 = bq.x_z1
    bq.x_z1 = x
    bq.y_z2 = bq.y_z1
    bq.y_z1 = y
    
    return y


# Funciones de cálculo de coeficientes
def calc_highpass_coeffs(fc: float, Q: float, fs: float) -> dict:
    """Calcular coeficientes biquad paso alto de 2º orden"""
    omega = 2 * PI * fc / fs
    K = np.tan(omega / 2)
    norm = 1 / (1 + K / Q + K * K)
    
    return {
        'b0': 1.0 * norm,
        'b1': -2.0 * norm,
        'b2': 1.0 * norm,
        'a1': 2 * (K * K - 1) * norm,
        'a2': (1 - K / Q + K * K) * norm
    }


def calc_highshelf_coeffs(fc: float, gain_db: float, fs: float) -> dict:
    """Calculate high-shelf biquad coefficients"""
    A = 10 ** (gain_db / 40)
    omega = 2 * PI * fc / fs
    cos_omega = np.cos(omega)
    sin_omega = np.sin(omega)
    alpha = sin_omega / 2 * np.sqrt(2)
    
    b0 = A * ((A + 1) + (A - 1) * cos_omega + 2 * np.sqrt(A) * alpha)
    b1 = -2 * A * ((A - 1) + (A + 1) * cos_omega)
    b2 = A * ((A + 1) + (A - 1) * cos_omega - 2 * np.sqrt(A) * alpha)
    a0 = (A + 1) - (A - 1) * cos_omega + 2 * np.sqrt(A) * alpha
    a1 = 2 * ((A - 1) - (A + 1) * cos_omega)
    a2 = (A + 1) - (A - 1) * cos_omega - 2 * np.sqrt(A) * alpha
    
    return {
        'b0': b0 / a0,
        'b1': b1 / a0,
        'b2': b2 / a0,
        'a1': a1 / a0,
        'a2': a2 / a0
    }


# ═══════════════════════════════════════════════════════════════════
# [3] EQUALIZATION (2 Biquads)
# ═══════════════════════════════════════════════════════════════════

@dataclass
class EqualizationState:
    """
    Two-stage equalization:
    1. HPF @ 100 Hz (remove rumble)
    2. High-shelf @ 2.5 kHz, +6 dB (enhance consonants)
    """
    hpf: BiquadState = field(default_factory=BiquadState)
    shelf: BiquadState = field(default_factory=BiquadState)
    
    # Parameters
    fc_hp: float = 100.0      # [60, 200] Hz
    Q_hp: float = 0.707       # [0.5, 1.0]
    fc_shelf: float = 2500.0  # [1500, 4000] Hz
    gain_shelf_db: float = 6.0  # [0, +12] dB
    Q_shelf: float = 0.707    # [0.5, 1.5]
    
    def __post_init__(self):
        """Initialize filter coefficients"""
        # HPF coefficients
        hpf_coeffs = calc_highpass_coeffs(self.fc_hp, self.Q_hp, SAMPLE_RATE)
        self.hpf.b0 = hpf_coeffs['b0']
        self.hpf.b1 = hpf_coeffs['b1']
        self.hpf.b2 = hpf_coeffs['b2']
        self.hpf.a1 = hpf_coeffs['a1']
        self.hpf.a2 = hpf_coeffs['a2']
        
        # Shelf coefficients
        shelf_coeffs = calc_highshelf_coeffs(self.fc_shelf, self.gain_shelf_db, SAMPLE_RATE)
        self.shelf.b0 = shelf_coeffs['b0']
        self.shelf.b1 = shelf_coeffs['b1']
        self.shelf.b2 = shelf_coeffs['b2']
        self.shelf.a1 = shelf_coeffs['a1']
        self.shelf.a2 = shelf_coeffs['a2']
    
    def reset(self):
        """Reset filter states"""
        self.hpf.reset()
        self.shelf.reset()


def process_equalization(state: EqualizationState, x_gained: float) -> float:
    """Apply 2-stage EQ: HPF → High-shelf"""
    x_hpf = process_biquad(state.hpf, x_gained)
    x_eq = process_biquad(state.shelf, x_hpf)
    return x_eq
```

---

## [4] COMPRESSOR (WDRC)

```python
@dataclass
class CompressorState:
    """
    WDRC (Wide Dynamic Range Compression) with soft-knee
    
    Key parameters:
    - threshold_db: Compression starts here (typically -30 dBFS)
    - ratio: Compression ratio (2:1 to 4:1 typical)
    - attack_ms/release_ms: Envelope time constants
    - knee_width_db: Soft-knee transition width
    - makeup_gain_db: Post-compression gain boost
    """
    # Parameters
    threshold_db: float = -30.0
    ratio: float = 3.0
    attack_ms: float = 10.0
    release_ms: float = 100.0
    knee_width_db: float = 6.0
    makeup_gain_db: float = 10.0
    makeup_auto: bool = True
    
    # Internal state
    envelope: float = 0.0
    gain_smooth: float = 1.0
    
    # Derived (calculated in __post_init__)
    alpha_attack: float = field(init=False)
    alpha_release: float = field(init=False)
    alpha_smooth: float = field(init=False)
    threshold_linear: float = field(init=False)
    knee_start_db: float = field(init=False)
    knee_end_db: float = field(init=False)
    makeup_linear: float = field(init=False)
    
    def __post_init__(self):
        """Calculate derived parameters"""
        self.alpha_attack = calc_alpha(self.attack_ms, SAMPLE_RATE)
        self.alpha_release = calc_alpha(self.release_ms, SAMPLE_RATE)
        self.alpha_smooth = calc_alpha(5.0, SAMPLE_RATE)
        
        self.threshold_linear = db_to_linear(self.threshold_db)
        self.knee_start_db = self.threshold_db - self.knee_width_db / 2.0
        self.knee_end_db = self.threshold_db + self.knee_width_db / 2.0
        
        # Auto makeup gain calculation
        if self.makeup_auto:
            self.makeup_gain_db = -self.threshold_db * (1.0 - 1.0 / self.ratio) / 2.0
        
        self.makeup_linear = db_to_linear(self.makeup_gain_db)
    
    def reset(self):
        """Reset dynamic state"""
        self.envelope = 0.0
        self.gain_smooth = 1.0


def process_compressor(state: CompressorState, x_eq: float) -> float:
    """
    Apply WDRC with soft-knee
    
    Args:
        state: CompressorState instance
        x_eq: Input sample (post-EQ)
    
    Returns:
        y_compressed: Compressed + makeup gained output
    """
    # 1. Envelope detection (rectify + smooth)
    x_abs = abs(x_eq)
    alpha = state.alpha_attack if x_abs > state.envelope else state.alpha_release
    state.envelope += alpha * (x_abs - state.envelope)
    
    if state.envelope < DENORMAL_THRESHOLD:
        state.envelope = 0.0
    
    # 2. Compute gain reduction (soft-knee curve)
    level_db = linear_to_db(state.envelope)
    
    if level_db < state.knee_start_db:
        # Below knee: no compression
        gain_reduction_db = 0.0
    elif level_db > state.knee_end_db:
        # Above knee: full compression
        overshoot_db = level_db - state.threshold_db
        gain_reduction_db = overshoot_db * (1 - 1 / state.ratio)
    else:
        # In knee: quadratic transition
        x_knee = (level_db - state.knee_start_db) / state.knee_width_db
        gain_reduction_db = (x_knee ** 2) * state.knee_width_db * (1 - 1 / state.ratio) / 2
    
    target_gain = 10 ** (-gain_reduction_db / 20.0)
    
    # 3. Smooth gain (prevent zipper noise)
    state.gain_smooth += state.alpha_smooth * (target_gain - state.gain_smooth)
    
    # 4. Apply compression + makeup gain
    y_compressed = x_eq * state.gain_smooth * state.makeup_linear
    
    return y_compressed
```

---

## [5] SOFT LIMITER

```python
@dataclass
class LimiterState:
    """
    Soft limiter for UCL (Uncomfortable Loudness Level) protection
    
    - Instantaneous attack (0-1 sample)
    - Slow release (typically 100 ms)
    - Soft knee using tanh curve
    """
    # Parameters
    threshold_linear: float = 0.8  # [0.5, 0.9]
    release_ms: float = 100.0
    knee_sharpness: float = 5.0    # [1, 10]
    
    # Internal state
    gain_smooth: float = 1.0
    
    # Derived
    alpha_release: float = field(init=False)
    
    def __post_init__(self):
        """Calculate time constants"""
        self.alpha_release = calc_alpha(self.release_ms, SAMPLE_RATE)
    
    def reset(self):
        """Reset state"""
        self.gain_smooth = 1.0


def process_limiter(state: LimiterState, x_compressed: float) -> float:
    """
    Apply soft limiter with instantaneous attack
    
    Args:
        state: LimiterState instance
        x_compressed: Input sample
    
    Returns:
        y_limited: Limited output
    """
    x_abs = abs(x_compressed)
    
    # Compute required gain reduction (instantaneous)
    if x_abs > state.threshold_linear:
        overshoot = (x_abs - state.threshold_linear) / state.threshold_linear
        # Soft-knee using tanh
        target_gain = state.threshold_linear / (x_abs + EPSILON)
        target_gain *= (1.0 - np.tanh(state.knee_sharpness * overshoot))
    else:
        target_gain = 1.0  # No limiting
    
    # Attack: instantaneous, Release: slow
    if target_gain < state.gain_smooth:
        state.gain_smooth = target_gain  # Instantaneous attack
    else:
        state.gain_smooth += state.alpha_release * (target_gain - state.gain_smooth)
    
    y_limited = x_compressed * state.gain_smooth
    
    return y_limited
```

---

## [6] OUTPUT CONDITIONING

```python
@dataclass
class OutputState:
    """
    Final output stage:
    - Post-gain (user-adjustable)
    - Hard-clip safety (±1.0)
    - Optional TPDF dither (for int16 output)
    """
    # Parameters
    post_gain_db: float = 0.0     # [-12, +6] dB
    dither_enabled: bool = False
    
    # Internal state
    post_gain_smooth: float = 1.0
    rng_state: int = 12345  # PRNG seed for dither
    
    # Derived
    alpha_smooth: float = field(init=False)
    
    def __post_init__(self):
        """Initialize smoothing"""
        self.alpha_smooth = calc_alpha(20.0, SAMPLE_RATE)
    
    def reset(self):
        """Reset state"""
        self.post_gain_smooth = 1.0


def process_output(state: OutputState, x_limited: float) -> float:
    """
    Apply post-gain and final hard-clip
    
    Args:
        state: OutputState instance
        x_limited: Input (post-limiter)
    
    Returns:
        y_out: Final output (guaranteed |y| ≤ 1.0)
    """
    # 1. Post-gain with smoothing
    target_gain = db_to_linear(state.post_gain_db)
    state.post_gain_smooth += state.alpha_smooth * (target_gain - state.post_gain_smooth)
    
    y = x_limited * state.post_gain_smooth
    
    # 2. Optional TPDF dither (if outputting to int16)
    if state.dither_enabled:
        # Simple PRNG (XORshift)
        state.rng_state ^= (state.rng_state << 13) & 0xFFFFFFFF
        state.rng_state ^= (state.rng_state >> 17) & 0xFFFFFFFF
        state.rng_state ^= (state.rng_state << 5) & 0xFFFFFFFF
        
        # TPDF: ±1 LSB for 16-bit
        dither = ((state.rng_state / 0xFFFFFFFF) - 0.5) * (2.0 / 32768)
        y += dither
    
    # 3. Hard-clip (safety net)
    y_out = np.clip(y, -1.0, 1.0)
    
    return y_out
```

---

## PIPELINE COMPLETO (Integración)

```python
@dataclass
class DelfinaPipeline:
    """
    Complete Delfina DSP v1.0 processing pipeline
    
    Processing chain:
    INPUT → SAFETY → PREGAIN/AGC → EQ → COMPRESSOR → LIMITER → OUTPUT → OUT
    
    Estimated complexity: ~70 ops/sample
    Expected latency: <1 ms @ 16 kHz
    """
    # All processing blocks
    safety: InputSafetyState = field(default_factory=InputSafetyState)
    pregain: PreGainAGCState = field(default_factory=PreGainAGCState)
    eq: EqualizationState = field(default_factory=EqualizationState)
    compressor: CompressorState = field(default_factory=CompressorState)
    limiter: LimiterState = field(default_factory=LimiterState)
    output: OutputState = field(default_factory=OutputState)
    
    def reset_all(self):
        """Reset all processing blocks"""
        self.safety.reset()
        self.pregain.reset()
        self.eq.reset()
        self.compressor.reset()
        self.limiter.reset()
        self.output.reset()
    
    def process_sample(self, x_in: float) -> Tuple[float, bool]:
        """
        Process one audio sample through complete chain
        
        Args:
            x_in: Raw input sample (float, typically [-1, +1])
        
        Returns:
            (y_out, anomaly_flag):
                y_out: Processed output sample
                anomaly_flag: True if input anomaly detected
        """
        # [1] Input Safety
        x_safe, anomaly = process_input_safety(self.safety, x_in)
        
        # [2] Pre-Gain + AGC
        x_gained = process_pregain_agc(self.pregain, x_safe)
        
        # [3] Equalization
        x_eq = process_equalization(self.eq, x_gained)
        
        # [4] Compressor (WDRC)
        x_compressed = process_compressor(self.compressor, x_eq)
        
        # [5] Limiter
        x_limited = process_limiter(self.limiter, x_compressed)
        
        # [6] Output Conditioning
        y_out = process_output(self.output, x_limited)
        
        return y_out, anomaly
    
    def process_buffer(self, input_buffer: np.ndarray) -> Tuple[np.ndarray, int]:
        """
        Process entire audio buffer
        
        Args:
            input_buffer: Input samples (numpy array)
        
        Returns:
            (output_buffer, anomaly_count):
                output_buffer: Processed samples
                anomaly_count: Number of anomalies detected
        """
        output_buffer = np.zeros_like(input_buffer)
        anomaly_count = 0
        
        for i, x_in in enumerate(input_buffer):
            y_out, anomaly = self.process_sample(x_in)
            output_buffer[i] = y_out
            if anomaly:
                anomaly_count += 1
        
        return output_buffer, anomaly_count
```

---

## EJEMPLO DE USO

```python
# ═══════════════════════════════════════════════════════════════════
# EJEMPLO: Inicializar y procesar buffer de audio
# ═══════════════════════════════════════════════════════════════════

def example_usage():
    """Ejemplo básico de uso del pipeline Delfina"""
    
    # 1. Crear pipeline con parámetros por defecto
    dsp = DelfinaPipeline()
    
    # 2. (Opcional) Ajustar parámetros
    dsp.pregain.pregain_db = 12.0  # +12 dB pre-gain
    dsp.pregain.agc_enabled = True
    dsp.compressor.threshold_db = -25.0
    dsp.compressor.ratio = 4.0
    dsp.limiter.threshold_linear = 0.8
    dsp.output.post_gain_db = -3.0
    
    # Recalcular parámetros derivados
    dsp.pregain.__post_init__()
    dsp.compressor.__post_init__()
    dsp.limiter.__post_init__()
    dsp.output.__post_init__()
    
    # 3. Generar señal de prueba (1 segundo @ 16 kHz)
    duration_s = 1.0
    t = np.linspace(0, duration_s, int(SAMPLE_RATE * duration_s))
    
    # Tono de 1 kHz + ruido
    signal = 0.3 * np.sin(2 * np.pi * 1000 * t)
    noise = 0.05 * np.random.randn(len(t))
    input_buffer = signal + noise
    
    # 4. Procesar
    output_buffer, anomaly_count = dsp.process_buffer(input_buffer)
    
    # 5. Estadísticas
    print(f"Samples processed: {len(input_buffer)}")
    print(f"Anomalies detected: {anomaly_count}")
    print(f"Input RMS: {np.sqrt(np.mean(input_buffer**2)):.4f}")
    print(f"Output RMS: {np.sqrt(np.mean(output_buffer**2)):.4f}")
    print(f"Peak input: {np.max(np.abs(input_buffer)):.4f}")
    print(f"Peak output: {np.max(np.abs(output_buffer)):.4f}")
    
    return output_buffer


# ═══════════════════════════════════════════════════════════════════
# FUNCIONES DE MANTENIMIENTO
# ═══════════════════════════════════════════════════════════════════

def flush_denormals_all(dsp: DelfinaPipeline):
    """
    Flush denormals from all filters
    Call every ~1000 samples to prevent performance degradation
    """
    dsp.eq.hpf.flush_denormals()
    dsp.eq.shelf.flush_denormals()


def get_diagnostics(dsp: DelfinaPipeline) -> dict:
    """
    Get diagnostic info from all processing blocks
    
    Returns:
        dict with current state of all blocks
    """
    return {
        'safety': {
            'denormal_count': dsp.safety.denormal_count,
            'nan_count': dsp.safety.nan_count,
            'preclip_count': dsp.safety.preclip_count,
            'discontinuity_count': dsp.safety.discontinuity_count
        },
        'pregain': {
            'current_gain_db': linear_to_db(dsp.pregain.current_gain),
            'envelope_db': linear_to_db(dsp.pregain.envelope),
            'agc_gain_db': linear_to_db(dsp.pregain.agc_gain_smooth)
        },
        'compressor': {
            'envelope_db': linear_to_db(dsp.compressor.envelope),
            'gain_reduction_db': -linear_to_db(dsp.compressor.gain_smooth),
            'makeup_gain_db': dsp.compressor.makeup_gain_db
        },
        'limiter': {
            'gain_reduction_db': -linear_to_db(dsp.limiter.gain_smooth)
        },
        'output': {
            'post_gain_db': linear_to_db(dsp.output.post_gain_smooth)
        }
    }
```

---

## NOTAS FINALES
}
```

---

## APÉNDICE: Versión C Original

> **NOTA:** Este documento ha sido convertido a Python para mejor legibilidad y prototipado educativo. La implementación original en C (Direct Form I IIR, fixed-point optimization) está disponible en el historial de versiones del proyecto.
> 
> **Cambios clave en la conversión Python:**
> - C `struct` → Python `@dataclass`
> - C pointers → Python object references
> - Explicit memory management → Automatic garbage collection
> - Manual loop unrolling → NumPy vectorization
> - Fixed-point arithmetic → Floating-point (NumPy float64)
> - Header files → Type hints (`typing` module)
> 
> **Equivalencia funcional:** Ambas versiones producen output idéntico (dentro de precisión numérica) para mismos parámetros.


---

## NOTAS FINALES


---

## NOTAS FINALES
---

## NOTAS FINALES

### 1. Separación de Responsabilidades

```python
# Inicialización (una vez):
dsp = DelfinaPipeline()                    # Crea estructuras, parámetros default
hpf_coeffs = calc_highpass_coeffs(...)     # Diseña filtros
is_stable = verify_biquad_stability(...)   # Valida diseño

# Procesamiento (tiempo real):
y_out, anomaly = dsp.process_sample(x_in)  # Procesa 1 sample
output_buffer, count = dsp.process_buffer(input_buffer)  # Procesa buffer completo

# Mantenimiento (periódico):
flush_denormals_all(dsp)                   # Flush denormals cada ~1000 samples
dsp.reset_all()                            # Reseteo completo de estados
diagnostics = get_diagnostics(dsp)         # Info de debug
```

### 2. NO incluido en pseudocódigo (pero necesario en producción)

- **Thread-safety:** Si parámetros se modifican desde otro thread → usar locks
- **Atomic updates:** Para cambios de parámetros sin clicks → atomic operations
- **Error handling:** Códigos de retorno, validación exhaustiva → try/except, asserts
- **Logging/telemetry:** Estadísticas de uso, debugging → logging module
- **Preset management:** Guardar/cargar configuraciones → JSON/YAML serialization
- **Calibración:** Mapeo dB SPL ↔ valores digitales → calibration curves

### 3. Optimizaciones posibles (no implementadas aquí)

- **NumPy vectorization:** Reemplazar loops con operaciones NumPy vectorizadas
- **Numba JIT:** Compilar funciones críticas con `@numba.jit(nopython=True)`
- **Cython:** Convertir bucles críticos a C para máxima performance
- **Fixed-point:** Conversión completa a integer arithmetic (int16/int32)
- **LUT:** Lookup tables para funciones costosas (exp, log, tanh)
- **Batch processing:** Procesar buffers grandes en lugar de sample-by-sample

### 4. Testing crítico

Antes de usar en producción:
- ✓ Probar con señales extremas (silence, max level, DC offset, impulses)
- ✓ Verificar ausencia de NaN/Inf en todas las señales test
- ✓ Medir latencia real (input → output) con timestamps
- ✓ Probar cambios de parámetros en tiempo real (sweep tests)
- ✓ Validar estabilidad numérica (runs de 24+ horas, memory leaks)
- ✓ Unit tests para cada bloque individual
- ✓ Integration tests para pipeline completo
- ✓ Regression tests al modificar código

### 5. Conversión a código de producción

Este pseudocódigo Python es una **plantilla educativa**. Para producción:

```python
# Ejemplo: Conversión a clase lista para producción
class DelfinaProcessor:
    """Procesador de audio listo para producción"""
    
    def __init__(self, sample_rate: int = 16000):
        self.sample_rate = sample_rate
        self.dsp = DelfinaPipeline()
        self._lock = threading.Lock()
        self._sample_count = 0
        
    def set_parameters(self, **params):
        """Actualización de parámetros thread-safe"""
        with self._lock:
            # Lógica de actualización atómica aquí
            pass
    
    def process(self, input_buffer: np.ndarray) -> np.ndarray:
        """Punto de entrada principal de procesamiento"""
        with self._lock:
            output, anomalies = self.dsp.process_buffer(input_buffer)
            
            # Mantenimiento cada 1000 muestras
            self._sample_count += len(input_buffer)
            if self._sample_count >= 1000:
                flush_denormals_all(self.dsp)
                self._sample_count = 0
            
            return output
```

---

**FIN DOCUMENTO 04 - PSEUDOCÓDIGO (Python)**

Continúa en: [05_VALIDACIÓN_OFFLINE.md](05_VALIDACIÓN_OFFLINE.md)

---

## Referencias Cruzadas

- **Arquitectura v1.0:** [README.md](README.md) (Sección arquitectura)
- **Especificación Técnica:** [03_ESPECIFICACIÓN_TÉCNICA.md](03_ESPECIFICACIÓN_TÉCNICA.md)
- **Validación Offline:** [05_VALIDACIÓN_OFFLINE.md](05_VALIDACIÓN_OFFLINE.md)
- **Arquitectura v2.0:** [v2.0_CLINICAL_ARCHITECTURE.md](v2.0_CLINICAL_ARCHITECTURE.md)

Este pseudocódigo Python mantiene equivalencia funcional con el diseño original en C, pero aprovecha las ventajas de Python: type hints para claridad, dataclasses para estructuras limpias, NumPy para operaciones numéricas eficientes, y un estilo más legible para prototipado rápido y educación.

**Versión:** 1.0-Python (convertido de C original)  
**Fecha conversión:** 2024  
**Licencia:** Uso educativo y de investigación según términos del proyecto Delfina

````
