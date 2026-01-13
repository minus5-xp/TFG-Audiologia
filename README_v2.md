# Delfina DSP v2.0 - Sistema de Piloto Clínico

**PROTOTIPO EXPERIMENTAL DE INVESTIGACIÓN - NO ES UN DISPOSITIVO MÉDICO**

---

## 📋 RESUMEN EJECUTIVO

**Delfina DSP v2.0** es un pipeline de procesamiento digital de señal para audífonos experimentales, diseñado para **estudios clínicos piloto** con usuarios con hipoacusia neurosensorial (SNHL) leve-moderada.

**Objetivo principal:**  
Mejorar inteligibilidad del habla en ambientes ruidosos mediante compresión multibanda personalizada por audiograma y reducción de ruido espectral conservadora.

**Estado:** Pre-clínico, documentación completa, pendiente implementación Python

**Uso permitido:** Únicamente en estudios aprobados por CEI con supervisión audiológica

---

## ⚠️ DISCLAIMER CRÍTICO

```
═══════════════════════════════════════════════════════════════════

            ⚠️  SISTEMA EXPERIMENTAL DE INVESTIGACIÓN  ⚠️

Este sistema NO es:
❌ Un dispositivo médico certificado (FDA/CE)
❌ Un reemplazo de audífono comercial
❌ Un sustituto de atención audiológica profesional

Este sistema SOLO debe usarse:
✅ En estudios con aprobación ética (CEI)
✅ Con supervisión de audiólogo certificado
✅ Con participantes que firmaron consentimiento informado
✅ En entorno controlado con protocolo de seguridad

Uso inadecuado puede causar:
⚠️ Daño auditivo por sobre-amplificación
⚠️ Ineficacia terapéutica
⚠️ Pérdida de tiempo en tratamiento adecuado

═══════════════════════════════════════════════════════════════════
```

---

## 📁 ESTRUCTURA DE DOCUMENTACIÓN

### Documentos Técnicos Principales

| Archivo | Contenido | Audiencia |
|---------|-----------|-----------|
| **[v2.0_CLINICAL_ARCHITECTURE.md](v2.0_CLINICAL_ARCHITECTURE.md)** | Arquitectura DSP completa, justificación clínica por bloque, fitting matemático audiograma | Ingenieros DSP + Audiólogos |
| **[v2.0_IMPLEMENTATION_VALIDATION.md](v2.0_IMPLEMENTATION_VALIDATION.md)** | Pseudocódigo Python estructural, plan validación clínica, métricas objetivas/subjetivas | Implementadores + Investigadores clínicos |
| **[v2.0_RISKS_ROADMAP.md](v2.0_RISKS_ROADMAP.md)** | Riesgos clínicos/técnicos, mitigaciones, limitaciones, roadmap post-piloto | Project managers + Comité ético |
| **[README_v2.md](README_v2.md)** (este archivo) | Índice maestro, guía rápida, disclaimers | Todos |

### Documentos v1.0 (Baseline)

Sistema baseline (single-band, sin NR, sin fitting):

- `01_ARQUITECTURA_DSP.md` - v1.0 architecture
- `02_DISEÑO_CONCEPTUAL.md` - v1.0 conceptual rationale
- `03_ESPECIFICACIÓN_TÉCNICA.md` - v1.0 technical specs
- `04_PSEUDOCÓDIGO.md` - v1.0 pseudocode
- `05_VALIDACIÓN_OFFLINE.md` - v1.0 validation
- `06_RIESGOS_Y_LÍMITES.md` - v1.0 risks
- `07_ROADMAP_EXTENSIONES.md` - v1.0 → v2.0 evolution
- `README.md` - v1.0 master index

---

## 🏗️ ARQUITECTURA v2.0 - VISTA RÁPIDA

```
┌─────────────────────────────────────────────────────────────────┐
│                 DELFINA DSP v2.0 PIPELINE                       │
└─────────────────────────────────────────────────────────────────┘

INPUT (mono, 16 kHz, float32)
│
├─ [1] Safety Monitor          (~0 ms latency, 5 ops)
│   └─ NaN/Inf/denormal handling, emergency bypass
│
├─ [2] PreGain + AGC Slow       (~0 ms, 10 ops)
│   └─ User gain + ambient adaptation
│
├─ [3] Multiband Splitter       (~0.3 ms, 60 ops)
│   └─ 3 bands: Low (80-1k), Mid (1-3k), High (3-8k Hz)
│       Linkwitz-Riley 4th order crossovers
│
├─ [4] WDRC × 3 Bands           (~0 ms, 60 ops)
│   ├─ Low:  Ratio 1.5-2.5:1, attack 20ms, release 200ms
│   ├─ Mid:  Ratio 2.5-4:1,   attack 10ms, release 100ms
│   └─ High: Ratio 3-5:1,     attack 5ms,  release 80ms
│       ↑ Parameters derived from audiogram (NAL-NL2 like)
│
├─ [5] Multiband Combiner       (~0.3 ms, 10 ops)
│   └─ Phase-coherent sum
│
├─ [6] Noise Reduction          (~12-16 ms, 30 ops amortized)
│   └─ Spectral subtraction, FFT 512, hop 128
│       Conservative (floor 0.1, α=1.0)
│       ⚠️ Opcional, puede deshabilitarse
│
├─ [7] Soft Limiter             (~0 ms, 10 ops)
│   └─ UCL protection, threshold -3 dBFS
│
└─ [8] Output Conditioning      (~0 ms, 5 ops)
    └─ Post-gain + hard-clip safety

OUTPUT (|y| ≤ 1.0 guaranteed)

═══════════════════════════════════════════════════════════════════
TOTAL LATENCY:
  - Without NR: ~0.6-1.0 ms   (acceptable all scenarios)
  - With NR:    ~13-17 ms     (acceptable open-fit, check closed-fit)

TOTAL COMPUTATIONAL: ~190 ops/sample (manageable desktop/mobile)
MEMORY FOOTPRINT:    ~12 KB (FFT buffers dominant)
═══════════════════════════════════════════════════════════════════
```

---

## 🎯 CARACTERÍSTICAS CLÍNICAS CLAVE

### 1. Personalización por Audiograma

**Input:**
```python
audiogram = {
    250:  30,  # dB HL (Hearing Level)
    500:  35,
    1000: 40,
    2000: 50,
    4000: 60,
    8000: 65
}
```

**Output:**  
Parámetros WDRC optimizados por banda (ganancia, ratio, threshold) mediante fórmula NAL-NL2 simplificada.

**Ejemplo resultante:**
- Low band:  +8 dB gain, ratio 2:1
- Mid band:  +17 dB gain, ratio 3:1
- High band: +28 dB gain, ratio 4.5:1

---

### 2. WDRC Multibanda - Core del Tratamiento

**¿Por qué multibanda?**  
- Pérdida auditiva NO es flat → necesita compensación diferencial
- Bajas frecuencias enmascaran altas → separación permite control independiente
- High-freq loss más común → permite ganancia agresiva solo donde se necesita

**Evidencia clínica:**  
Multibanda con ≥3 bandas mejora inteligibilidad en ruido vs single-band (Keidser et al. 2007)

---

### 3. Noise Reduction Conservadora

**Algoritmo:** Spectral subtraction con safeguards clínicos

**Parámetros conservadores:**
- Over-subtraction: α = 1.0 (NO agresivo, típico 2-3)
- Spectral floor: 0.1 (nunca supresión total)
- Temporal smoothing: 70% actual + 30% previous

**Trade-off honesto:**
- ✅ Mejora SNR +3-6 dB (en ambientes favorables)
- ❌ Puede causar musical noise residual
- ❌ Añade latencia +12-16 ms

**Decisión clínica:** Activar en ruido estacionario, desactivar en música/silencio

---

### 4. Safety Multi-Layer

**Protecciones:**
1. Safety monitor: NaN/Inf/denormal → replace con 0 o bypass
2. WDRC: Limita ganancia máxima por banda
3. Soft limiter: Threshold -3 dBFS (UCL protection)
4. Output conditioning: Hard-clip final ±1.0
5. Watchdog: Si output silencio prolongado → emergency bypass

**Resultado:** Probabilidad fallo catastrófico < 0.01% (target)

---

## 📊 MÉTRICAS DE VALIDACIÓN

### Objetivas (Técnicas - Pre-clínico)

| Métrica | Threshold | Método |
|---------|-----------|--------|
| Peak level | < -0.5 dBFS | Max absolute |
| Clipping rate | < 0.1% | Count samples > 0.99 |
| THD | < 3% | FFT-based harmonics |
| Latency | < 25 ms | Cross-correlation |
| SNR improvement | > +3 dB | Speech + noise test |
| STI proxy | > 0.6 | Modulation depth |

### Subjetivas (Clínicas - Pilot study)

| Métrica | Threshold | Método |
|---------|-----------|--------|
| Word recognition @ 0dB SNR | > 70% | HINT test |
| MOS Quality | > 3.5 / 5.0 | Likert scale |
| Preference vs bypass | > 60% | Forced choice |
| Daily use | > 4 hrs/day | Log diary |
| Comfort rating | > 3.5 / 5.0 | Questionnaire |

**CRITERIO GLOBAL PASS:**  
(Todos objetivos PASS) AND (≥3 subjetivos PASS) AND (Sin safety issues)

---

## 🧪 PLAN DE PILOT STUDY

### Timeline Esperado

```
┌─────────────────────────────────────────────────────────────┐
│               CRONOGRAMA DEL ESTUDIO PILOTO               │
└─────────────────────────────────────────────────────────────┘

Mes 1-2:    Implementación técnica (Python DSP + análisis)
Mes 3:      Validación técnica (señales de prueba, pass/fail)
Mes 4:      Envío y aprobación CEI
Mes 5-6:    Reclutamiento de participantes (N=10-20)
Mes 7:      Evaluaciones basales (audiograma, HINT, cuestionarios)
Mes 8-10:   Período de uso del dispositivo (2-4 semanas por participante)
            - Semana 1: Aclimatación (2 hrs/día)
            - Semana 2: Uso extendido (4-6 hrs/día)
            - Semana 3-4: Evaluación completa
Mes 11:     Análisis de datos + informe
Mes 12:     Decisión Go/No-Go + preparación de publicación

TOTAL: 12 meses desde inicio hasta punto de decisión
```

---

### Participantes

**Criterios inclusión:**
- Edad: 25-75 años
- SNHL bilateral simétrico
- Pérdida leve-moderada (30-60 dB HL @ PTA)
- No experiencia previa con audífonos (preferred) o >6 meses sin uso
- Capacidad cognitiva para consentimiento + testing
- Disponibilidad 4 visitas clínicas

**Criterios exclusión:**
- Pérdida conductiva o mixta
- Asimetría >15 dB entre oídos
- Hiperacusia diagnosticada
- Tinnitus severo (THI > 50)
- Condiciones médicas inestables

**N objetivo:** 15 completers (reclutar 20, esperar 25% dropout)

---

### Protocolo por Participante

**Visita 1 (Baseline):**
- Consent informado
- Audiometría tonal (250-8000 Hz)
- Timpanometría (descartar problema medio)
- HINT test sin dispositivo
- Cuestionarios: APHAB, SADL (baseline)

**Visita 2 (Fitting):**
- Fitting personalizado (audiograma → parámetros WDRC)
- Verificación REM (Real-Ear Measurement) si disponible
- Training uso dispositivo (30 min)
- Emergency protocol briefing

**Período de uso (3-4 semanas):**
- Semana 1: 2 hrs/día, ambientes silenciosos
- Semana 2: 4 hrs/día, incrementar complejidad
- Semana 3-4: Uso normal (máximo tolerable)
- Daily log: horas uso, situaciones, issues

**Visita 3 (Mid-point check, semana 2):**
- Troubleshooting
- Ajuste parámetros si necesario
- Questionnaire intermedio

**Visita 4 (Final evaluation):**
- HINT test con dispositivo (múltiples SNR)
- Cuestionarios: APHAB, SADL, IOI-HA
- Listening tests específicos (musical noise rating, etc.)
- Exit interview (semi-estructurado)
- Return device

---

## 🚦 CRITERIOS DE DECISIÓN POST-PILOTO

### Escenario 1: ÉXITO ✅ (Go to v2.1)

**Evidencia:**
- Word recognition improvement ≥ 15%
- MOS Quality ≥ 4.0 / 5.0
- Preference ≥ 70% Delfina vs bypass
- Daily use ≥ 5 hrs/day
- Zero safety incidents

**Acción:**
- Refinar parámetros basado en feedback específico
- Preparar clinical trial Fase II (N=50-100)
- Considerar funding Series A
- Publicar resultados en peer-review journal

**Timeline:** v2.1 en 6 meses, clinical trial en 12-18 meses

---

### Escenario 2: PARCIAL ⚠️ (Pivot)

**Evidencia:**
- Word recognition improvement +5-10% (marginal)
- MOS Quality 3.0-3.5 (acceptable pero no excelente)
- Preference 50-60% (dividido)
- Feedback consistente sobre issue específico (ej. musical noise)

**Acción:**
- Identificar componente problemático (likely NR)
- Redesign focalizado (ej. switch Wiener filter)
- Re-testing con N=5 subgrupo
- Decisión go/no-go en 3-6 meses adicionales

**Timeline:** Pivot en 6 meses, re-evaluación en 12 meses

---

### Escenario 3: FRACASO ❌ (No-Go o Pivot Radical)

**Evidencia:**
- Word recognition NO improvement o empeora
- MOS Quality < 3.0 (inaceptable)
- Preference < 40% (mayoría prefiere bypass)
- Safety incident (ej. 1+ usuario reporta dolor)

**Acción:**
- Stop desarrollo inmediato
- Análisis post-mortem exhaustivo
- Publicar resultados negativos (transparencia científica)
- Considerar:
  - ¿Problema fundamental arquitectura?
  - ¿Hardware inadecuado (necesita dual-mic)?
  - ¿Población target incorrecta?
- Decisión: pivot radical o terminar proyecto

**Timeline:** Decisión en 2-4 semanas post-análisis

---

## 🔧 IMPLEMENTACIÓN - ESTRUCTURA DE CÓDIGO

### Directorio Propuesto

```
delfina_v2/
│
├── dsp/                          # PRODUCCIÓN (Python)
│   ├── __init__.py
│   ├── pipeline.py               # DelfinaPipelineV2 class
│   ├── blocks/
│   │   ├── safety.py
│   │   ├── pregain_agc.py
│   │   ├── multiband.py          # Splitter + Combiner
│   │   ├── wdrc.py               # WDRC class
│   │   ├── noise_reduction.py    # Spectral subtraction
│   │   ├── limiter.py
│   │   └── output.py
│   ├── filters.py                # Biquad, LR4 design
│   ├── fitting.py                # Audiogram → params
│   └── utils.py
│
├── analysis/                     # VALIDACIÓN OFFLINE
│   ├── metrics.py                # Compute all metrics
│   ├── signals.py                # Test signal generation
│   ├── plots.py                  # Visualization (matplotlib)
│   ├── validate.py               # Master validation script
│   └── analyze_pilot.py          # Pilot study data analysis
│
├── tests/                        # Unit tests (pytest)
│   ├── test_filters.py
│   ├── test_wdrc.py
│   ├── test_multiband.py
│   ├── test_noise_reduction.py
│   └── test_pipeline.py
│
├── configs/
│   ├── audiogram_examples.json   # Example audiograms
│   ├── default_config.json
│   └── participants/             # Pilot study configs
│       ├── P001_config.json
│       └── ...
│
├── scripts/
│   ├── batch_process.py          # Process audio files offline
│   ├── real_time_sim.py          # Real-time simulation (PyAudio)
│   └── generate_report.py        # Generate validation report
│
├── docs/                         # Esta documentación
│   ├── v2.0_CLINICAL_ARCHITECTURE.md
│   ├── v2.0_IMPLEMENTATION_VALIDATION.md
│   ├── v2.0_RISKS_ROADMAP.md
│   └── README_v2.md (este archivo)
│
├── data/                         # Test data, pilot results
│   ├── test_signals/
│   ├── speech_samples/
│   └── pilot_results/
│
├── results/                      # Generated outputs
│   ├── technical_validation/
│   ├── pilot_audio/
│   └── reports/
│
├── requirements.txt              # Python dependencies
├── setup.py
└── README.md                     # Project overview
```

---

### Dependencias Python

```txt
# requirements.txt

# Core DSP
numpy>=1.21.0
scipy>=1.7.0

# Audio I/O
soundfile>=0.11.0
pyaudio>=0.2.12  # Real-time simulation

# Analysis & Visualization
matplotlib>=3.4.0
seaborn>=0.11.0

# Scientific computing
scikit-learn>=1.0.0  # For VAD, etc.

# Testing
pytest>=7.0.0
pytest-cov>=3.0.0

# Utilities
tqdm>=4.62.0  # Progress bars
pandas>=1.3.0  # Data analysis
```

---

## 🚀 GUÍA RÁPIDA (Para Implementadores)

### 1. Configurar Entorno

```bash
# Clonar repositorio (cuando exista)
git clone https://github.com/your-org/delfina_v2.git
cd delfina_v2

# Crear entorno virtual
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt
```

---

### 2. Implementar Pipeline DSP

**Orden sugerido:**

1. **Filtros (dsp/filters.py):**  
   Implementar biquad, diseño crossover LR4 (ver v2.0_IMPLEMENTATION_VALIDATION.md)

2. **WDRC (dsp/blocks/wdrc.py):**  
   Algoritmo principal, pruebas aisladas con señales sintéticas

3. **Multibanda (dsp/blocks/multiband.py):**  
   Divisor + Combinador, validar respuesta plana

4. **Noise Reduction (dsp/blocks/noise_reduction.py):**  
   Más complejo, implementar último, allow disable

5. **Other blocks:**  
   Safety, PreGain, Limiter, Output (más simples)

6. **Pipeline (dsp/pipeline.py):**  
   Integrar todos los bloques

7. **Fitting (dsp/fitting.py):**  
   Audiogram → params conversion

---

### 3. Testing Unitario

```bash
# Run all unit tests
pytest tests/ -v --cov=dsp

# Test specific module
pytest tests/test_wdrc.py -v

# Coverage report
pytest tests/ --cov=dsp --cov-report=html
open htmlcov/index.html
```

**Target:** >80% code coverage

---

### 4. Validación Técnica

```bash
# Generate test signals
python analysis/signals.py --output data/test_signals/

# Run validation pipeline
python analysis/validate.py \
    --config configs/default_config.json \
    --test_signals data/test_signals/ \
    --output results/technical_validation/

# Review results
cat results/technical_validation/pass_fail_report.txt
```

**Expected output:**
```
═══════════════════════════════════════════════════════════
               DELFINA V2.0 VALIDATION REPORT
═══════════════════════════════════════════════════════════

Test Signal: impulse
  ✅ Peak level: -1.2 dBFS (< -0.5 dBFS)
  ✅ Clipping rate: 0.00% (< 0.1%)
  ✅ Latency: 16.2 ms (< 25 ms)
  ✅ NaN/Inf: 0%

Test Signal: speech_in_noise_0dB
  ✅ SNR improvement: +4.2 dB (> +3 dB)
  ✅ STI proxy: 0.68 (> 0.6)
  ✅ Peak level: -2.1 dBFS (< -0.5 dBFS)
  
... (más signals)

═══════════════════════════════════════════════════════════
OVERALL RESULT: ✅ PASS (8/8 tests passed)
═══════════════════════════════════════════════════════════
```

---

### 5. Simulación Real-Time

```bash
# Real-time simulation con PyAudio
python scripts/real_time_sim.py \
    --audiogram configs/audiogram_examples.json \
    --mic_input  # Usar micrófono como input
    # O:
    --file_input data/speech_samples/sample1.wav
```

**Demo interno:** Team members prueban con micrófonos/auriculares antes de pilot

---

## 📚 LECTURA OBLIGATORIA POR ROL

### Para Ingenieros DSP
1. **Leer:** v2.0_CLINICAL_ARCHITECTURE.md (completo)
2. **Leer:** v2.0_IMPLEMENTATION_VALIDATION.md secciones D (pseudocódigo) y E (validación técnica)
3. **Implementar:** Código siguiendo estructura propuesta
4. **Validar:** Metrics objetivos all PASS

### Para Audiólogos / Clinical Researchers
1. **Leer:** v2.0_CLINICAL_ARCHITECTURE.md secciones A (arquitectura) y B (justificación clínica)
2. **Leer:** v2.0_IMPLEMENTATION_VALIDATION.md sección E (plan validación clínica)
3. **Leer:** v2.0_RISKS_ROADMAP.md sección F (riesgos clínicos)
4. **Revisar:** Parámetros WDRC propuestos, ajustar si necesario basado en experiencia
5. **Diseñar:** Protocolo pilot study detallado (IRB submission)

### Para Project Managers
1. **Leer:** README_v2.md (este archivo) - completo
2. **Leer:** v2.0_RISKS_ROADMAP.md sección G (roadmap) y criterios decisión
3. **Planificar:** Timeline, budget, recursos
4. **Preparar:** Contingencia para Escenario 2 (parcial) y 3 (fracaso)

### Para Comité Ético (IRB Reviewers)
1. **Leer:** v2.0_RISKS_ROADMAP.md sección F (riesgos clínicos) - CRÍTICO
2. **Leer:** v2.0_IMPLEMENTATION_VALIDATION.md sección E (protocolo pilot)
3. **Revisar:** Consent forms, emergency protocols
4. **Verificar:** Mitigaciones safety multi-layer adecuadas

---

## ⚖️ LIMITACIONES Y DISCLAIMERS

### LO QUE v2.0 NO ES

❌ **NO es dispositivo médico certificado:**  
Sin aprobación FDA/CE/equivalente. Solo investigación.

❌ **NO reemplaza consulta profesional:**  
Usuarios deben ser evaluados por audiólogo licenciado.

❌ **NO funciona para todas las hipoacusias:**  
Solo SNHL leve-moderada (30-60 dB HL). Pérdida severa/profunda fuera de scope.

❌ **NO garantiza eficacia:**  
Resultados individuales variables. Puede no ayudar o incluso molestar.

❌ **NO está optimizado para música:**  
Enfoque: inteligibilidad habla. Música puede sonar distorsionada.

---

### LO QUE v2.0 SÍ ES

✅ **Prototipo investigación bien documentado:**  
Arquitectura, justificaciones, validación, riesgos - todo explícito.

✅ **Baseline para estudios clínicos:**  
Puede generar evidencia científica valiosa (positiva o negativa).

✅ **Plataforma experimentación algoritmos:**  
Modular, permite swap de bloques (ej. probar diferentes NR).

✅ **Educational tool:**  
Estudiantes/investigadores pueden aprender DSP audiológico aplicado.

---

## 📞 CONTACTO Y RESPONSABILIDAD

**Este proyecto es OPEN RESEARCH:**

- Código: [TBD - repository cuando exista]
- Documentación: Esta carpeta
- Issues: [TBD - issue tracker]

**Responsabilidad:**
- **Autores:** Proveen documentación y código "as-is"
- **Implementadores:** Responsables de implementación correcta
- **Clínicos:** Responsables de uso seguro con pacientes
- **Usuarios:** Deben estar en estudio aprobado con consent

**NO HAY GARANTÍAS de ningún tipo.**  
**USO BAJO EXCLUSIVO RIESGO DEL IMPLEMENTADOR CLÍNICO.**

---

## 📅 VERSION CONTROL

| Version | Fecha | Cambios |
|---------|-------|---------|
| v2.0-draft | 2026-01-13 | Documentación completa inicial |
| v2.0-reviewed | TBD | Post-review equipo clínico |
| v2.0-final | TBD | Post-IRB feedback |
| v2.0-pilot | TBD | Versión usada en pilot study |
| v2.1 | TBD | Post-pilot refinement (si go) |

---

## 🏁 LISTA DE VERIFICACIÓN PRE-PILOTO

**Antes de comenzar estudio piloto, verificar:**

### Técnico
- [ ] Código implementado 100%
- [ ] Pruebas unitarias >80% cobertura, todas pasan
- [ ] Validación técnica todas PASS (8+ señales de prueba)
- [ ] Simulación en tiempo real funcional (desktop)
- [ ] Latencia medida < 25 ms
- [ ] Pruebas de seguridad exhaustivas (1000+ horas sim)
- [ ] Sistema de respaldo disponible (si hardware falla)

### Clínico
- [ ] Aprobación CEI obtenida
- [ ] Formularios de consentimiento firmados todos participantes
- [ ] Audiólogo en equipo (onsite o on-call)
- [ ] Protocolo de emergencia definido y ensayado
- [ ] Audiogramas basales todos participantes
- [ ] Equipo calibrado (sonómetro SPL, audiómetro)
- [ ] Seguro de responsabilidad activo

### Administrativo
- [ ] Presupuesto asegurado (6-12 meses)
- [ ] Cronograma realista aprobado
- [ ] Almacenamiento de datos conforme HIPAA/RGPD
- [ ] Plan de publicación definido
- [ ] Plan B si resultados negativos

---

## 🎓 CITA SUGERIDA (Para Publicación)

```
[Your Team] (2026). "Delfina DSP v2.0: A Multi-band WDRC System 
with Audiogram-based Fitting for Hearing Aid Research." 
Pilot Study Protocol and Technical Documentation. 
[Your Institution]. https://github.com/...
```

**Si resultados publicados:**

```
[Your Team] (2027). "Clinical Evaluation of a Multi-band WDRC 
Hearing Aid Algorithm: A Pilot Study in Mild-to-Moderate 
Sensorineural Hearing Loss." 
Journal of [Audiology/Speech-Language-Hearing Research]. 
DOI: [...]
```

---

## 🔒 LICENCIA Y USO

**Documentación:** Creative Commons BY-NC-SA 4.0  
Permitido: uso académico, modificación con atribución  
Prohibido: uso comercial sin autorización

**Código (cuando exista):** [TBD - sugerencia: MIT o Apache 2.0 para research]

**Datos participantes:** Confidenciales, NO distribuir

---

## ✨ AGRADECIMIENTOS

Este diseño se inspira en décadas de investigación en audiología y DSP:

- NAL research group (NAL-NL2 fitting formula)
- Dillon, Moore, Keidser, y otros pioneros de compresión audífono
- Open-source DSP community
- Participantes en pilot studies (futuros)

**Este trabajo está dedicado a las personas con hipoacusia que merecen mejor tecnología de asistencia auditiva accesible y basada en evidencia.**

---

**FIN README MAESTRO v2.0**

**Última actualización:** 2026-01-13  
**Próxima revisión:** Post-IRB feedback  
**Status:** Pre-clinical documentation phase
