# Análisis de Riesgos y Límites - Delfina DSP

**Objetivo:** Identificar y documentar riesgos técnicos, limitaciones, y mitigaciones

---

## CATEGORÍAS DE RIESGO

1. **Estabilidad Numérica** (Alto impacto, probabilidad media)
2. **Artefactos Audibles** (Alto impacto, probabilidad media-alta)
3. **Latencia vs Calidad** (Impacto medio, probabilidad baja)
4. **Mantenimiento y Evolución** (Impacto medio, probabilidad alta)
5. **Ajuste Clínico** (Alto impacto, probabilidad alta)
6. **Riesgos Específicos "Toy DSP"** (Impacto variable)

---

## 1. ESTABILIDAD NUMÉRICA

### Riesgo 1.1: Inestabilidad de Filtros IIR
**Descripción:**  
Biquads pueden volverse inestables si:
- Coeficientes calculados incorrectamente (error de diseño)
- Polos cerca o fuera del círculo unitario
- Errores de cuantización en fixed-point
- Denormals no gestionados

**Impacto:** **CRÍTICO**  
- Explosión de señal (salida → ±Inf)
- Daño auditivo potencial si llega al DAC
- Crash del sistema en casos extremos

**Probabilidad:** Media (15-30%)  
- Mayor en transición a fixed-point
- Mayor si parámetros se cambian dinámicamente

**Mitigaciones:**
1. ✅ **Verificación algebraica de estabilidad:** Implementar `verify_biquad_stability()` (ver pseudocódigo)
2. ✅ **Test con frecuencias extremas:** Validar fc cerca de Nyquist, Q altos
3. ✅ **Flush denormals periódico:** Cada 1000 samples, forzar estados pequeños a cero
4. ✅ **Saturación en fixed-point:** Todos los productos saturan antes de overflow
5. ✅ **Monitoring en tiempo real:** Contadores de NaN/Inf, triggers de emergencia

**Detección:**
- Unittest: Aplicar impulso, verificar |output| < threshold después de settling
- Runtime: Detectores de NaN/Inf en INPUT_SAFETY (ya implementado)

---

### Riesgo 1.2: División por Cero en Compresores
**Descripción:**  
En detector de envolvente y cálculos de ganancia:
- `gain = threshold / level` si `level = 0` → Inf
- `log10(envelope)` si `envelope = 0` → -Inf

**Impacto:** Alto (crash o distorsión extrema)

**Probabilidad:** Baja (5-10%) en señales normales, Alta (>50%) en silencio

**Mitigaciones:**
1. ✅ **Epsilon protection:** `level + EPSILON` antes de división/log (ya en pseudocódigo)
2. ✅ **Clamp nivel mínimo:** `level = max(level, 1e-8)`
3. ✅ **Test con silence:** Validar comportamiento con input = 0.0

---

### Riesgo 1.3: Overflow en Fixed-Point
**Descripción:**  
Al convertir a Q15/Q31:
- Multiplicaciones intermedias pueden superar rango
- Acumulación de errores de redondeo
- Falta de headroom en etapas internas

**Impacto:** Alto (distorsión severa, clipping inesperado)

**Probabilidad:** Alta (>60%) en primera implementación fixed-point

**Mitigaciones:**
1. ⚠️ **Headroom explícito por etapa:** Mantener señales en [-0.5, +0.5] internamente
2. ⚠️ **Saturación aritmética:** Usar instrucciones SSAT (ARM) o emular
3. ⚠️ **Validación cruzada:** Comparar fixed vs float con mismas señales test
4. ⚠️ **Profiling de rangos:** Medir max/min por etapa en float, dimensionar accordingly

**Nota:** ⚠️ = No implementado en v1.0 (float), crítico para v2.0 (fixed-point)

---

## 2. ARTEFACTOS AUDIBLES

### Riesgo 2.1: "Pumping" del Compresor
**Descripción:**  
Ganancia del compresor modula audiblemente la señal:
- Attack/release muy rápidos → modulación percibida como "breathing"
- Threshold muy bajo → compresión excesiva, pumping continuo
- Ratio muy alto → cambios bruscos de ganancia

**Impacto:** Alto (molestia, inteligibilidad reducida)

**Probabilidad:** Media-Alta (30-50%) si parámetros no tuneados

**Mitigaciones:**
1. ✅ **Smoothing de ganancia:** α ~ 5 ms para suavizar transiciones (implementado)
2. 🔧 **Parámetros conservadores default:** Attack 10 ms, Release 100 ms, Ratio 3:1
3. 🔧 **Zona muerta (dead zone):** No comprimir cerca de threshold (soft-knee ayuda)
4. ✅ **Test con habla modulada:** Validar que pumping no sea audible

**Detección:**
- Subjetiva: Escucha crítica por usuarios entrenados
- Objetiva: Analizar envelope de ganancia (variaciones > X dB/s)

---

### Riesgo 2.2: Zipper Noise
**Descripción:**  
Cambios abruptos de parámetros causan clicks/pops:
- Usuario cambia volumen → salto instantáneo de ganancia
- Preset switching → cambio brusco de coeficientes
- Sin smoothing → discontinuidades en señal

**Impacto:** Medio-Alto (molestia audible, pero no daño)

**Probabilidad:** Alta (>70%) sin smoothing

**Mitigaciones:**
1. ✅ **Smoothing exponencial obligatorio:** Todas las ganancias usan α-smoothing (implementado)
2. 🔧 **Crossfade para filtros:** Cambiar coeficientes con fade-in/fade-out 20-50 ms
3. ✅ **Tiempo de smoothing calibrado:** 20-50 ms típico (imperceptible)

🔧 = Diseñado pero no implementado en pseudocódigo v1.0

---

### Riesgo 2.3: Distorsión Armónica Excesiva
**Descripción:**  
Pipeline introduce armónicos no presentes en señal original:
- Hard-clipping → armónicos impares
- Limiters con knee muy brusco
- Compresión excesiva (ratio > 6:1)

**Impacto:** Medio (calidad reducida, fatiga auditiva)

**Probabilidad:** Baja-Media (15-30%) con parámetros default

**Mitigaciones:**
1. ✅ **Soft-clipping en limiter:** Polynomial/tanh vs hard-clip (implementado)
2. ✅ **Ratio moderado en WDRC:** 2:1 a 4:1 típico, no más de 6:1
3. ✅ **Validación THD:** Métrica en visualize.py, threshold < 3%

---

### Riesgo 2.4: Ringing de Filtros
**Descripción:**  
Biquads con Q alto producen ring-down audible:
- Impulse response oscila durante 50-200 ms
- Percibido como "metallic" o "resonant"
- Especialmente problemático en HPF si Q > 1.0

**Impacto:** Medio (coloración tímbrica)

**Probabilidad:** Baja (10-20%) con Q = 0.707 (Butterworth)

**Mitigaciones:**
1. ✅ **Q conservador:** Q = 0.5-0.707 default (implementado)
2. 🔧 **Limitar Q ajustable:** No permitir Q > 2.0 en interfaz
3. ✅ **Test con impulso:** Medir settling time < 50 ms

---

## 3. LATENCIA VS CALIDAD

### Riesgo 3.1: Latencia Acumulada Supera Umbral Percibido
**Descripción:**  
Pipeline actual: ~2-4 samples (125-250 μs @ 16 kHz)  
Si agregamos:
- Noise reduction (FFT): +512 samples (32 ms)
- Beamforming: +10-20 samples (0.6-1.25 ms)
- Multibanda (crossovers): +4-8 samples (250-500 μs)

**Latencia total potencial: ~35-40 ms**

**Impacto:** Alto si > 10 ms (eco percibido entre conducción ósea y procesada)

**Probabilidad:** Alta (>80%) si agregamos noise reduction naive

**Mitigaciones:**
1. 🔧 **Noise reduction con ventanas cortas:** 128-256 samples (8-16 ms) en lugar de 512+
2. 🔧 **Overlap-add optimizado:** Minimizar latencia algorítmica
3. ✅ **Monitoreo de latencia:** Medir end-to-end en validación
4. 🔧 **Tradeoff documentado:** Usuarios eligen latencia vs noise reduction

**Límite aceptable:** < 10 ms total (recomendación audífonos open-fit)

---

### Riesgo 3.2: Buffer Size vs Latencia
**Descripción:**  
Procesamiento por bloques (ej. 128 samples) añade latencia de buffering:
- Buffer de entrada: 128 samples = 8 ms @ 16 kHz
- Buffer de salida: 128 samples = 8 ms
- **Total: 16 ms solo de buffering**

**Impacto:** Medio-Alto (puede superar umbral perceptible)

**Probabilidad:** Alta si buffer > 256 samples

**Mitigaciones:**
1. ✅ **Sample-by-sample processing:** Pipeline diseñado para procesar 1 sample (0 latencia algorítmica)
2. 🔧 **Buffer size mínimo:** 16-64 samples típico en hardware real
3. 🔧 **Double buffering optimizado:** Ping-pong para minimizar espera

---

## 4. MANTENIMIENTO Y EVOLUCIÓN

### Riesgo 4.1: Complejidad Inmanejable con Extensiones
**Descripción:**  
Cada nueva feature añade:
- Estados internos (memoria)
- Interacciones con otros bloques
- Superficie de bugs potenciales

**Ejemplo:** Agregar feedback cancellation adaptativo puede interactuar mal con WDRC

**Impacto:** Medio (debugging difícil, regressions)

**Probabilidad:** Alta (>90%) a medida que sistema crece

**Mitigaciones:**
1. ✅ **Diseño modular:** Bloques independientes con interfaces claras (implementado)
2. 🔧 **Feature flags:** Activar/desactivar bloques en runtime
3. 🔧 **Regression testing automático:** Suite de tests ejecutada en cada commit
4. 🔧 **Documentación exhaustiva:** Cada bloque documentado como aquí

---

### Riesgo 4.2: Dependencia de Conocimiento Tácito
**Descripción:**  
Decisiones de diseño no documentadas → conocimiento solo en cabeza del desarrollador:
- "¿Por qué Q = 0.707?" → No obvio sin contexto
- "¿Por qué attack = 10 ms?" → Podría parecer arbitrario

**Impacto:** Medio (onboarding lento, decisiones incorrectas al modificar)

**Probabilidad:** Alta (>80%) en proyectos sin documentación

**Mitigaciones:**
1. ✅ **Documentación exhaustiva:** Este conjunto de documentos (Delfina/)
2. 🔧 **Comentarios inline en código:** Cada parámetro justificado
3. 🔧 **Wiki técnico:** Rationale de decisiones, evolución histórica

---

### Riesgo 4.3: Bit-Rot y Obsolescencia de Toolchain
**Descripción:**  
Con el tiempo:
- Compiladores cambian (nuevos warnings, optimizaciones diferentes)
- Librerías deprecadas (ej. scipy API cambia)
- Hardware target obsoleto

**Impacto:** Bajo-Medio (re-work necesario cada 3-5 años)

**Probabilidad:** Muy Alta (100% a largo plazo)

**Mitigaciones:**
1. 🔧 **Código portable:** Evitar dependencias de platform-specific extensions
2. 🔧 **CI/CD:** Builds automáticas detectan breakage temprano
3. 🔧 **Versionado de dependencias:** Lock files (requirements.txt, etc.)

---

## 5. AJUSTE CLÍNICO

### Riesgo 5.1: Configuración Genérica Subóptima para Casos Individuales
**Descripción:**  
Pipeline v1.0 usa parámetros "promedio":
- Ganancia fija +6 dB
- Compresión 3:1 @ -30 dBFS
- **NO considera audiograma individual**

**Resultado:** Puede ser:
- Insuficiente para pérdidas severas
- Excesivo para pérdidas leves
- Incorrecto en perfil frecuencial (pérdida solo en altas freq)

**Impacto:** **CRÍTICO** para adopción clínica

**Probabilidad:** Muy Alta (>95%) que config default no sea óptima

**Mitigaciones:**
1. ⚠️ **Fitting protocol:** Definir procedimiento de ajuste por audiólogo (v2.0)
2. ⚠️ **Personalización por banda:** Multibanda con ganancia/compresión independiente (v2.0)
3. 🔧 **Presets:** Mild/Moderate/Severe loss presets
4. ⚠️ **Auto-fitting:** Algoritmo NAL-NL2 o DSL v5 (futuro)

⚠️ = Fuera de scope v1.0, esencial para v2.0

---

### Riesgo 5.2: Falta de Validación Clínica
**Descripción:**  
Sistema diseñado basándose en principios teóricos, NO en:
- Estudios clínicos con usuarios reales
- Mediciones objetivas de inteligibilidad (STI, SRT)
- Feedback subjetivo extensivo

**Impacto:** **CRÍTICO** para dispositivo médico real

**Probabilidad:** Certeza (100%) - es limitación declarada de v1.0

**Mitigaciones:**
1. ⚠️ **Disclaimer claro:** Sistema es prototipo, NO dispositivo médico aprobado
2. ⚠️ **Estudio piloto:** Probar con N=10-20 usuarios antes de producción
3. ⚠️ **Colaboración con audiólogos:** Validar decisiones de diseño

---

### Riesgo 5.3: Inadecuado para Pérdidas Severas a Profundas
**Descripción:**  
Pipeline single-band con compresión 3:1 es insuficiente para:
- Pérdida > 70 dB HL
- Requiere ganancia > 40 dB
- Necesita compresión multibanda agresiva

**Impacto:** Alto (sistema no utilizable para ~15% de población con pérdida)

**Probabilidad:** Certeza para pérdidas severas+

**Mitigaciones:**
1. ⚠️ **Target explícito:** Declarar "para pérdidas leves a moderadas" (done)
2. ⚠️ **Roadmap multibanda:** Extensión v2.0 para pérdidas severas

---

## 6. RIESGOS ESPECÍFICOS "TOY DSP"

### Riesgo 6.1: Inspiración en Sistema No-Clinical
**Descripción:**  
AudioNoise de Linus Torvalds es:
- Proyecto personal, no dispositivo médico
- Prioridades diferentes (experimentación vs robustez)
- No validado clínicamente

**Riesgo de "copiar errores conceptuales":**
- Asunciones no válidas para audífonos
- Optimizaciones que comprometen calidad

**Impacto:** Medio (si copia ciega); Bajo (con análisis crítico)

**Probabilidad:** Baja (10-20%) dado enfoque clean-room

**Mitigaciones:**
1. ✅ **Clean-room approach:** NO copiar código, solo ideas arquitecturales (implementado)
2. ✅ **Justificación independiente:** Cada decisión justificada por audiología (documentos 02)
3. 🔧 **Peer review:** Revisar diseño con expertos en audiología

---

### Riesgo 6.2: Sobre-Simplificación
**Descripción:**  
Inspirarse en sistema "toy" puede llevar a:
- Omitir características críticas (ej. feedback cancellation)
- Subestimar complejidad real de uso clínico
- "Funciona en demo" ≠ "funciona 12 horas/día"

**Impacto:** Alto (producto no usable en práctica)

**Probabilidad:** Media (30-40%)

**Mitigaciones:**
1. ✅ **Roadmap realista:** Identificar gaps vs producto real (documento 07)
2. 🔧 **Field testing:** Probar en condiciones reales (no solo lab)
3. 🔧 **Long-term stress testing:** Runs de 24+ horas

---

## 7. LIMITACIONES DECLARADAS (NO RIESGOS, PERO IMPORTANTE)

### Limitación 7.1: Sin Reducción de Ruido Avanzada
**Impacto:** Alto en ambientes ruidosos (ej. restaurante, calle)  
**Justificación:** Complejidad + latencia  
**Roadmap:** v2.0

### Limitación 7.2: Sin Beamforming
**Impacto:** Alto en ambientes con múltiples fuentes  
**Justificación:** Requiere multi-mic  
**Roadmap:** Condicional a hardware

### Limitación 7.3: Sin Feedback Cancellation Adaptativa
**Impacto:** Medio (limita ganancia máxima)  
**Justificación:** Complejidad adaptativa  
**Roadmap:** v1.5 (notch filters estáticos), v2.0 (adaptativo)

### Limitación 7.4: Sin Personalización Automática por Audiograma
**Impacto:** Crítico para uso clínico  
**Justificación:** Fuera de scope v1.0  
**Roadmap:** v2.0 esencial

### Limitación 7.5: Mono (1 canal)
**Impacto:** Medio (sin localización espacial, procesamiento binaural)  
**Justificación:** Simplificar v1.0  
**Roadmap:** v1.5 (estéreo independiente), v2.0 (binaural coordinado)

---

## MATRIZ DE RIESGOS RESUMIDA

| Riesgo | Impacto | Prob. | Severidad | Mitigado? | Prioridad |
|--------|---------|-------|-----------|-----------|-----------|
| 1.1 Inestabilidad IIR | Crítico | Media | **ALTO** | ✅ Parcial | P0 |
| 1.2 División por cero | Alto | Baja | Medio | ✅ Sí | P1 |
| 1.3 Overflow fixed-point | Alto | Alta | **ALTO** | ⚠️ No (v2.0) | P0* |
| 2.1 Pumping | Alto | Media | Medio-Alto | 🔧 Parcial | P1 |
| 2.2 Zipper noise | Medio | Alta | Medio | ✅ Sí | P1 |
| 2.3 THD excesiva | Medio | Baja | Bajo | ✅ Sí | P2 |
| 2.4 Ringing | Medio | Baja | Bajo | ✅ Sí | P2 |
| 3.1 Latencia acumulada | Alto | Alta | **ALTO** | 🔧 Parcial | P0 |
| 3.2 Buffer latency | Medio | Alta | Medio | 🔧 Parcial | P1 |
| 4.1 Complejidad | Medio | Alta | Medio | 🔧 Parcial | P2 |
| 4.2 Conocimiento tácito | Medio | Alta | Medio | ✅ Sí (docs) | P2 |
| 4.3 Bit-rot | Bajo | Muy Alta | Bajo | 🔧 CI/CD | P3 |
| 5.1 Config genérica | **Crítico** | Muy Alta | **CRÍTICO** | ⚠️ No (v2.0) | P0* |
| 5.2 Sin validación clínica | **Crítico** | Certeza | **CRÍTICO** | ⚠️ Disclaimer | P0* |
| 5.3 Pérdidas severas | Alto | Certeza | Alto | ⚠️ Scope (v2.0) | P1* |
| 6.1 Inspiración toy DSP | Medio | Baja | Bajo | ✅ Clean-room | P2 |
| 6.2 Sobre-simplificación | Alto | Media | Medio-Alto | 🔧 Testing | P1 |

**Leyenda:**
- ✅ Mitigado en v1.0
- 🔧 Mitigado parcialmente / requiere implementación
- ⚠️ No mitigado (requiere v2.0 o fuera de scope técnico)
- P0 = Crítico (blocker)
- P0* = Crítico para producto final, aceptable en prototipo
- P1 = Alto
- P2 = Medio
- P3 = Bajo

---

## ACCIONES RECOMENDADAS (PRÓXIMOS PASOS)

### Corto Plazo (antes de implementación v1.0)
1. ✅ **Implementar detectors NaN/Inf robustos** (ya en diseño)
2. 🔧 **Crear suite de tests unitarios:** Cada bloque con 5+ test cases
3. 🔧 **Validar estabilidad IIR:** Script automático que verifica polos
4. 🔧 **Test long-run:** Pipeline ejecutando 1 hora con señales variadas

### Medio Plazo (v1.0 → v1.5)
1. ⚠️ **Field testing:** 5-10 usuarios piloto con feedback estructurado
2. ⚠️ **Agregar feedback cancellation estática:** Notch filters en freq. problemáticas
3. 🔧 **Optimizar para fixed-point:** Port a Q15, validar vs float

### Largo Plazo (v2.0)
1. ⚠️ **Multibanda (2-3 bandas):** Compresión independiente por frecuencia
2. ⚠️ **Personalización audiograma:** Implementar NAL-NL2 o DSL v5
3. ⚠️ **Noise reduction:** Algoritmo con latencia < 10 ms
4. ⚠️ **Validación clínica formal:** Estudio con N > 30, métricas STI/PESQ

---

## DISCLAIMER LEGAL (para v1.0)

```
═══════════════════════════════════════════════════════════════════
                        ⚠️  ADVERTENCIA  ⚠️

Este sistema (Delfina DSP v1.0) es un PROTOTIPO DE INVESTIGACIÓN.

NO es un dispositivo médico aprobado.
NO ha sido validado clínicamente.
NO debe usarse sin supervisión de profesional audiólogo.

El sistema puede contener errores que resulten en:
- Amplificación excesiva (riesgo auditivo)
- Señal distorsionada (inteligibilidad reducida)
- Fallos inesperados (interrupción de servicio)

Uso bajo responsabilidad del usuario.

Para uso clínico real, se requiere:
- Validación con estudios IRB-approved
- Certificación según normativas (FDA/CE/equivalente)
- Personalización por audiólogo certificado

═══════════════════════════════════════════════════════════════════
```

---

**FIN DOCUMENTO 06 - RIESGOS Y LÍMITES**

Continúa en: `07_ROADMAP_EXTENSIONES.md`
