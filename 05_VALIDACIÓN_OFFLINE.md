# Plan de Validación Offline - visualize.py

**Objetivo:** Definir herramienta Python para análisis, debugging y validación del pipeline DSP  
**Restricción:** Estrictamente separado del código de producción (tiempo real)  
**Uso:** Offline, post-procesamiento, métricas, gráficos

---

## FILOSOFÍA DE SEPARACIÓN

```
┌─────────────────────────────────────────────────────────────┐
│  PRODUCCIÓN (C/C++, tiempo real)                           │
│  - Sample-by-sample processing                             │
│  - Latencia crítica                                        │
│  - Sin librerías pesadas (solo math.h)                     │
│  - Fixed-point ready                                       │
│  → Genera: señales de salida (archivos .wav, .f32, etc.)  │
└─────────────────────────────────────────────────────────────┘
                          ↓
              (archivos intermedios)
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  ANÁLISIS (Python, offline)                                │
│  - visualize.py                                            │
│  - Librerías: numpy, scipy, matplotlib, soundfile          │
│  - Procesamiento batch                                     │
│  - Métricas, gráficos, comparaciones                       │
│  → Genera: plots, reportes, métricas numéricas            │
└─────────────────────────────────────────────────────────────┘
```

**REGLA DE ORO:** `visualize.py` NUNCA importa ni ejecuta código DSP de producción.  
Solo lee archivos de audio pre-generados.

---

## ESTRUCTURA visualize.py

```python
#!/usr/bin/env python3
"""
visualize.py - Herramienta de validación offline para Delfina DSP

Uso:
    python visualize.py --input input.wav --output output.wav --report report.html
    python visualize.py --test impulse --output impulse_response.png
    python visualize.py --compare ref.wav test.wav --metric all

Requisitos:
    - Python 3.8+
    - numpy, scipy, matplotlib, soundfile
"""

import numpy as np
import matplotlib.pyplot as plt
import soundfile as sf
from scipy import signal
from scipy.fft import fft, fftfreq
import argparse
from pathlib import Path
from dataclasses import dataclass
from typing import Tuple, Dict, List

# ═══════════════════════════════════════════════════════════════════
# CONFIGURACIÓN
# ═══════════════════════════════════════════════════════════════════

FS = 16000  # Sample rate (debe coincidir con pipeline DSP)
EPSILON = 1e-10

@dataclass
class AudioMetrics:
    """Métricas calculadas sobre señal de audio"""
    peak_level: float          # Peak absoluto (linear)
    peak_db: float             # Peak en dBFS
    rms_level: float           # RMS (linear)
    rms_db: float              # RMS en dBFS
    crest_factor_db: float     # Peak/RMS en dB
    clipping_rate: float       # % de samples clipped
    dynamic_range_db: float    # Rango entre peak y ruido de fondo
    thd_estimate: float        # Total Harmonic Distortion (%)
    zero_crossing_rate: float  # Tasa de cruces por cero
    has_nan: bool              # Presencia de NaN
    has_inf: bool              # Presencia de Inf
    
@dataclass
class SignalComparisonMetrics:
    """Métricas de comparación entre dos señales"""
    mse: float                 # Mean Squared Error
    rmse: float                # Root MSE
    mae: float                 # Mean Absolute Error
    snr_db: float              # Signal-to-Noise Ratio
    correlation: float         # Correlación [-1, 1]
    max_error: float           # Error máximo absoluto

# ═══════════════════════════════════════════════════════════════════
# FUNCIONES DE MÉTRICAS
# ═══════════════════════════════════════════════════════════════════

def compute_metrics(signal_data: np.ndarray) -> AudioMetrics:
    """
    Calcula métricas comprehensivas sobre señal de audio
    
    Args:
        signal_data: Array 1D de samples (float, rango típico [-1, 1])
    
    Returns:
        AudioMetrics con todas las métricas calculadas
    """
    # Protección básica
    signal_data = np.asarray(signal_data, dtype=np.float64)
    
    # Peak level
    peak_level = np.max(np.abs(signal_data))
    peak_db = 20 * np.log10(peak_level + EPSILON)
    
    # RMS level
    rms_level = np.sqrt(np.mean(signal_data ** 2))
    rms_db = 20 * np.log10(rms_level + EPSILON)
    
    # Crest factor
    crest_factor_db = peak_db - rms_db
    
    # Clipping rate (threshold: |x| >= 0.99)
    clipped = np.sum(np.abs(signal_data) >= 0.99)
    clipping_rate = 100.0 * clipped / len(signal_data)
    
    # Dynamic range (estimado: diferencia entre peak y percentil 1)
    noise_floor = np.percentile(np.abs(signal_data), 1)
    dynamic_range_db = 20 * np.log10((peak_level + EPSILON) / (noise_floor + EPSILON))
    
    # THD (estimado, simplificado para 1 kHz test tone)
    thd_estimate = estimate_thd(signal_data, FS, fundamental_freq=1000.0)
    
    # Zero-crossing rate
    zero_crossings = np.sum(np.diff(np.sign(signal_data)) != 0)
    zero_crossing_rate = zero_crossings / len(signal_data)
    
    # NaN/Inf detection
    has_nan = np.any(np.isnan(signal_data))
    has_inf = np.any(np.isinf(signal_data))
    
    return AudioMetrics(
        peak_level=peak_level,
        peak_db=peak_db,
        rms_level=rms_level,
        rms_db=rms_db,
        crest_factor_db=crest_factor_db,
        clipping_rate=clipping_rate,
        dynamic_range_db=dynamic_range_db,
        thd_estimate=thd_estimate,
        zero_crossing_rate=zero_crossing_rate,
        has_nan=has_nan,
        has_inf=has_inf
    )

def estimate_thd(signal_data: np.ndarray, fs: float, fundamental_freq: float) -> float:
    """
    Estima THD para tono puro (simplificado)
    
    Nota: Asume señal es principalmente tone @ fundamental_freq
    """
    # FFT
    N = len(signal_data)
    spectrum = np.abs(fft(signal_data))[:N//2]
    freqs = fftfreq(N, 1/fs)[:N//2]
    
    # Encontrar bin de fundamental
    fund_bin = np.argmin(np.abs(freqs - fundamental_freq))
    fund_magnitude = spectrum[fund_bin]
    
    # Aproximación: sumar armónicos (2f, 3f, 4f, 5f)
    harmonic_power = 0.0
    for h in [2, 3, 4, 5]:
        harm_freq = fundamental_freq * h
        if harm_freq < fs / 2:
            harm_bin = np.argmin(np.abs(freqs - harm_freq))
            harmonic_power += spectrum[harm_bin] ** 2
    
    # THD = sqrt(sum(harmonics^2)) / fundamental
    thd = 100.0 * np.sqrt(harmonic_power) / (fund_magnitude + EPSILON)
    return thd

def compare_signals(reference: np.ndarray, test: np.ndarray) -> SignalComparisonMetrics:
    """
    Compara dos señales (ej. entrada vs salida, o referencia vs implementación)
    
    Args:
        reference: Señal de referencia
        test: Señal bajo prueba
    
    Returns:
        SignalComparisonMetrics
    """
    # Alinear longitudes (tomar mínimo)
    min_len = min(len(reference), len(test))
    ref = reference[:min_len]
    tst = test[:min_len]
    
    # Error
    error = tst - ref
    mse = np.mean(error ** 2)
    rmse = np.sqrt(mse)
    mae = np.mean(np.abs(error))
    max_error = np.max(np.abs(error))
    
    # SNR
    signal_power = np.mean(ref ** 2)
    noise_power = mse
    snr_db = 10 * np.log10((signal_power + EPSILON) / (noise_power + EPSILON))
    
    # Correlación
    correlation = np.corrcoef(ref, tst)[0, 1]
    
    return SignalComparisonMetrics(
        mse=mse,
        rmse=rmse,
        mae=mae,
        snr_db=snr_db,
        correlation=correlation,
        max_error=max_error
    )

# ═══════════════════════════════════════════════════════════════════
# GENERACIÓN DE SEÑALES DE TEST
# ═══════════════════════════════════════════════════════════════════

def generate_test_signals(fs: float = 16000) -> Dict[str, np.ndarray]:
    """
    Genera conjunto mínimo de 8 señales de test
    
    Returns:
        Dict con nombre → señal (numpy array)
    """
    duration = 2.0  # segundos (ajustable)
    t = np.arange(0, duration, 1/fs)
    
    signals = {}
    
    # 1. Impulso
    impulse = np.zeros(len(t))
    impulse[int(0.5 * fs)] = 1.0  # Impulso en t=0.5s
    signals['impulse'] = impulse
    
    # 2. Escalón (step)
    step = np.zeros(len(t))
    step[int(0.5 * fs):] = 0.5  # Escalón de amplitud 0.5 en t=0.5s
    signals['step'] = step
    
    # 3. Seno 1 kHz
    sine_1k = 0.5 * np.sin(2 * np.pi * 1000 * t)
    signals['sine_1k'] = sine_1k
    
    # 4. Sweep logarítmico (100 Hz → 6000 Hz)
    f0, f1 = 100.0, 6000.0
    sweep = signal.chirp(t, f0, duration, f1, method='logarithmic')
    sweep *= 0.5  # Escalar a ±0.5
    signals['sweep_log'] = sweep
    
    # 5. Ruido blanco
    white_noise = np.random.randn(len(t)) * 0.1  # RMS ~ -20 dBFS
    signals['white_noise'] = white_noise
    
    # 6. Ruido rosa (aproximación simple)
    pink_noise = generate_pink_noise(len(t)) * 0.1
    signals['pink_noise'] = pink_noise
    
    # 7. Habla simulada (placeholder: noise burst con modulación)
    # En producción: usar señal de habla real (ej. TIMIT, LibriSpeech)
    speech_sim = generate_speech_like(t, fs)
    signals['speech_sim'] = speech_sim
    
    # 8. Transitorios (clicks)
    transients = np.zeros(len(t))
    for click_time in [0.3, 0.7, 1.1, 1.5]:  # Clicks periódicos
        idx = int(click_time * fs)
        if idx < len(transients):
            transients[idx:idx+10] = 0.8  # Click de 10 samples
    signals['transients'] = transients
    
    return signals

def generate_pink_noise(n_samples: int) -> np.ndarray:
    """
    Genera ruido rosa (aprox. mediante filtrado de white noise)
    """
    white = np.random.randn(n_samples)
    
    # Filtro simple para aproximar -3 dB/octave
    b, a = signal.butter(1, 0.5, btype='low')
    pink = signal.lfilter(b, a, white)
    
    # Normalizar
    pink = pink / np.max(np.abs(pink))
    return pink

def generate_speech_like(t: np.ndarray, fs: float) -> np.ndarray:
    """
    Genera señal speech-like (placeholder)
    Características: modulación de amplitud, contenido espectral 300-4000 Hz
    """
    # Envolvente modulada (simula fonemas)
    envelope = 0.3 + 0.2 * np.sin(2 * np.pi * 3 * t)  # 3 Hz modulation
    envelope += 0.1 * np.random.randn(len(t))  # Variabilidad
    envelope = np.clip(envelope, 0, 1)
    
    # Contenido espectral (filtrado de noise en banda habla)
    noise = np.random.randn(len(t))
    sos = signal.butter(4, [300/(fs/2), 4000/(fs/2)], btype='band', output='sos')
    speech_band = signal.sosfilt(sos, noise)
    
    # Aplicar envolvente
    speech_like = envelope * speech_band
    
    # Normalizar a RMS ~ -12 dBFS
    rms_target = 0.25
    rms_current = np.sqrt(np.mean(speech_like ** 2))
    speech_like = speech_like * (rms_target / (rms_current + EPSILON))
    
    return speech_like

# ═══════════════════════════════════════════════════════════════════
# FUNCIONES DE GRAFICACIÓN
# ═══════════════════════════════════════════════════════════════════

def plot_time_domain(signal_data: np.ndarray, fs: float, title: str = "Time Domain"):
    """Gráfico 1: Dominio temporal"""
    t = np.arange(len(signal_data)) / fs
    
    plt.figure(figsize=(12, 4))
    plt.plot(t, signal_data, linewidth=0.5)
    plt.xlabel('Time (s)')
    plt.ylabel('Amplitude')
    plt.title(title)
    plt.grid(True, alpha=0.3)
    plt.tight_layout()

def plot_overlay_comparison(input_sig: np.ndarray, output_sig: np.ndarray, 
                            fs: float, title: str = "Input vs Output"):
    """Gráfico 2: Overlay input/output"""
    min_len = min(len(input_sig), len(output_sig))
    t = np.arange(min_len) / fs
    
    plt.figure(figsize=(12, 5))
    plt.plot(t, input_sig[:min_len], label='Input', alpha=0.7, linewidth=0.8)
    plt.plot(t, output_sig[:min_len], label='Output', alpha=0.7, linewidth=0.8)
    plt.xlabel('Time (s)')
    plt.ylabel('Amplitude')
    plt.title(title)
    plt.legend()
    plt.grid(True, alpha=0.3)
    plt.tight_layout()

def plot_spectrogram(signal_data: np.ndarray, fs: float, title: str = "Spectrogram"):
    """Gráfico 3: Espectrograma"""
    plt.figure(figsize=(12, 6))
    f, t, Sxx = signal.spectrogram(signal_data, fs, nperseg=512, noverlap=256)
    plt.pcolormesh(t, f, 10 * np.log10(Sxx + EPSILON), shading='gouraud', cmap='viridis')
    plt.ylabel('Frequency (Hz)')
    plt.xlabel('Time (s)')
    plt.title(title)
    plt.colorbar(label='Power (dB)')
    plt.ylim([0, fs/2])
    plt.tight_layout()

def plot_magnitude_response(signal_data: np.ndarray, fs: float, 
                            title: str = "Magnitude Response"):
    """Gráfico 4: Respuesta en magnitud (FFT)"""
    N = len(signal_data)
    spectrum = np.abs(fft(signal_data))[:N//2]
    freqs = fftfreq(N, 1/fs)[:N//2]
    
    # Convertir a dB
    spectrum_db = 20 * np.log10(spectrum + EPSILON)
    
    plt.figure(figsize=(12, 5))
    plt.semilogx(freqs[1:], spectrum_db[1:])  # Omitir DC
    plt.xlabel('Frequency (Hz)')
    plt.ylabel('Magnitude (dB)')
    plt.title(title)
    plt.grid(True, which='both', alpha=0.3)
    plt.xlim([20, fs/2])
    plt.tight_layout()

def plot_phase_response(signal_data: np.ndarray, fs: float, 
                        title: str = "Phase Response"):
    """Gráfico 5: Respuesta en fase"""
    N = len(signal_data)
    spectrum = fft(signal_data)[:N//2]
    freqs = fftfreq(N, 1/fs)[:N//2]
    
    phase = np.angle(spectrum)
    
    plt.figure(figsize=(12, 5))
    plt.semilogx(freqs[1:], np.unwrap(phase[1:]))
    plt.xlabel('Frequency (Hz)')
    plt.ylabel('Phase (radians)')
    plt.title(title)
    plt.grid(True, which='both', alpha=0.3)
    plt.xlim([20, fs/2])
    plt.tight_layout()

def plot_histogram(signal_data: np.ndarray, title: str = "Amplitude Histogram"):
    """Gráfico 6: Histograma de amplitudes"""
    plt.figure(figsize=(10, 5))
    plt.hist(signal_data, bins=100, density=True, alpha=0.7, edgecolor='black')
    plt.xlabel('Amplitude')
    plt.ylabel('Probability Density')
    plt.title(title)
    plt.grid(True, alpha=0.3)
    plt.tight_layout()

def plot_envelope_tracking(signal_data: np.ndarray, fs: float, 
                           title: str = "Envelope Tracking"):
    """Gráfico 7: Tracking de envolvente (útil para ver compresión)"""
    # Calcular envolvente (Hilbert transform)
    analytic_signal = signal.hilbert(signal_data)
    envelope = np.abs(analytic_signal)
    
    t = np.arange(len(signal_data)) / fs
    
    plt.figure(figsize=(12, 5))
    plt.plot(t, signal_data, alpha=0.5, linewidth=0.5, label='Signal')
    plt.plot(t, envelope, 'r-', linewidth=1.5, label='Envelope')
    plt.plot(t, -envelope, 'r-', linewidth=1.5)
    plt.xlabel('Time (s)')
    plt.ylabel('Amplitude')
    plt.title(title)
    plt.legend()
    plt.grid(True, alpha=0.3)
    plt.tight_layout()

def plot_error_signal(input_sig: np.ndarray, output_sig: np.ndarray, fs: float,
                      title: str = "Error Signal (Output - Input)"):
    """Gráfico 8: Señal de error"""
    min_len = min(len(input_sig), len(output_sig))
    error = output_sig[:min_len] - input_sig[:min_len]
    t = np.arange(min_len) / fs
    
    plt.figure(figsize=(12, 4))
    plt.plot(t, error, linewidth=0.5)
    plt.xlabel('Time (s)')
    plt.ylabel('Error')
    plt.title(title)
    plt.grid(True, alpha=0.3)
    plt.tight_layout()

# ═══════════════════════════════════════════════════════════════════
# CRITERIOS DE ACEPTACIÓN (PASS/FAIL)
# ═══════════════════════════════════════════════════════════════════

def check_acceptance_criteria(metrics: AudioMetrics, signal_type: str) -> Tuple[bool, List[str]]:
    """
    Verifica si métricas cumplen criterios de aceptación
    
    Returns:
        (pass: bool, reasons: List[str])
    """
    passed = True
    reasons = []
    
    # Criterio 1: Sin NaN/Inf (crítico)
    if metrics.has_nan or metrics.has_inf:
        passed = False
        reasons.append("FAIL: NaN/Inf detected in signal")
    
    # Criterio 2: Clipping rate < 0.1%
    if metrics.clipping_rate > 0.1:
        passed = False
        reasons.append(f"FAIL: Clipping rate {metrics.clipping_rate:.3f}% > 0.1%")
    
    # Criterio 3: Peak level < -0.5 dBFS (safety margin)
    if metrics.peak_db > -0.5:
        passed = False
        reasons.append(f"FAIL: Peak level {metrics.peak_db:.2f} dBFS too high")
    
    # Criterio 4: Crest factor razonable (depende de tipo de señal)
    if signal_type == 'speech_sim':
        if metrics.crest_factor_db < 6 or metrics.crest_factor_db > 20:
            passed = False
            reasons.append(f"FAIL: Crest factor {metrics.crest_factor_db:.2f} dB out of range [6, 20]")
    
    # Criterio 5: THD < 3% (para tonos)
    if signal_type == 'sine_1k':
        if metrics.thd_estimate > 3.0:
            passed = False
            reasons.append(f"FAIL: THD {metrics.thd_estimate:.2f}% > 3%")
    
    # Criterio 6: Dynamic range suficiente
    if metrics.dynamic_range_db < 30:
        passed = False
        reasons.append(f"FAIL: Dynamic range {metrics.dynamic_range_db:.1f} dB < 30 dB")
    
    if passed:
        reasons.append("PASS: All criteria met")
    
    return passed, reasons

# ═══════════════════════════════════════════════════════════════════
# MAIN: WORKFLOW DE VALIDACIÓN
# ═══════════════════════════════════════════════════════════════════

def validate_dsp_pipeline(input_file: str, output_file: str, 
                         output_dir: str = "validation_output"):
    """
    Flujo completo de validación:
    1. Cargar input/output
    2. Calcular métricas
    3. Generar gráficos
    4. Verificar criterios
    5. Generar reporte
    """
    # Crear directorio de salida
    output_path = Path(output_dir)
    output_path.mkdir(exist_ok=True)
    
    # Cargar señales
    print(f"Loading signals...")
    input_sig, fs_in = sf.read(input_file)
    output_sig, fs_out = sf.read(output_file)
    
    assert fs_in == fs_out == FS, f"Sample rate mismatch: {fs_in} vs {fs_out} vs {FS}"
    
    # Calcular métricas
    print(f"Computing metrics...")
    input_metrics = compute_metrics(input_sig)
    output_metrics = compute_metrics(output_sig)
    comparison_metrics = compare_signals(input_sig, output_sig)
    
    # Generar gráficos
    print(f"Generating plots...")
    
    plot_time_domain(input_sig, FS, "Input Signal - Time Domain")
    plt.savefig(output_path / "01_input_time.png", dpi=150)
    plt.close()
    
    plot_time_domain(output_sig, FS, "Output Signal - Time Domain")
    plt.savefig(output_path / "02_output_time.png", dpi=150)
    plt.close()
    
    plot_overlay_comparison(input_sig, output_sig, FS, "Input vs Output Overlay")
    plt.savefig(output_path / "03_overlay.png", dpi=150)
    plt.close()
    
    plot_spectrogram(output_sig, FS, "Output Spectrogram")
    plt.savefig(output_path / "04_spectrogram.png", dpi=150)
    plt.close()
    
    plot_magnitude_response(output_sig, FS, "Output Magnitude Response")
    plt.savefig(output_path / "05_magnitude.png", dpi=150)
    plt.close()
    
    plot_phase_response(output_sig, FS, "Output Phase Response")
    plt.savefig(output_path / "06_phase.png", dpi=150)
    plt.close()
    
    plot_histogram(output_sig, "Output Amplitude Histogram")
    plt.savefig(output_path / "07_histogram.png", dpi=150)
    plt.close()
    
    plot_envelope_tracking(output_sig, FS, "Output Envelope Tracking")
    plt.savefig(output_path / "08_envelope.png", dpi=150)
    plt.close()
    
    plot_error_signal(input_sig, output_sig, FS, "Error Signal")
    plt.savefig(output_path / "09_error.png", dpi=150)
    plt.close()
    
    # Verificar criterios
    passed, reasons = check_acceptance_criteria(output_metrics, 'speech_sim')
    
    # Generar reporte
    print(f"Generating report...")
    report_lines = []
    report_lines.append("=" * 80)
    report_lines.append("DELFINA DSP VALIDATION REPORT")
    report_lines.append("=" * 80)
    report_lines.append(f"Input file:  {input_file}")
    report_lines.append(f"Output file: {output_file}")
    report_lines.append(f"Sample rate: {FS} Hz")
    report_lines.append("")
    
    report_lines.append("INPUT METRICS:")
    report_lines.append(f"  Peak:          {input_metrics.peak_db:.2f} dBFS")
    report_lines.append(f"  RMS:           {input_metrics.rms_db:.2f} dBFS")
    report_lines.append(f"  Crest Factor:  {input_metrics.crest_factor_db:.2f} dB")
    report_lines.append(f"  Clipping Rate: {input_metrics.clipping_rate:.4f}%")
    report_lines.append("")
    
    report_lines.append("OUTPUT METRICS:")
    report_lines.append(f"  Peak:          {output_metrics.peak_db:.2f} dBFS")
    report_lines.append(f"  RMS:           {output_metrics.rms_db:.2f} dBFS")
    report_lines.append(f"  Crest Factor:  {output_metrics.crest_factor_db:.2f} dB")
    report_lines.append(f"  Clipping Rate: {output_metrics.clipping_rate:.4f}%")
    report_lines.append(f"  THD:           {output_metrics.thd_estimate:.3f}%")
    report_lines.append(f"  Dynamic Range: {output_metrics.dynamic_range_db:.1f} dB")
    report_lines.append("")
    
    report_lines.append("COMPARISON METRICS:")
    report_lines.append(f"  SNR:           {comparison_metrics.snr_db:.2f} dB")
    report_lines.append(f"  RMSE:          {comparison_metrics.rmse:.6f}")
    report_lines.append(f"  Correlation:   {comparison_metrics.correlation:.4f}")
    report_lines.append(f"  Max Error:     {comparison_metrics.max_error:.6f}")
    report_lines.append("")
    
    report_lines.append("ACCEPTANCE CRITERIA:")
    for reason in reasons:
        report_lines.append(f"  {reason}")
    report_lines.append("")
    
    if passed:
        report_lines.append("✓ VALIDATION PASSED")
    else:
        report_lines.append("✗ VALIDATION FAILED")
    
    report_lines.append("=" * 80)
    
    # Guardar reporte
    report_text = "\n".join(report_lines)
    with open(output_path / "report.txt", "w") as f:
        f.write(report_text)
    
    print(report_text)
    print(f"\nValidation complete. Results saved to {output_path}/")

# ═══════════════════════════════════════════════════════════════════
# CLI
# ═══════════════════════════════════════════════════════════════════

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Delfina DSP Validation Tool")
    
    subparsers = parser.add_subparsers(dest='command', help='Command to execute')
    
    # Comando: validate
    validate_parser = subparsers.add_parser('validate', help='Validate DSP pipeline output')
    validate_parser.add_argument('--input', required=True, help='Input audio file (.wav)')
    validate_parser.add_argument('--output', required=True, help='Output audio file (.wav)')
    validate_parser.add_argument('--output-dir', default='validation_output', help='Output directory')
    
    # Comando: generate-test
    test_parser = subparsers.add_parser('generate-test', help='Generate test signals')
    test_parser.add_argument('--output-dir', default='test_signals', help='Output directory')
    
    args = parser.parse_args()
    
    if args.command == 'validate':
        validate_dsp_pipeline(args.input, args.output, args.output_dir)
    
    elif args.command == 'generate-test':
        output_path = Path(args.output_dir)
        output_path.mkdir(exist_ok=True)
        
        signals = generate_test_signals(FS)
        for name, sig in signals.items():
            filename = output_path / f"{name}.wav"
            sf.write(filename, sig, FS)
            print(f"Generated: {filename}")
    
    else:
        parser.print_help()
```

---

## TABLA RESUMEN: 8+ SEÑALES DE TEST

| # | Señal | Duración | Propósito | Métricas Clave |
|---|-------|----------|-----------|----------------|
| 1 | **Impulso** | 2s | Respuesta impulsional, ring-down filtros | Peak response, settling time |
| 2 | **Escalón** | 2s | Respuesta transitoria, HPF behavior | DC blocking, overshoot |
| 3 | **Seno 1kHz** | 2s | Distorsión armónica, linealidad | THD, phase shift |
| 4 | **Sweep log** | 2s | Respuesta frecuencial completa | Magnitude/phase vs freq |
| 5 | **Ruido blanco** | 2s | Coloración espectral, EQ | Spectrum shape |
| 6 | **Ruido rosa** | 2s | Naturalness, WDRC behavior | RMS stability |
| 7 | **Habla simulada** | 2s | Inteligibilidad proxy, compresión | Crest factor, modulation |
| 8 | **Transitorios** | 2s | Limiter response, attack time | Peak limiting, overshoot |
| 9 | *Habla real* | Variable | (Opcional) Validación realista | Subjective + STI |
| 10 | *Mix habla+ruido* | Variable | (Opcional) SNR improvement | Output SNR gain |

---

## TABLA RESUMEN: 10+ MÉTRICAS

| # | Métrica | Unidad | Threshold | Propósito |
|---|---------|--------|-----------|-----------|
| 1 | **Peak Level** | dBFS | < -0.5 dBFS | Protección clipping |
| 2 | **RMS Level** | dBFS | -30 a -10 dBFS | Nivel promedio adecuado |
| 3 | **Crest Factor** | dB | 10-14 dB (habla) | Preservación dinámica |
| 4 | **THD** | % | < 3% | Linealidad |
| 5 | **Clipping Rate** | % | < 0.1% | Distorsión hard-clip |
| 6 | **Estabilidad** | bool | 0 NaN/Inf | Seguridad numérica |
| 7 | **SNR** | dB | > 40 dB | Relación señal/error |
| 8 | **Group Delay** | ms | < 5 ms | Latencia percibida |
| 9 | **Dynamic Range** | dB | > 30 dB | Resolución efectiva |
| 10 | **Intelligibility Proxy** | - | (Placeholder) | STI/STOI aproximado |
| 11 | **CPU Cost Proxy** | ops/sample | < 100 | Viabilidad tiempo real |

---

## UMBRALES DE ACEPTACIÓN (PASS/FAIL)

```python
ACCEPTANCE_THRESHOLDS = {
    'critical': {
        'has_nan': False,           # Zero tolerance
        'has_inf': False,           # Zero tolerance
        'clipping_rate_max': 0.1,  # %
        'peak_db_max': -0.5,        # dBFS
    },
    'high_priority': {
        'thd_max': 3.0,             # % (para tonos)
        'snr_min': 40.0,            # dB
        'dynamic_range_min': 30.0,  # dB
    },
    'medium_priority': {
        'crest_factor_min': 6.0,    # dB (speech)
        'crest_factor_max': 20.0,   # dB (speech)
        'rms_db_min': -30.0,        # dBFS
        'rms_db_max': -10.0,        # dBFS
    }
}
```

**Filosofía:**
- **Critical:** Fallo automático, indica bug fundamental
- **High Priority:** Fallo indica problema de calidad serio
- **Medium Priority:** Warning, revisar pero no bloqueante

---

## GRÁFICOS MÍNIMOS (8+)

1. **Time Plot (Input):** Visualizar forma de onda entrada
2. **Time Plot (Output):** Visualizar forma de onda salida
3. **Overlay (In/Out):** Comparar directamente transformación
4. **Spectrogram:** Contenido tiempo-frecuencia
5. **Magnitude Response:** Respuesta frecuencial (FFT)
6. **Phase Response:** Fase vs frecuencia
7. **Histogram:** Distribución de amplitudes
8. **Envelope Tracking:** Comportamiento compresor/limiter
9. **Error Signal:** Diferencia output - input
10. **(Opcional) Group Delay:** Estimación de retardo por grupo

---

## FLUJO DE TRABAJO TÍPICO

```bash
# Paso 1: Generar señales de test
python visualize.py generate-test --output-dir test_signals/

# Paso 2: Procesar con DSP (ejecutar pipeline de producción)
# (Esto se hace FUERA de visualize.py, en código DSP C/C++)
./delfina_dsp --input test_signals/sine_1k.wav --output processed/sine_1k_out.wav

# Paso 3: Validar salida
python visualize.py validate \
    --input test_signals/sine_1k.wav \
    --output processed/sine_1k_out.wav \
    --output-dir validation_results/sine_1k/

# Paso 4: Revisar reporte y gráficos
cat validation_results/sine_1k/report.txt
open validation_results/sine_1k/*.png

# Paso 5: Iterar si necesario
```

---

## EXTENSIONES FUTURAS

### 1. Métricas Avanzadas de Inteligibilidad
- **STOI (Short-Time Objective Intelligibility):** Correlación con inteligibilidad subjetiva
- **PESQ (Perceptual Evaluation of Speech Quality):** Calidad percibida
- **Implementation:** Usar librerías existentes (pystoi, pypesq)

### 2. Análisis de Latencia
- **Cross-correlation:** Medir delay exacto entre input/output
- **Group delay:** Calcular por bandas de frecuencia
- **Phase linearity:** Verificar distorsión de fase

### 3. Análisis de Estabilidad Long-Term
- **Run por 24 horas:** Verificar drift, memory leaks
- **Stress test:** Señales extremas (full-scale, silence, transients rápidos)

### 4. Comparación con Referencias
- **Golden reference:** Comparar con implementación de referencia (si existe)
- **Regression testing:** Detectar cambios no intencionados entre versiones

### 5. Reporte HTML Interactivo
- **Plotly:** Gráficos interactivos
- **Jinja2:** Template HTML con métricas embebidas
- **Dashboard:** Vue.js/React para UI avanzada

---

**FIN DOCUMENTO 05 - VALIDACIÓN OFFLINE**

Continúa en: `06_RIESGOS_Y_LÍMITES.md`
