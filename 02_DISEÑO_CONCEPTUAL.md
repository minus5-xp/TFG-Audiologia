# Diseño Conceptual - Justificación para Audífonos

**Target:** Personas con pérdida auditiva (hipoacusia neurosensorial leve a moderada)  
**Prioridad 1:** Inteligibilidad del habla  
**Prioridad 2:** Confort acústico (evitar molestia por sonidos fuertes)  
**Prioridad 3:** Baja latencia (evitar eco/desincronización labial)

---

## CONTEXTO AUDIOLÓGICO SIMPLIFICADO

### Características de la hipoacusia neurosensorial:
1. **Pérdida de sensibilidad:** Umbrales auditivos elevados (especialmente altas frecuencias)
2. **Reclutamiento (recruitment):** Crecimiento anormal de la sonoridad
   - Sonidos débiles inaudibles
   - Sonidos fuertes molestos/dolorosos rápidamente
   - Rango dinámico reducido (~30-40 dB vs 100 dB en normoyente)
3. **Pérdida de selectividad frecuencial:** Menor resolución espectral
4. **Pérdida de resolución temporal:** Dificultad con transitorios rápidos

### Consecuencias para inteligibilidad:
- Dificultad en ambientes ruidosos (efecto "cocktail party" exacerbado)
- Consonantes (especialmente fricativas: /s/, /f/, /th/) más afectadas que vocales
- Necesidad de "amplificar lo que falta, no lo que sobra"

---

## JUSTIFICACIÓN POR BLOQUE

### [1] INPUT_SAFETY
**¿Por qué es crítico en audífonos?**
- **Protección del usuario:** Un NaN/Inf que llegue al DAC puede causar ruido de máxima amplitud → riesgo de daño auditivo o molestia extrema
- **Estabilidad clínica:** Audífonos se usan 12-16 horas/día. Cero tolerancia a fallos intermitentes.
- **Diagnóstico:** Contadores de eventos anormales permiten detectar problemas en hardware (ADC ruidoso, micrófono defectuoso)

**Alternativas descartadas:**
- Confiar en hardware "siempre perfecto" → irreal en dispositivos portátiles
- Excepciones/crashes → inaceptable en dispositivo médico

---

### [2] PRE_GAIN & AGC_FRONTEND
**¿Cómo ayuda a inteligibilidad?**
1. **Normalización de nivel de entrada:**
   - Micrófonos pueden tener sensibilidades diferentes
   - Fuentes (habla, TV, ruido ambiente) tienen niveles muy variables
   - Objetivo: llevar señal a rango óptimo para procesamiento posterior

2. **AGC lento (Automatic Gain Control):**
   - Adapta ganancia a cambios de ambiente (conversación → calle → sala silenciosa)
   - Tiempo de adaptación lento (100-500 ms) evita respuesta a palabras individuales
   - Mantiene señal en rango cómodo para compresores posteriores

**Parámetros típicos:**
- `pregain_db = 0 a +12 dB` (según audiometría del usuario)
- `agc_threshold = -30 dBFS`
- `agc_time_constant = 200 ms`

**¿Qué NO hace?**
- NO es un compresor rápido (eso va en bloque [4])
- NO adapta por frecuencia (eso requiere multibanda, extensión futura)

---

### [3] EQUALIZATION_STAGE
**¿Cómo ayuda a inteligibilidad?**

#### High-Pass Filter (80-120 Hz)
**Objetivo:** Eliminar ruido subsónico y DC offset
- Reduce enmascaramiento de frecuencias medias por ruido de baja frecuencia (viento, tráfico, rumble)
- Libera headroom dinámico
- Evita sobrecarga del compresor por componentes de baja frecuencia irrelevantes

**Diseño típico:**
- Butterworth de 2º orden (Q = 0.707)
- fc = 100 Hz @ 16 kHz → Fc/Fs = 0.00625 (lejos de Nyquist, estable)

#### Shelving/Peaking en zona habla (2-4 kHz)
**Objetivo:** Realzar banda crítica de consonantes
- Frecuencias 2-4 kHz concentran información de consonantes fricativas y oclusivas
- Pérdida auditiva típica muestra mayor afectación en altas frecuencias
- Shelving suave (+3 a +8 dB) mejora SNR percibido de habla

**Diseño típico:**
- High-shelf 2º orden con knee en 2.5 kHz
- Ganancia ajustable según audiograma

**¿Por qué IIR biquads y no FIR?**
- Biquads: 2-4 samples latencia, ~10 ops cada uno
- FIR equivalente: 50-100 taps → 50-100 samples latencia, 50-100 mults
- En audífonos, latencia < 10 ms es crítica para evitar eco percibido entre sonido directo (conducción ósea) y procesado

**¿Qué NO hace este bloque?**
- NO compensa individualmente todas las frecuencias del audiograma → eso requiere multibanda (extensión futura)
- NO hace reducción de ruido espectral → podría agregarse como extensión

---

### [4] DYNAMIC_RANGE_COMPRESSOR (WDRC)
**¿Cómo ayuda a inteligibilidad?**

**WDRC = Wide Dynamic Range Compression**
- Es el corazón del procesamiento en audífonos
- Objetivo: mapear el rango dinámico del mundo (90-100 dB) al rango dinámico residual del usuario (30-40 dB)

**Principios:**
1. **Sonidos débiles:** Amplificar significativamente (gain alto)
2. **Sonidos medios:** Amplificar moderadamente (gain medio)
3. **Sonidos fuertes:** Amplificar poco o nada (gain bajo/unitario)

**Parámetros específicos para habla:**
- **Threshold:** -30 a -20 dBFS (donde comienza compresión)
- **Ratio:** 2:1 a 3:1 (compresión moderada, evita distorsión excesiva)
- **Attack:** 5-10 ms (suficientemente rápido para transitorios, no tanto para distorsionar)
- **Release:** 50-150 ms (recuperación suave, evita "pumping")
- **Knee:** Suave (transición gradual, más natural)

**Ventajas para inteligibilidad:**
- Eleva consonantes débiles al umbral de audibilidad
- Controla picos de vocales (evitan enmascarar consonantes siguientes)
- Reduce fatiga auditiva (usuario no necesita "esforzarse" en ambientes variables)

**Comparación con Limiters:**
- Limiters (ratio ∞:1): solo protección de picos
- WDRC: modula ganancia continuamente según nivel
- Un audífono necesita AMBOS (WDRC para inteligibilidad + Limiter para seguridad)

**¿Por qué detector de envolvente y no nivel instantáneo?**
- Nivel instantáneo → ganancia cambia muestra a muestra → distorsión de modulación
- Envolvente suavizada (τ ~ 5-10 ms) → sigue contorno general de sonido, preserva estructura fina

**¿Qué NO hace?**
- NO es multibanda → aplica misma compresión a todas frecuencias (extensión futura: WDRC multibanda con 2-4 bandas)
- NO adapta automáticamente ratio/threshold según audiograma → requiere fitting profesional

---

### [5] SOFT_LIMITER
**¿Cómo ayuda a confort/seguridad?**

**Objetivo primario:** Protección contra sobrecarga
- Usuario con hipoacusia + reclutamiento puede tener UCL (Uncomfortable Loudness Level) en ~85-95 dB SPL (vs 120 dB en normoyente)
- Picos súbitos (puerta cerrándose, llaves cayendo, dishes chocando) pueden ser dolorosos
- Limiter actúa como "airbag acústico"

**Diseño específico:**
- **Threshold:** -3 dBFS (equivale a ~90-95 dB SPL con calibración típica)
- **Attack:** Instantáneo (0-1 sample) → captura picos transitorios
- **Release:** 50-100 ms → recuperación suave, evita "pumping" audible
- **Knee:** Suave (tanh o polynomial) → transición menos audible que hard-clipping

**Diferencias con WDRC:**
| Aspecto | WDRC [4] | Limiter [5] |
|---------|----------|-------------|
| Threshold | -30 dBFS | -3 dBFS |
| Ratio | 2:1 a 4:1 | ∞:1 (limiting) |
| Attack | 5-10 ms | 0 samples |
| Release | 50-150 ms | 50-100 ms |
| Objetivo | Inteligibilidad | Protección |
| Activación | Continua | Solo picos |

**¿Por qué knee suave?**
- Hard-clipping (y = clamp(x, -1, +1)) genera armónicos no presentes en señal original
- Soft-knee (tanh, sigmoid, polynomial) → distorsión armónica reducida
- En audífonos, cualquier distorsión añadida empeora inteligibilidad

---

### [6] OUTPUT_CONDITIONING
**¿Cómo ayuda?**

1. **Post-gain ajustable:**
   - Permite compensación final según volumen preferido del usuario
   - Útil para ajuste "on-the-fly" sin re-fitting completo
   - Rango típico: -6 a +3 dB

2. **Hard-clip final:**
   - Última línea de defensa (si todos los bloques anteriores fallan)
   - Garantiza que NUNCA se envía señal > ±1.0 al DAC
   - Debería activarse raramente si pipeline está bien calibrado

3. **Dither (opcional):**
   - Si salida es int16, agregar ruido triangular (~-96 dBFS)
   - Rompe correlación de errores de cuantización
   - Mejora percepción en señales muy débiles

**¿Por qué no omitir este bloque?**
- Paranoia justificada: es un dispositivo médico
- Capa extra de seguridad con coste mínimo (~3 ops)

---

## ELEMENTOS NO CUBIERTOS (y por qué)

### 1. Reducción de Ruido (Noise Reduction)
**¿Por qué no está en v1.0?**
- Requiere estimación espectral (FFT o banco de filtros)
- Agrega latencia (ventana + overlap)
- Riesgo de artefactos ("musical noise", "garbling" de habla)
- Extensión futura prioritaria, pero requiere validación cuidadosa

**Posible aproximación futura:**
- Spectral subtraction ligera (1-2 ms latencia) post-EQ
- Wiener filtering adaptativo
- DEBE preservar transiciones rápidas de habla

---

### 2. Beamforming / Directividad
**¿Por qué no está en v1.0?**
- Requiere array de micrófonos (≥2, idealmente 3-4)
- Complejidad de calibración (espaciamiento, matching de fase)
- Procesamiento multi-canal
- Target v1.0 es mono (1 micrófono)

**Valor potencial:** Enorme. Beamforming adaptativo puede mejorar SNR en 5-10 dB en ambientes ruidosos.

**Extensión futura:** Alta prioridad si hardware soporta multi-mic

---

### 3. Cancelación de Feedback (Feedback Cancellation)
**¿Por qué no está en v1.0?**
- Requiere algoritmo adaptativo (LMS, NLMS, APA)
- Estado complejo (filtro FIR adaptativo de 50-100 taps)
- Tuning delicado (balance entre cancelación y estabilidad)

**Riesgo sin feedback cancellation:**
- Limitación de ganancia máxima (~15-25 dB)
- Whistling/pitido si ganancia muy alta o fit pobre

**Mitigación v1.0:**
- Notch filters estáticos en frecuencias problemáticas conocidas (ej. 2 kHz, 4 kHz)
- Coste: 2-3 biquads adicionales (~20 ops)
- Insertable en EQUALIZATION_STAGE

**Extensión futura:** Media prioridad

---

### 4. Compresión Multibanda
**¿Por qué no está en v1.0?**
- Aumenta complejidad significativamente:
  - Crossover filters (2-3 bandas → 4-6 biquads)
  - 2-3 compresores independientes
  - Recombinación con compensación de fase
- Latencia adicional (delays de crossovers)

**Valor potencial:** Permite ajuste fino por frecuencia según audiograma

**Extensión futura:** Alta prioridad (v2.0)

**Diseño sugerido (futuro):**
- 3 bandas: Low (80-1k Hz), Mid (1k-3k Hz), High (3k-8k Hz)
- Linkwirth-Riley crossovers (fase lineal en crossover)
- Ratio/threshold independiente por banda

---

### 5. Personalización por Audiograma
**¿Por qué no está en v1.0?**
- Requiere:
  - Base de datos de audiogramas (umbral por frecuencia)
  - Reglas de fitting (NAL-NL2, DSL v5, etc.)
  - Interfaz de configuración
- Pipeline v1.0 usa configuración "genérica" moderada

**Mitigación v1.0:**
- Parámetros conservadores (ganancia moderada, compresión suave)
- Apto para hipoacusia leve a moderada "promedio"

**Extensión futura:** Esencial para producto clínico real

---

### 6. Adaptación de Entorno
**¿Por qué no está en v1.0?**
- Requiere clasificación de escena acústica:
  - Detectar "habla en silencio" vs "habla en ruido" vs "música" vs "exterior"
  - Machine learning o heurísticas complejas
- Switching de presets según ambiente

**Mitigación v1.0:**
- AGC lento adapta parcialmente a nivel de ambiente
- Usuario puede cambiar presets manualmente

**Extensión futura:** Media-baja prioridad (nice-to-have)

---

## TRADE-OFFS FUNDAMENTALES

### 1. Latencia vs Calidad
**Decisión:** Priorizar latencia (≤5 ms total)
- **Implicación:** Limita uso de FFT, FIR largos, overlap-add
- **Justificación:** Eco audible entre conducción ósea y procesada es inaceptable
- **Coste:** Menor flexibilidad espectral (vs sistemas con 20-50 ms latencia)

---

### 2. Complejidad vs Estabilidad
**Decisión:** Mantener pipeline simple (6 bloques, ~70 ops/sample)
- **Implicación:** No cubrimos todos casos clínicos en v1.0
- **Justificación:** Sistema estable y depurable > sistema complejo con bugs sutiles
- **Coste:** Menor personalización, menor SNR en ruido extremo

---

### 3. Single-band vs Multi-band
**Decisión:** Single-band en v1.0, multi-band en v2.0
- **Implicación:** Ganancia y compresión uniform across frecuencias
- **Justificación:** Reducción drástica de complejidad, latencia, y superficie de bugs
- **Coste:** Subóptimo para pérdidas auditivas con pendientes pronunciadas

---

### 4. Fijo vs Adaptativo
**Decisión:** Parámetros fijos (configurables, pero no adaptativos automáticamente)
- **Implicación:** No hay feedback cancellation adaptativo, no hay noise reduction adaptativa
- **Justificación:** Algoritmos adaptativos son fuente #1 de inestabilidad/artifacts
- **Coste:** Usuario debe ajustar manualmente en ambientes muy cambiantes

---

## MATRIZ DE PRIORIZACIÓN (para extensiones futuras)

| Extensión | Valor Inteligibilidad | Complejidad | Riesgo | Prioridad |
|-----------|----------------------|-------------|--------|-----------|
| Multibanda (2-3 bandas) | ⭐⭐⭐⭐ | Media | Bajo | **ALTA** |
| Noise Reduction (spectral) | ⭐⭐⭐⭐⭐ | Alta | Medio | **ALTA** |
| Feedback Cancellation | ⭐⭐⭐ | Alta | Alto | MEDIA |
| Personalización audiograma | ⭐⭐⭐⭐⭐ | Media | Bajo | **ALTA** |
| Beamforming | ⭐⭐⭐⭐⭐ | Muy Alta | Medio | MEDIA* |
| Adaptación ambiente | ⭐⭐ | Alta | Medio | BAJA |
| Binaural sync (estéreo) | ⭐⭐⭐ | Media | Bajo | MEDIA |

*Condicional a hardware multi-mic

---

## FILOSOFÍA DE DISEÑO RESUMIDA

1. **Primero, no dañar:** Protección auditiva > inteligibilidad > confort
2. **Predecible > Óptimo:** Comportamiento estable supera algoritmo "mágico" con artifacts
3. **Medible > Subjetivo:** Todas las decisiones validables con métricas objetivas
4. **Modular > Monolítico:** Bloques independientes, testables, reemplazables
5. **Latencia es feature crítico:** No negociable para audífonos open-fit

---

**FIN DOCUMENTO 02 - DISEÑO CONCEPTUAL**

Continúa en: `03_ESPECIFICACIÓN_TÉCNICA.md`
