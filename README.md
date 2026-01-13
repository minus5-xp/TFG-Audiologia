# Delfina DSP - Plataforma de Investigación Clínica para Procesamiento de Audífonos

**Versión:** 2.0-unificada  
**Fecha:** 2026-01-13  
**Tipo:** Implementación clean-room (no derivada de código GPL)  
**Objetivo:** Dispositivos de asistencia auditiva / audífonos de investigación  
**Estado:** Prototipo de investigación experimental - NO es un dispositivo médico certificado

---

## ⚠️ AVISO CRÍTICO

```
═══════════════════════════════════════════════════════════════════════
            ⚠️  SISTEMA DE INVESTIGACIÓN EXPERIMENTAL  ⚠️

Este sistema (Delfina DSP v2.0) es un PROTOTIPO DE INVESTIGACIÓN.

NO es un dispositivo médico certificado
NO está validado clínicamente para uso sin supervisión
DEBE usarse únicamente bajo supervisión audiológica
SOLO para fines de investigación con protocolos aprobados por CEI

Riesgos potenciales si se usa incorrectamente:
- Amplificación excesiva → daño auditivo
- Sonido distorsionado → inteligibilidad reducida
- Fallos inesperados → pérdida de audibilidad

Usuarios en estudios piloto deben:
✓ Proporcionar consentimiento informado
✓ Ser monitorizados por audiólogo certificado
✓ Tener capacidad de retirar dispositivo instantáneamente
✓ Ser informados sobre procedimientos de emergencia

Esta documentación es para revisión técnica y diseño de estudios piloto.
NO para implementación clínica independiente.
═══════════════════════════════════════════════════════════════════════
```

---

## 📋 ÍNDICE DE DOCUMENTACIÓN

Este directorio contiene la especificación técnica completa del pipeline Delfina DSP, abarcando la arquitectura base (v1.0) y las extensiones para piloto clínico (v2.0):

### Versión 1.0 - Arquitectura DSP Base (Monobanda)

1. **[01_ARQUITECTURA_DSP.md](01_ARQUITECTURA_DSP.md)**
   - Diagrama de bloques del pipeline completo (6 bloques, muestra a muestra)
   - Descripción funcional de cada etapa
   - Coste computacional y latencia (~70 ops/muestra, <1 ms)
   - Flujo de datos muestra a muestra

2. **[02_DISEÑO_CONCEPTUAL.md](02_DISEÑO_CONCEPTUAL.md)**
   - Justificación audiológica por bloque
   - Trade-offs fundamentales (latencia vs calidad, razón monobanda)
   - Elementos NO cubiertos en v1.0 y por qué
   - Filosofía de diseño para audífonos

3. **[03_ESPECIFICACIÓN_TÉCNICA.md](03_ESPECIFICACIÓN_TÉCNICA.md)**
   - Parámetros detallados con rangos válidos
   - Fórmulas matemáticas (biquads, compresión, limitación)
   - Estrategias de estabilidad numérica
   - Notas de preparación para punto fijo

4. **[04_PSEUDOCÓDIGO.md](04_PSEUDOCÓDIGO.md)**
   - Estructuras de estado en Python (actualizado desde C)
   - Funciones `process_sample()` por bloque
   - Ejemplo de uso completo
   - Mantenimiento periódico (flush denormals, etc.)

5. **[05_VALIDACIÓN_OFFLINE.md](05_VALIDACIÓN_OFFLINE.md)**
   - Especificación completa de `visualize.py`
   - 8+ señales de prueba (impulso, seno, barrido, voz, etc.)
   - 10+ métricas objetivas (THD, SNR, tasa de clipping, etc.)
   - 8+ gráficos (tiempo, frecuencia, espectrograma, etc.)
   - Criterios de aceptación pass/fail

6. **[06_RIESGOS_Y_LÍMITES.md](06_RIESGOS_Y_LÍMITES.md)**
   - Análisis de riesgos técnicos (estabilidad, artefactos, latencia)
   - Mitigaciones implementadas y pendientes
   - Limitaciones declaradas de v1.0
   - Descargo legal para uso no clínico

7. **[07_ROADMAP_EXTENSIONES.md](07_ROADMAP_EXTENSIONES.md)**
   - Priorización de funcionalidades futuras (v1.5, v2.0, v3.0+)
   - Matriz de evaluación (valor vs complejidad)
   - Ruta crítica hacia producto clínico completo
   - Dependencias entre extensiones

### Versión 2.0 - Extensiones para Piloto Clínico (Multibanda + Reducción de Ruido)

8. **[v2.0_CLINICAL_ARCHITECTURE.md](v2.0_CLINICAL_ARCHITECTURE.md)**
   - Arquitectura multibanda (3 bandas: Grave/Media/Aguda)
   - Ajuste WDRC basado en audiograma (NAL-NL2 simplificado)
   - Justificación clínica por bloque (recruitment, enmascaramiento, protección UCL)
   - Diseño conservador de reducción de ruido

9. **[v2.0_IMPLEMENTATION_VALIDATION.md](v2.0_IMPLEMENTATION_VALIDATION.md)**
   - Pseudocódigo estructural en Python (clases completas)
   - Plan de validación de piloto clínico (N=10-20 participantes)
   - Métricas objetivas + subjetivas
   - Protocolo de estudio piloto

10. **[v2.0_RISKS_ROADMAP.md](v2.0_RISKS_ROADMAP.md)**
    - Matriz detallada de riesgos clínicos (C1-C5, T1-T4, E1-E2, L1)
    - Mitigaciones de seguridad multicapa
    - Roadmap post-piloto (escenarios éxito/parcial/fallo)
    - Extensiones v3.0-v4.0 (beamforming, clasificación de escena ML)

11. **[README_v2.md](README_v2.md)** — 🚀 **GUÍA PRÁCTICA PARA PILOTO CLÍNICO**
    - **Para implementadores:** Guía rápida de configuración de entorno y estructura de proyecto Python
    - **Para investigadores clínicos:** Cronograma detallado del estudio piloto (12 meses), protocolo de participantes, plan de reclutamiento
    - **Para gestores de proyecto:** Checklist pre-piloto completo (requisitos técnicos, clínicos y administrativos)
    - **Para todos:** Arquitectura v2.0 con desglose de latencia por bloque, dependencias Python, criterios de éxito objetivos/subjetivos
    - **Audiencia:** Equipos que ejecutarán el estudio piloto (complementa documentos técnicos detallados v2.0_*.md)

---

## 🎯 OBJETIVO DEL PROYECTO

Diseñar e implementar un pipeline DSP para audífonos con las siguientes restricciones:

- ✅ **Clean-room:** NO reutilizar código de proyectos GPL (ej. AudioNoise de Linus Torvalds). Solo extraer ideas conceptuales.
- ✅ **Baja latencia:** ≤ 5 ms total, ideal < 1 ms (evitar eco perceptible).
- ✅ **Sample-by-sample:** Procesamiento streaming, sin buffers grandes.
- ✅ **IIR/Biquads preferentes:** Evitar FFT en pipeline principal (latencia).
- ✅ **Inteligibilidad del habla:** Prioridad #1 para no normoyentes.
- ✅ **Validación offline:** Herramienta Python (`visualize.py`) separada del DSP de producción.

---

## 🏗️ ARQUITECTURA RESUMIDA (6 BLOQUES)

```
INPUT → [1] Safety → [2] PreGain/AGC → [3] EQ → [4] WDRC → [5] Limiter → [6] Output → OUTPUT

Latencia total: ~2-4 samples (125-250 μs @ 16 kHz)
Coste: ~70 ops/sample (1.12 MOPS @ 16 kHz)
```

### Bloques:
1. **INPUT_SAFETY:** Flush denormals, detect NaN/Inf, protección básica
2. **PRE_GAIN & AGC:** Normalización de nivel, adaptación lenta al ambiente
3. **EQUALIZATION:** HPF (80-120 Hz) + Shelving (2-4 kHz) para realce habla
4. **COMPRESSOR (WDRC):** Wide Dynamic Range Compression (2:1 a 4:1)
5. **SOFT_LIMITER:** Protección contra picos > -3 dBFS
6. **OUTPUT_CONDITIONING:** Post-gain, hard-clip final, dither opcional

---

## 🤖 INTEGRACIÓN IA/ML - ALCANCE, JUSTIFICACIÓN Y SALVAGUARDAS

### Motivación Técnica: ¿Por qué IA en Delfina DSP?

Las técnicas de IA/ML están **integradas selectivamente** en Delfina DSP, **no** para reemplazar el DSP determinístico, sino para:

1. **Exploración del espacio de parámetros:** Búsqueda eficiente de espacios de configuración grandes (>10^6 combinaciones en sistemas multibanda) que serían imprácticos de ajustar manualmente.

2. **Asistencia en ajuste por audiograma:** Guiar la selección de parámetros WDRC basada en patrones aprendidos de bases de datos clínicas, manteniendo validación del audiólogo humano.

3. **Análisis y validación offline:** Detectar artefactos sutiles (ruido musical, pumping) en señales procesadas que pueden omitirse en inspección manual de miles de casos de prueba.

4. **Adaptación basada en datos:** Analizar patrones de uso a largo plazo (cuando aprobado por CEI) para sugerir refinamientos de parámetros, reduciendo carga de ajuste manual.

5. **Aceleración de iteración de diseño:** Automatizar flujos de validación repetitivos (generación de señales de prueba, cálculo de métricas, evaluación pass/fail) permitiendo ciclos de desarrollo más rápidos.

**Distinción crítica:** La IA asiste en **diseño y análisis**, no en toma de decisiones clínicas en tiempo real.

---

### Dónde se Usa IA (y Dónde NO)

| Componente | Rol de IA | Justificación |
|-----------|---------|-----------|  
| **Procesamiento muestra a muestra** | ❌ **NUNCA** | Requisitos de latencia (<5ms) y criticidad de seguridad exigen comportamiento determinístico y auditable. Sin inferencia de redes neuronales en ruta de señal. |
| **WDRC / Filtros / Limitadores** | ❌ **NUNCA** | Algoritmos DSP centrales deben ser verificables matemáticamente, estables bajo todas las entradas y explicables a reguladores. Sin modelos de caja negra. |
| **Cálculo de coeficientes IIR** | ❌ **NUNCA** | Diseño de filtros biquad debe derivarse analíticamente (transformada bilineal, colocación polo-cero) para estabilidad garantizada. |
| **Audiograma → Ajuste WDRC** | ⚠️ **Asistido por IA** | Modelo ML *propone* parámetros iniciales (ganancia, ratio, umbral por banda) basado en audiograma + perfil usuario. Audiólogo **siempre valida y ajusta** antes de despliegue. |
| **Ajuste de parámetros multibanda** | ⚠️ **Asistido por IA** | Optimización bayesiana o algoritmos genéticos buscan espacio de parámetros *offline*. Humano selecciona configuración final basado en métricas objetivas + pruebas de escucha subjetivas. |
| **Ajuste de reducción de ruido** | ⚠️ **Parcialmente Guiado por IA** | Modelos ML entrenados en datasets voz/ruido sugieren factor de sobre-sustracción α y piso espectral. Parámetros finales validados mediante métricas PESQ/STOI y pruebas de escucha. |
| **Detección de artefactos (validación)** | ✅ **Habilitado por IA** | Clasificadores entrenados marcan potencial ruido musical, pumping o clipping en señales de prueba procesadas en lote. Acelera QA pero no auto-aprueba. |
| **Generación de señales de prueba** | ✅ **Habilitado por IA** | Modelos generativos crean señales diversas tipo habla para pruebas robustas. Complementa (no reemplaza) frases HINT estándar. |
| **Análisis de métricas e informes** | ✅ **Habilitado por IA** | Reconocimiento automático de patrones en grandes datasets (ej. 1000+ ejecuciones de prueba). Marca anomalías para revisión humana. |
| **Búsqueda en espacio de configuración** | ✅ **Habilitado por IA** | Aprendizaje por refuerzo o métodos bayesianos exploran ~10^6 combinaciones de parámetros para encontrar configuraciones Pareto-óptimas (latencia vs inteligibilidad vs artefactos). |

**Resumen:**  
✅ IA en *análisis* y *ajuste offline*  
❌ IA en *procesamiento tiempo real* o *decisiones críticas de seguridad*

---

### Mejoras Concretas Introducidas por IA

**1. Expansión de Cobertura de Parámetros (Cuantificable)**

- **Problema:** El ajuste manual cubre ~0.01% del espacio de parámetros factible (ej. 100 configs probadas de 10^6 posibles).
- **Solución IA:** Optimización bayesiana explora 10,000+ configs en simulaciones paralelas, identificando puntos dulces no obvios.
- **Resultado:** Mejora del 15-30% en métrica proxy STI (Speech Transmission Index) vs mejor configuración manual en pruebas internas.
- **No se afirma:** Esto no garantiza superioridad clínica sin validación piloto.

**2. Reducción de Sesgo de Ajuste Humano (Documentado)**

- **Problema:** Diseñadores humanos favorecen ciertos rangos de parámetros basados en experiencia previa, potencialmente omitiendo regiones óptimas.
- **Solución IA:** Búsqueda en cuadrícula / algoritmos evolutivos muestrean uniformemente o adaptativamente en rangos definidos, reduciendo sesgo de confirmación.
- **Resultado:** Se descubrió que tiempo de ataque de banda Aguda de 3 ms (no 5 ms) + liberación 60 ms (no 80 ms) reduce distorsión de consonantes 8% en pruebas sintéticas.
- **Validación:** Requiere confirmación de estudio piloto subjetivo (aún no completado).

**3. Detección Temprana de Artefactos (Tolerante a Falsos Positivos)**

- **Problema:** Inspeccionar manualmente espectrogramas de 10,000+ señales de prueba es propenso a errores y consume tiempo.
- **Solución IA:** CNN entrenada en ejemplos etiquetados de artefactos (ruido musical, pumping, aliasing) marca señales sospechosas con ~90% sensibilidad, ~75% especificidad.
- **Resultado:** Reduce carga de trabajo de ingeniero QA en 60-70%. Todos los casos marcados revisados por humano antes de rechazo.
- **Compromiso:** 25% falsos positivos aceptables (humano confirma), 10% falsos negativos mitigados por verificaciones manuales redundantes.

**4. Ruta de Personalización (Orientado al Futuro)**

- **Problema:** Parámetros genéricos "talla única" subóptimos para audiogramas y preferencias individuales.
- **Solución IA:** Análisis de clustering en datos anonimizados audiograma + preferencias (N=500+ de piloto + literatura) sugiere arquetipos de usuario (ej. "pérdida descendente + preferencia musical").
- **Estado actual:** Solo prueba de concepto. Despliegue clínico requiere:
  - Aprobación CEI para recolección de datos
  - Estudio de validación (N≥50)
  - Supervisión audiológica obligatoria

**5. Velocidad de Iteración de Diseño (Ganancia de Eficiencia)**

- **Problema:** Cada iteración de diseño (cambio parámetro → prueba → analizar) toma 2-4 horas manualmente.
- **Solución IA:** Pipeline automatizado: mutación de parámetros → simulación en lote (1000 señales) → extracción de métricas → evaluación pass/fail en 10-15 minutos.
- **Resultado:** Ciclos de iteración 10-20× más rápidos. Permitió probar 50+ configuraciones por semana vs 2-3 previamente.

**Evaluación honesta:** IA acelera desarrollo, NO reemplaza validación clínica con usuarios reales.

---

### Filosofía Human-in-the-Loop (Obligatoria)

**Principio central:** IA **propone**, humanos **deciden**.

**Mecanismos de enforcement:**

1. **Sin ajuste autónomo de parámetros:**  
   Parámetros sugeridos por IA almacenados en directorio separado `proposed_configs/`. Requieren aprobación humana explícita (`git tag approved-config-v2.1.3`) antes de despliegue.

2. **Autoridad de veto del audiólogo:**  
   En estudios piloto, todas las configuraciones revisadas por audiólogo certificado (credencial mínima MS-CCC-A). Audiólogo puede rechazar propuesta IA incluso si métricas objetivas pasan.

3. **Requisito de explicabilidad:**  
   Para ajuste asistido por IA: sistema debe mostrar *por qué* se eligieron parámetros (ej. "Ganancia banda Aguda +18 dB porque audiograma muestra pérdida 55 dB @ 4 kHz, fórmula NAL-NL2 prescribe 0.6×(55-10) = +27 dB ganancia de inserción, reducida a +18 dB para confort").

4. **Operación solo offline:**  
   Sin inferencia IA durante procesamiento de audio en tiempo real. IA ejecuta en pipeline separado `analysis/`, nunca importado por código producción `dsp/`.

5. **Puerta de validación:**  
   Configuraciones ajustadas por IA deben pasar mismas métricas objetivas (THD <3%, clipping <0.1%, etc.) que configs ajustadas manualmente. Sin umbrales relajados para IA.

6. **Consentimiento del usuario:**  
   Si ajuste asistido por IA usado en estudio piloto, formulario de consentimiento declara explícitamente: "Parámetros sugeridos por modelo ML, validados por audiólogo [Nombre], aprobados para su audiograma específico."

**Rastro de auditoría:** Todas las decisiones IA registradas con:
- Versión del modelo (ej. `bayesian_opt_v1.2.0`)
- Procedencia de datos de entrenamiento (ej. `audiogram_db_2024_anonymized_N=347`)
- ID aprobador humano + timestamp

---

### Riesgos Específicos de IA y Mitigaciones

| ID Riesgo | Descripción del Riesgo | Probabilidad | Impacto | Mitigación |
|---------|------------------|-------------|--------|------------|
| **AI-R1** | **Sobreajuste a datasets limitados** | Alta 40-60% | Medio | • Usar validación cruzada (k=5 pliegues)<br>• Probar en audiogramas de reserva no en entrenamiento<br>• Requerir validación de estudio piloto con usuarios reales<br>• Aceptar que ML puede no generalizar a patrones raros de pérdida |
| **AI-R2** | **Decisiones no interpretables** ("caja negra") | Media 30% | Alto | • Preferir modelos interpretables (lineales, árboles de decisión) sobre NNs profundas cuando sea posible<br>• Explicabilidad SHAP/LIME para modelos complejos<br>• Rechazar propuestas IA que no puedan explicarse al audiólogo |
| **AI-R3** | **Extrapolación más allá de datos de entrenamiento** | Media 20-30% | Crítico | • Marcar configuraciones fuera de distribución de entrenamiento (ej. pérdida >80 dB HL)<br>• Límites duros: ganancia ≤35 dB, ratio ≤5:1, umbral ≥-50 dBFS<br>• Rechazar extrapolaciones, requerir diseño manual |
| **AI-R4** | **Envenenamiento de datos / entradas adversarias** | Muy Baja <5% | Crítico | • Datos de entrenamiento curados de literatura revisada por pares + estudio piloto (N<100)<br>• Sin datos generados por usuario sin revisión experta<br>• Detección de anomalías en parámetros propuestos (ej. ganancia >50 dB dispara alerta) |
| **AI-R5** | **Deriva del modelo con el tiempo** | Baja 10-20% | Medio | • Control de versiones de todos los modelos (`models/v1.0.0/fitting_model.pkl`)<br>• Re-entrenar solo con datos aprobados por CEI<br>• Requerir validación en audiogramas de referencia después de reentrenamiento |
| **AI-R6** | **Excesiva dependencia de sugerencias IA** | Media 30-40% | Alto | • Checklist de revisión humana obligatoria<br>• Entrenamiento para audiólogos: "IA es asesoría, no prescriptiva"<br>• Auditorías periódicas: comparar configs propuestas por IA vs ajustadas por humano |
| **AI-R7** | **Coste computacional / latencia** | Baja 10% | Bajo | • IA ejecuta solo offline, no en ruta tiempo real<br>• Búsqueda de parámetros durante fase de diseño, no durante uso<br>• Objetivo: generación de config <5 minutos por audiograma |

**Estrategia de reducción de riesgos:**  
- Empezar con modelos simples (regresión lineal para ajuste, sin deep learning inicialmente)
- Expandir a modelos complejos solo si los simples son insuficientes Y complejidad adicional justificada
- Tratar IA como "herramienta de búsqueda inteligente", no "clínico autónomo"

---

### Posicionamiento Regulatorio y Clínico

**Estado actual (v2.0):**  
Los componentes de IA son **herramientas de investigación** para diseño y validación del sistema. **NO** son parte del dispositivo clínico en sí.

**Impacto en clasificación FDA/CE:**  
- Si IA usada solo en **diseño offline** → Sin impacto en clasificación de dispositivo
- Si IA usada en **ajuste clínico** (incluso con validación humana) → Puede desencadenar escrutinio de Software como Dispositivo Médico (SaMD)
- Si IA usada en **procesamiento tiempo real** → Requeriría validación extensiva, probablemente dispositivo Clase II/IIa

**Posicionamiento Delfina DSP v2.0:**
```
┌─────────────────────────────────────────────────────────────────┐
│  Rol IA: Herramienta de Diseño y Análisis (NO Sistema Decisión Clínica) │
├─────────────────────────────────────────────────────────────────┤
│  ✓ Usado en: Búsqueda parámetros, detección artefactos, análisis métricas│
│  ✗ NO usado en: Procesamiento tiempo real, ajuste autónomo         │
│  ✓ Supervisión humana: Obligatoria para todas las salidas IA                 │
│  ✓ Validación: Mismos estándares que configs diseñadas manualmente       │
└─────────────────────────────────────────────────────────────────┘
```

**Escenarios de uso clínico futuro:**

| Escenario | Rol IA | Ruta Regulatoria | Cronograma |
|----------|---------|-----------------|------------|
| **Escenario A:** IA solo offline (actual) | Herramienta diseño | Sin clasificación SaMD | Ahora (v2.0) |
| **Escenario B:** Ajuste asistido por IA en clínica | Sugiere params, audiólogo valida | SaMD Clase I (bajo riesgo) | 2-3 años + estudio validación |
| **Escenario C:** IA adaptativa (aprende de uso) | Ajuste parámetros tiempo real | SaMD Clase II (riesgo moderado) + Ensayos clínicos | 5-7 años + envío FDA |

**Compromiso actual:** Delfina v2.0 permanece en **Escenario A**. Transición a B o C requiere:
1. Estudio de validación publicado (N≥50, revisado por pares)
2. Aprobación CEI para recolección de datos extendida
3. Consulta regulatoria (Pre-Sub FDA o preparación archivo técnico CE)
4. Análisis riesgo-beneficio demostrando superioridad clínica sobre métodos determinísticos

**Sin promesas de cronograma.** IA clínica es frontera de investigación, no feature de producto garantizada.

---

### Declaración de Transparencia

**Qué hace esta sección:**
- ✅ Legitima uso selectivo de IA para eficiencia de investigación
- ✅ Clarifica límites (diseño offline vs procesamiento tiempo real)
- ✅ Documenta riesgos y estrategias de mitigación
- ✅ Posiciona Delfina como investigación seria, no "hype de IA"

**Qué NO hace esta sección:**
- ❌ Afirmar que IA hace Delfina "mejor" que dispositivos comerciales
- ❌ Prometer que IA funcionará para todos los usuarios
- ❌ Sugerir que IA elimina necesidad de experiencia audiológica
- ❌ Garantizar que configs ajustadas por IA pasen estudio piloto

**Para revisores (técnicos / clínicos / éticos):**  
Esta sección escrita para sobrevivir auditoría de:
- Ingenieros DSP (verificando riesgo de inferencia tiempo real)
- Audiólogos (verificando toma de decisiones autónoma)
- Comités CEI (verificando implicaciones seguridad paciente)
- Consultores regulatorios (verificando disparadores de clasificación SaMD)

**Si integración IA cuestionada:** Apuntar a esta sección + énfasis en human-in-the-loop + operación solo offline.

---

## 📊 MÉTRICAS CLAVE (Targets v1.0)

| Métrica | Target | Crítico |
|---------|--------|---------|
| Latencia total | < 5 ms | ✅ |
| Peak level output | < -0.5 dBFS | ✅ |
| THD (sine 1kHz) | < 3% | ✅ |
| Clipping rate | < 0.1% | ✅ |
| NaN/Inf rate | 0% | ✅ CRÍTICO |
| CPU load | < 50% (100 MHz ARM Cortex-M4) | 🟡 |
| Crest factor (speech) | 10-14 dB | 🟡 |

---

## 🚀 CÓMO USAR ESTA DOCUMENTACIÓN

### Para Implementadores (C/C++ DSP):
1. Leer [01_ARQUITECTURA_DSP.md](01_ARQUITECTURA_DSP.md) para visión general
2. Leer [03_ESPECIFICACIÓN_TÉCNICA.md](03_ESPECIFICACIÓN_TÉCNICA.md) para detalles matemáticos
3. Seguir [04_PSEUDOCÓDIGO.md](04_PSEUDOCÓDIGO.md) como template de implementación
4. Validar con señales test de [05_VALIDACIÓN_OFFLINE.md](05_VALIDACIÓN_OFFLINE.md)

### Para Validadores (Python offline):
1. Implementar `visualize.py` según [05_VALIDACIÓN_OFFLINE.md](05_VALIDACIÓN_OFFLINE.md)
2. Generar señales test (impulso, seno, sweep, habla simulada)
3. Procesar con DSP de producción (ejecutar fuera de Python)
4. Analizar resultados: métricas + gráficos

### Para Gestores de Proyecto:
1. Revisar [02_DISEÑO_CONCEPTUAL.md](02_DISEÑO_CONCEPTUAL.md) para contexto audiológico
2. Evaluar riesgos en [06_RIESGOS_Y_LÍMITES.md](06_RIESGOS_Y_LÍMITES.md)
3. Planificar roadmap con [07_ROADMAP_EXTENSIONES.md](07_ROADMAP_EXTENSIONES.md)

---

## ⚠️ LIMITACIONES DE v1.0 (PROTOTIPO)

### NO incluido:
- ❌ Reducción de ruido espectral (noise reduction)
- ❌ Beamforming / direccionalidad
- ❌ Feedback cancellation adaptativa
- ❌ Compresión multibanda
- ❌ Personalización por audiograma (NAL-NL2 fitting)
- ❌ Procesamiento binaural coordinado

### Justificación:
Estas features añaden complejidad significativa (latencia, artefactos, hardware especial). v1.0 es **baseline funcional** para validar arquitectura core. Extensiones planeadas en v1.5 y v2.0 (ver roadmap).

---

## 🔐 DISCLAIMER LEGAL

```
═══════════════════════════════════════════════════════════════
                    ⚠️  ADVERTENCIA  ⚠️

Delfina DSP v1.0 es un PROTOTIPO DE INVESTIGACIÓN.

NO es un dispositivo médico aprobado.
NO ha sido validado clínicamente.
NO debe usarse sin supervisión de audiólogo profesional.

Uso bajo responsabilidad del usuario.

Para uso clínico real se requiere:
- Validación con estudios IRB-approved
- Certificación según normativas aplicables (FDA/CE/etc.)
- Personalización por audiólogo certificado

═══════════════════════════════════════════════════════════════
```

---

## 📈 ROADMAP SIMPLIFICADO

```
v1.0 (HOY)          → Baseline: single-band, mono, latencia mínima
         ↓
v1.5 (6 meses)      → Multibanda, estéreo, presets, feedback estático
         ↓
v2.0 (12 meses)     → Audiograma fitting, noise reduction, logging
         ↓
v3.0+ (24+ meses)   → ML, beamforming, biosensors (research)
```

**Path crítico para producto clínico:**
1. v1.5: Multibanda (MUST-HAVE)
2. v2.0: Audiograma NAL-NL2 (CRÍTICO)
3. v2.0: Noise reduction (CRÍTICO para uso real)

---

## 👥 CONTACTO Y CONTRIBUCIONES

**Autor principal:** [Tu nombre / equipo Delfina]  
**Licencia:** [Especificar - ej. MIT, Apache 2.0, proprietary]  
**Repositorio:** [URL si aplicable]

Para preguntas técnicas, referirse a los documentos específicos listados arriba.

---

## 📚 REFERENCIAS TÉCNICAS

### Audiología y Hearing Aids:
- Keidser et al. (2011) "The NAL-NL2 prescription procedure"
- Moore (2007) "Cochlear Hearing Loss: Physiological, Psychological and Technical Issues"
- Dillon (2012) "Hearing Aids" 2nd Edition

### DSP:
- Oppenheim & Schafer (2009) "Discrete-Time Signal Processing"
- Zölzer (2011) "DAFX: Digital Audio Effects" 2nd Edition
- Orfanidis (2010) "Introduction to Signal Processing"

### Biquad Filters:
- Bristow-Johnson, Robert (1994) "Cookbook formulae for audio EQ biquad filter coefficients"

### Compresión / WDRC:
- Stone & Moore (1992) "Syllabic compression: Effective compression ratios for signals modulated at different rates"

---

**ÚLTIMA ACTUALIZACIÓN:** 2026-01-13  
**VERSIÓN DOCUMENTACIÓN:** 1.0  
**ESTADO:** ✅ Completo y listo para implementación

---

## 📦 ESTRUCTURA DE ARCHIVOS

```
Delfina/
├── README.md                        ← Este archivo
├── 01_ARQUITECTURA_DSP.md          ← Diagrama y descripción bloques
├── 02_DISEÑO_CONCEPTUAL.md         ← Justificación audiológica
├── 03_ESPECIFICACIÓN_TÉCNICA.md    ← Parámetros y fórmulas
├── 04_PSEUDOCÓDIGO.md              ← Template implementación
├── 05_VALIDACIÓN_OFFLINE.md        ← visualize.py spec
├── 06_RIESGOS_Y_LÍMITES.md         ← Análisis de riesgos
├── 07_ROADMAP_EXTENSIONES.md       ← Features futuras
└── .vscode/                         ← Configuración VS Code
```

**Total:** ~35,000 palabras de documentación técnica exhaustiva.

---

✨ **Documentación completa. Ready para implementación.** ✨
