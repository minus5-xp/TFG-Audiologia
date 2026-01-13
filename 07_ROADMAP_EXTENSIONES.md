# Roadmap de Extensiones Futuras - Delfina DSP

**Objetivo:** Priorizar features futuras con criterios claros  
**Horizonte:** v1.5 (3-6 meses), v2.0 (12 meses), v3.0+ (24+ meses)

---

## CRITERIOS DE PRIORIZACIÓN

Cada extensión evaluada en 5 dimensiones (escala 1-5):

1. **Valor para Inteligibilidad (VI):** ¿Cuánto mejora comprensión del habla?
2. **Complejidad Técnica (CT):** ¿Cuán difícil es implementar? (1=fácil, 5=muy difícil)
3. **Riesgo de Artefactos (RA):** ¿Probabilidad de introducir distorsión audible?
4. **Impacto en Latencia (IL):** ¿Cuánta latencia añade?
5. **Dependencia de Hardware (DH):** ¿Requiere hardware especial? (1=no, 5=sí crítico)

**Puntuación Final:**
```
Score = (VI × 2) - CT - RA - (IL × 1.5) - (DH × 0.5)

Rango: -10 (evitar) a +10 (prioritario)
```

---

## VERSIÓN v1.5 (3-6 MESES) - REFINAMIENTO

### Extensión 1.5.1: Compresión Multibanda (2-3 bandas)
**Descripción:**  
Dividir espectro en 2-3 bandas con compresión independiente:
- **Low:** 80-1000 Hz (poco procesamiento, evitar boom)
- **Mid:** 1000-3000 Hz (compresión moderada, núcleo habla)
- **High:** 3000-8000 Hz (compresión agresiva, consonantes)

**Justificación:**  
Pérdidas auditivas típicas no son flat → necesidad de ganancia/compresión diferencial por frecuencia.

**Evaluación:**
- VI: ⭐⭐⭐⭐⭐ (5/5) - Mejora dramática vs single-band
- CT: ⭐⭐⭐ (3/5) - Crossover filters IIR + 3× compresores
- RA: ⭐⭐ (2/5) - Riesgo de artefactos en crossover si mal diseñado
- IL: ⭐⭐ (2/5) - +2-4 samples por crossover (~250 μs)
- DH: ⭐ (1/5) - No requiere hw especial

**Score:** (5×2) - 3 - 2 - (2×1.5) - (1×0.5) = **10 - 3 - 2 - 3 - 0.5 = +1.5**

**Implementación:**
1. Diseñar Linkwirth-Riley crossovers (4º orden, suma plana)
2. Instanciar 3 compresores independientes (reusar bloque [4])
3. Recombinar bandas con compensación de fase
4. Validar: impulse response flat, no ripple en suma

**Estimación:** 3-4 semanas

---

### Extensión 1.5.2: Estéreo Independiente (Binaural Básico)
**Descripción:**  
Duplicar pipeline para canal L y R:
- Procesamiento independiente por oído
- Sin coordinación inter-aural (eso va en v2.0)

**Justificación:**  
~80% de usuarios usan 2 audífonos. Mono es limitación significativa.

**Evaluación:**
- VI: ⭐⭐⭐ (3/5) - Mejora significativa vs mono, pero sin localización
- CT: ⭐ (1/5) - Trivial: duplicar estados
- RA: ⭐ (1/5) - Sin riesgo (procesamiento idéntico)
- IL: ⭐ (0/5) - Cero latencia añadida (paralelo)
- DH: ⭐⭐ (2/5) - Requiere 2 micrófonos (típico)

**Score:** (3×2) - 1 - 1 - 0 - 1 = **+3**

**Implementación:**
1. Estructura `DelfinaPipeline pipeline_left, pipeline_right;`
2. Loop: `out_L = process(in_L); out_R = process(in_R);`
3. Opcional: Link parámetros (mismo preset en ambos)

**Estimación:** 1 semana

---

### Extensión 1.5.3: Presets de Usuario (Mild/Moderate/Severe)
**Descripción:**  
3 configuraciones pre-ajustadas:
- **Mild:** Ganancia +6 dB, compresión suave (2:1)
- **Moderate:** Ganancia +12 dB, compresión media (3:1)
- **Severe:** Ganancia +20 dB, compresión agresiva (4:1) + EQ más pronunciado

**Justificación:**  
Config default no sirve para todos. Presets mejoran usabilidad.

**Evaluación:**
- VI: ⭐⭐⭐ (3/5) - Mejora indirecta (mejor ajuste → mejor uso)
- CT: ⭐ (1/5) - Trivial: guardar 3 sets de parámetros
- RA: ⭐ (1/5) - Sin riesgo si presets validados
- IL: ⭐ (0/5) - Cero impacto
- DH: ⭐ (1/5) - No requiere hw

**Score:** (3×2) - 1 - 1 - 0 - 0.5 = **+3.5**

**Implementación:**
1. Struct `Preset { name, pregain_db, threshold_db, ratio, ... };`
2. Array de presets: `presets[3] = {mild, moderate, severe};`
3. Función `load_preset(pipeline, preset_id);`

**Estimación:** 3 días

---

### Extensión 1.5.4: Feedback Cancellation Estática (Notch Filters)
**Descripción:**  
Agregar 2-3 notch filters IIR en frecuencias problemáticas típicas:
- 2 kHz, 4 kHz, 6 kHz (ajustables)
- Q alto (~10-20) para notch estrecho
- Atenúa feedback sin remover mucho contenido útil

**Justificación:**  
Permite aumentar ganancia sin whistling. Esencial para pérdidas moderadas.

**Evaluación:**
- VI: ⭐⭐⭐⭐ (4/5) - Permite +5-10 dB ganancia adicional
- CT: ⭐⭐ (2/5) - 3 biquads más (diseño cuidadoso de Q)
- RA: ⭐⭐⭐ (3/5) - Notch muy estrecho puede causar ringing
- IL: ⭐ (1/5) - +3 samples (~200 μs)
- DH: ⭐ (1/5) - No requiere hw

**Score:** (4×2) - 2 - 3 - 1.5 - 0.5 = **+1**

**Implementación:**
1. Diseñar notch biquads (fc, Q, gain=-30 dB)
2. Insertar post-EQ, pre-compressor
3. Validar: impulse response, no ringing excesivo

**Estimación:** 1-2 semanas

---

## VERSIÓN v2.0 (12 MESES) - FEATURE COMPLETO

### Extensión 2.0.1: Reducción de Ruido Espectral (Spectral Subtraction)
**Descripción:**  
Estimar y sustraer ruido estacionario:
- FFT de 256-512 samples (overlap 50%)
- Estimación de espectro de ruido en pausas
- Ganancia espectral por bin: `G[k] = max(0, 1 - α·N[k]/X[k])`
- IFFT + overlap-add

**Justificación:**  
En ambientes ruidosos (restaurante, calle), SNR mejora en 5-10 dB es crítico.

**Evaluación:**
- VI: ⭐⭐⭐⭐⭐ (5/5) - Mejora dramática en ruido
- CT: ⭐⭐⭐⭐ (4/5) - FFT, gestión buffer, tracking ruido
- RA: ⭐⭐⭐⭐ (4/5) - "Musical noise", garbling si agresivo
- IL: ⭐⭐⭐⭐ (4/5) - +8-16 ms (FFT window)
- DH: ⭐ (1/5) - No requiere hw especial

**Score:** (5×2) - 4 - 4 - 6 - 0.5 = **-4.5** ← Negativo por latencia/artefactos

**Pero CRÍTICO para uso real** → Implementar con cuidado extremo.

**Implementación:**
1. Buffer circular para overlap-add
2. VAD (Voice Activity Detection) para estimar ruido en pausas
3. Over-subtraction factor α conservador (0.5-1.0)
4. Post-processing: spectral flooring, smoothing temporal

**Estimación:** 6-8 semanas

**Alternativa:** Wiener filtering (menos musical noise, similar complejidad)

---

### Extensión 2.0.2: Personalización por Audiograma (NAL-NL2 Fitting)
**Descripción:**  
Input: Audiograma del usuario (umbral por frecuencia)  
Output: Ganancia/compresión por banda ajustada según NAL-NL2 prescription

**Justificación:**  
**ESENCIAL** para producto clínico. Config genérica es insuficiente.

**Evaluación:**
- VI: ⭐⭐⭐⭐⭐ (5/5) - Transformador para adopción clínica
- CT: ⭐⭐⭐ (3/5) - Implementar NAL-NL2 (fórmulas complejas)
- RA: ⭐⭐ (2/5) - Bajo si NAL-NL2 seguido correctamente
- IL: ⭐ (0/5) - Cero (solo cambio de parámetros)
- DH: ⭐ (1/5) - Requiere input audiograma (UI/database)

**Score:** (5×2) - 3 - 2 - 0 - 0.5 = **+4.5** ← Alta prioridad

**Implementación:**
1. Parsear audiograma (frecuencias: 250, 500, 1k, 2k, 4k, 8k Hz)
2. Aplicar fórmula NAL-NL2:
   - Ganancia insertion por frecuencia
   - Compresión ratio basada en REAR (Real-Ear Aided Response)
3. Mapear a parámetros multibanda (v1.5.1 prerequisito)
4. Validar con audiogramas típicos (flat, sloping, notch)

**Estimación:** 4-6 semanas

**Referencias:**
- NAL-NL2: Keidser et al. (2011) "The NAL-NL2 prescription procedure"
- Alternativa: DSL v5 (más usado en pediátrico)

---

### Extensión 2.0.3: Beamforming Adaptativo (2-3 micrófonos)
**Descripción:**  
Array de micrófonos para direccionalidad:
- Algoritmo: MVDR (Minimum Variance Distortionless Response) o simple delay-and-sum
- Objetivo: Atenuar ruido lateral/posterior, preservar frontal
- Adaptativo: Steering nulls hacia fuentes ruidosas

**Justificación:**  
Mejora SNR en 6-12 dB en ambientes multi-source. Complementa noise reduction.

**Evaluación:**
- VI: ⭐⭐⭐⭐⭐ (5/5) - Mejora enorme en cocktail party
- CT: ⭐⭐⭐⭐⭐ (5/5) - Multi-canal, matrices, adaptación
- RA: ⭐⭐⭐ (3/5) - Puede distorsionar si mal calibrado
- IL: ⭐⭐ (2/5) - +1-2 ms (procesamiento multi-canal)
- DH: ⭐⭐⭐⭐⭐ (5/5) - REQUIERE array de micrófonos (2+ mics)

**Score:** (5×2) - 5 - 3 - 3 - 2.5 = **-3.5** ← Negativo por complejidad/hw

**Pero ALTO VALOR si hardware disponible.**

**Implementación:**
1. Delay-and-sum simple (v2.0 early):
   - Alinear señales por delay inter-mic
   - Sumar ponderado
2. MVDR adaptativo (v2.5):
   - Estimar matriz covarianza de ruido
   - Computar pesos óptimos
   - Actualizar adaptativamente

**Estimación:** 8-12 semanas (v2.0), 16+ semanas (v2.5)

**Prerequisito:** Hardware con 2+ mics espaciados ~1-2 cm

---

### Extensión 2.0.4: Feedback Cancellation Adaptativa
**Descripción:**  
Filtro FIR adaptativo (LMS/NLMS) que modela feedback path:
- 50-100 taps FIR
- Adapta coeficientes para cancelar feedback antes de que oscile

**Justificación:**  
Permite ganancia máxima +10-15 dB sin whistling. Crítico para fit cerrado.

**Evaluación:**
- VI: ⭐⭐⭐⭐ (4/5) - Permite más ganancia → mejor audibilidad
- CT: ⭐⭐⭐⭐ (4/5) - Algoritmo adaptativo, convergencia delicada
- RA: ⭐⭐⭐ (3/5) - Puede causar artifacts si diverge
- IL: ⭐⭐ (2/5) - +50-100 samples (~3-6 ms)
- DH: ⭐ (1/5) - No requiere hw especial

**Score:** (4×2) - 4 - 3 - 3 - 0.5 = **-2.5** ← Negativo por complejidad

**Implementación:**
1. FIR de 50-100 taps
2. Algoritmo NLMS (Normalized LMS):
   ```
   error = output - FIR(input)
   coeffs_new = coeffs + μ · error · input / ||input||^2
   ```
3. Step size μ conservador (0.001-0.01)
4. Validar convergencia sin divergencia

**Estimación:** 6-8 semanas

---

### Extensión 2.0.5: Logging y Telemetría
**Descripción:**  
Registrar métricas en uso real:
- Tiempo de uso (horas/día)
- Ambientes detectados (silence, speech, noise, music)
- Clipping events
- Ajustes de usuario (cambios de volumen, presets)

**Justificación:**  
Data para optimizar algoritmos y detectar problemas en field.

**Evaluación:**
- VI: ⭐ (1/5) - No mejora directamente inteligibilidad
- CT: ⭐⭐ (2/5) - Storage, timestamp, privacy considerations
- RA: ⭐ (1/5) - Sin riesgo
- IL: ⭐ (0/5) - Cero (logging asíncrono)
- DH: ⭐ (1/5) - Requiere storage (flash, SD card)

**Score:** (1×2) - 2 - 1 - 0 - 0.5 = **-1.5**

**Pero VALIOSO para desarrollo** → Implementar en fase piloto.

**Implementación:**
1. Circular buffer de eventos
2. Flush periódico a storage (cada 5 min)
3. Format: JSON o binary compacto
4. Privacy: anonimizar, opt-in del usuario

**Estimación:** 2-3 semanas

---

## VERSIÓN v3.0+ (24+ MESES) - AVANZADO

### Extensión 3.0.1: Machine Learning para Clasificación de Escena
**Descripción:**  
CNN/RNN para detectar:
- Speech vs Music vs Noise vs Silence
- Indoor vs Outdoor
- Ajustar preset automáticamente

**Evaluación:**
- VI: ⭐⭐⭐ (3/5) - Mejora indirecta (mejor preset selection)
- CT: ⭐⭐⭐⭐⭐ (5/5) - ML model, inference, training
- RA: ⭐⭐ (2/5) - Bajo si bien entrenado
- IL: ⭐⭐⭐ (3/5) - +10-50 ms (inference)
- DH: ⭐⭐⭐ (3/5) - Requiere NPU o GPU (o CPU potente)

**Score:** (3×2) - 5 - 2 - 4.5 - 1.5 = **-7** ← Muy bajo por complejidad

**Postponer hasta hardware adecuado.**

---

### Extensión 3.0.2: Adaptación en Tiempo Real por EEG/Pupilometry
**Descripción:**  
Medir esfuerzo cognitivo auditivo:
- Sensors: EEG (alfa/beta power), pupilometría
- Ajustar compresión/NR dinámicamente para minimizar esfuerzo

**Evaluación:**
- VI: ⭐⭐⭐⭐ (4/5) - Potencial alto (research frontier)
- CT: ⭐⭐⭐⭐⭐ (5/5) - Biosensors, ML, hardware custom
- RA: ⭐⭐⭐ (3/5) - Desconocido (experimental)
- IL: ⭐⭐⭐⭐ (4/5) - Procesamiento biosignal pesado
- DH: ⭐⭐⭐⭐⭐ (5/5) - REQUIERE EEG/pupilometer integrado

**Score:** (4×2) - 5 - 3 - 6 - 2.5 = **-8.5** ← Muy bajo, research project

**Área de investigación, no producto v3.0.**

---

## MATRIZ DE PRIORIZACIÓN RESUMIDA

| Extensión | Versión | VI | CT | RA | IL | DH | **Score** | Prioridad |
|-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------||-----------|---------|----|----|----|----|----|-----------|-----------|
| **v1.5.1 Multibanda** | v1.5 | 5 | 3 | 2 | 2 | 1 | **+1.5** | 🟢 ALTA |
| **v1.5.2 Estéreo** | v1.5 | 3 | 1 | 1 | 0 | 2 | **+3.0** | 🟢 ALTA |
| **v1.5.3 Presets** | v1.5 | 3 | 1 | 1 | 0 | 1 | **+3.5** | 🟢 ALTA |
| **v1.5.4 Feedback estático** | v1.5 | 4 | 2 | 3 | 1 | 1 | **+1.0** | 🟡 MEDIA |
| **v2.0.1 Noise Reduction** | v2.0 | 5 | 4 | 4 | 4 | 1 | **-4.5** | 🔴 BAJA* |
| **v2.0.2 Audiograma (NAL)** | v2.0 | 5 | 3 | 2 | 0 | 1 | **+4.5** | 🟢 CRÍTICA |
| **v2.0.3 Beamforming** | v2.0 | 5 | 5 | 3 | 2 | 5 | **-3.5** | 🔴 BAJA* |
| **v2.0.4 Feedback adaptativo** | v2.0 | 4 | 4 | 3 | 2 | 1 | **-2.5** | 🟡 MEDIA |
| **v2.0.5 Logging** | v2.0 | 1 | 2 | 1 | 0 | 1 | **-1.5** | 🟡 MEDIA |
| **v3.0.1 ML Escena** | v3.0+ | 3 | 5 | 2 | 3 | 3 | **-7.0** | 🔴 BAJA |
| **v3.0.2 EEG Adaptativo** | v3.0+ | 4 | 5 | 3 | 4 | 5 | **-8.5** | ⚫ MUY BAJA |

\* Score negativo pero **crítico para producto real** (tradeoff necesario)

---

## ROADMAP VISUAL

```
┌────────────────────────────────────────────────────────────────┐
│  v1.0 BASELINE (HOY)                                          │
│  - Single-band WDRC                                           │
│  - IIR EQ (HPF + Shelving)                                    │
│  - Soft limiter                                               │
│  - Mono, sample-by-sample                                     │
│  - Latencia: ~250 μs                                          │
└────────────────────────────────────────────────────────────────┘
                        ↓  (3-6 meses)
┌────────────────────────────────────────────────────────────────┐
│  v1.5 REFINAMIENTO                                            │
│  ✅ Multibanda (2-3 bandas)                                    │
│  ✅ Estéreo independiente                                      │
│  ✅ Presets (mild/moderate/severe)                            │
│  🟡 Feedback cancellation estática                            │
│  - Latencia: ~500 μs                                          │
└────────────────────────────────────────────────────────────────┘
                        ↓  (12 meses)
┌────────────────────────────────────────────────────────────────┐
│  v2.0 FEATURE-COMPLETE (PRODUCTO CLÍNICO)                     │
│  ✅ Personalización audiograma (NAL-NL2) ← CRÍTICO            │
│  🔴 Noise reduction (spectral, <10ms latencia) ← CRÍTICO      │
│  🟡 Feedback adaptativo (NLMS)                                │
│  🟡 Logging & telemetría                                      │
│  🔴 Beamforming (si hw multi-mic)                             │
│  - Latencia: 5-10 ms                                          │
└────────────────────────────────────────────────────────────────┘
                        ↓  (24+ meses)
┌────────────────────────────────────────────────────────────────┐
│  v3.0+ AVANZADO (RESEARCH)                                    │
│  - ML scene classification                                    │
│  - Binaural coordination avanzada                             │
│  - Biosensor integration (EEG, etc.)                          │
│  - Custom ASICs para ultra-low power                          │
└────────────────────────────────────────────────────────────────┘
```

---

## DEPENDENCIAS ENTRE EXTENSIONES

```
Prerequisitos:
  v1.5.1 Multibanda → REQUERIDO para v2.0.2 Audiograma
  v1.5.2 Estéreo → REQUERIDO para v2.0.3 Beamforming

Complementarios (sinérgicos):
  v2.0.1 Noise Reduction + v2.0.3 Beamforming → SNR gain 15-20 dB
  v2.0.2 Audiograma + v1.5.3 Presets → UX mejorada

Conflictos (requieren integración cuidadosa):
  v2.0.1 Noise Reduction + v2.0.4 Feedback → Ambos modifican espectro
  v1.5.1 Multibanda + v2.0.3 Beamforming → Orden de procesamiento crítico
```

---

## RECOMENDACIONES FINALES

### Path Crítico para Producto Clínico Mínimo Viable:
1. **v1.5.1 Multibanda** (MUST-HAVE)
2. **v1.5.3 Presets** (MUST-HAVE para UX)
3. **v2.0.2 Audiograma NAL-NL2** (CRÍTICO, blocker para certificación)
4. **v2.0.1 Noise Reduction** (CRÍTICO para uso real, a pesar de score negativo)

### Path Alternativo (si hardware multi-mic disponible):
1-3. (Mismo que arriba)
4. **v2.0.3 Beamforming** antes de Noise Reduction (mayor impacto si hw permite)

### No prioritarios (postponer > 18 meses):
- ML scene classification
- Biosensor integration
- Features "research" vs "product"

---

## CRITERIOS DE "DONE" POR EXTENSIÓN

Para considerar una extensión completa:
1. ✅ **Implementación funcional** (código producción)
2. ✅ **Tests unitarios** (cobertura > 80%)
3. ✅ **Validación offline** (visualize.py con suite completa)
4. ✅ **Documentación actualizada** (este set de docs)
5. ✅ **Field testing** (N ≥ 5 usuarios piloto, feedback positivo)
6. ✅ **Performance validated** (latencia, CPU dentro de targets)
7. ✅ **Regresión check** (features v1.0 siguen funcionando)

---

**FIN DOCUMENTO 07 - ROADMAP EXTENSIONES**

---

## ÍNDICE COMPLETO DE DOCUMENTACIÓN DELFINA DSP

1. **01_ARQUITECTURA_DSP.md** - Pipeline, diagrama de bloques, coste computacional
2. **02_DISEÑO_CONCEPTUAL.md** - Justificación audiológica, tradeoffs, filosofía
3. **03_ESPECIFICACIÓN_TÉCNICA.md** - Parámetros, rangos, fórmulas, estabilidad
4. **04_PSEUDOCÓDIGO.md** - Estructuras, funciones, ejemplo de uso
5. **05_VALIDACIÓN_OFFLINE.md** - visualize.py, métricas, test signals, criterios
6. **06_RIESGOS_Y_LÍMITES.md** - Riesgos técnicos, mitigaciones, disclaimer
7. **07_ROADMAP_EXTENSIONES.md** - Features futuras, priorización, path crítico

**TOTAL:** ~30,000 palabras de documentación técnica exhaustiva.

---

**ESTADO:** ✅ Documentación completa para implementación clean-room de Delfina DSP v1.0

**PRÓXIMOS PASOS:**
1. Implementar código DSP en C/C++ siguiendo pseudocódigo (04)
2. Implementar visualize.py siguiendo especificación (05)
3. Validar con 8+ señales test
4. Iterar basándose en métricas objetivas
5. Field testing con usuarios piloto (N=5-10)
6. Roadmap hacia v1.5/v2.0 según prioridades (07)

---

✨ **Arquitectura lista para implementación** ✨
