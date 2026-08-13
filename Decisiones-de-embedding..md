# Fase de Embeddings — Decisiones (CATSNebula, CODEFEST Ad Astra 2026)

Persona C. Continúa `handoff_sesion_chunking.md`. Entrada: `chunks.jsonl`
(~86.046 chunks, `CHUNKER_VERSION 1.2.0`). Salida:
`entrega/base_vectorial/encoder_bge-m3/`.

---

## 1. Encoder — `BAAI/bge-m3`, modo dense

| | |
|---|---|
| Modelo | `BAAI/bge-m3`, revisión fija `5617a9f61b028005a4858fdac845db406aefb181` |
| Licencia | MIT |
| Dimensión | 1024 |
| Contexto | 8192 tokens |
| Base | XLM-RoBERTa |

**Por qué:** el corpus tiene **15 idiomas** detectados, no solo es/en/pt —
descarta encoders afinados a 3 idiomas. BGE-M3 lidera en benchmarks
multilingües (MIRACL, MKQA). Contexto de 8192 elimina el riesgo de truncar
chunks, confirmado sobre el corpus completo: **0 chunks superan 8192
tokens** (medido con el tokenizador real, no la estimación).

**Descartado:** `multilingual-e5-large` como encoder único (más barato en
CPU, pero contradice la decisión ya fijada de BGE-M3 sin medirlo en dev
set primero). Sigue como candidato a **segundo encoder** si el dev set
muestra que uno solo no alcanza — la carpeta soporta
`encoder_<nombre2>/` sin fricción, no se construye hoy sin justificación
medida.

**Sin prefijos `query:`/`passage:`** — BGE-M3 dense es simétrico. (Si se
suma e5 como segundo encoder, ese sí los necesita.)

---

## 2. Índice — `IndexFlatIP`, vectores L2-normalizados (= coseno)

**Por qué no IVF/HNSW:** a 86k vectores × 1024-dim (~344 MB en RAM), la
búsqueda exacta es sub-segundo en CPU — justo donde evalúan los
organizadores (confirmado por Q&A: no reconstruyen el índice, cargan
`index.faiss` + `metadata.jsonl` tal cual y corren `generador.py` sobre
las 50 consultas oficiales). IVF/HNSW no aportan nada a este tamaño y
**introducen no-determinismo** (orden de inserción, semillas de
clustering, threads) — eso es criterio de eliminación en esta competencia,
no un detalle de rendimiento.

---

## 3. Dónde importa el determinismo (y dónde no)

Hay dos determinismos distintos, no confundirlos:

- **El de la corrida de indexación (esta fase):** importa solo para uso
  interno del equipo — poder reproducir la corrida si hay que rehacerla.
  Correr en GPU (ver §5) hace que los vectores no sean bit-idénticos a una
  corrida en CPU, y **eso está bien** — no es lo que se evalúa.
- **El de `generador.py` en tiempo de evaluación:** esto sí lo revisan los
  organizadores. Corre en CPU, encodea las 50 consultas oficiales, busca
  contra el índice ya construido y agrega resultados. Tiene que ser
  determinista ahí — semilla fija, sin fp16, sin mixed precision.

Por eso el manifiesto de la corrida registra dispositivo y versiones (para
reproducibilidad interna), pero no se sacrificó velocidad de indexación
por un determinismo que no se evalúa en esa etapa.

---

## 4. Infraestructura — Kaggle GPU, no CPU local

**Medido:** CPU local (Ryzen 5600G, sin CUDA) → 6,9 s/chunk → **~164h**
para el corpus completo. No es config, es el techo real de la máquina
(~100 GFLOPS efectivos para XLM-R-large).

**Decisión:** GPU gratuita en la nube (Kaggle, cuota de 30h/semana, sin
tarjeta de crédito). Notebook que clona el repo, sube `chunks.jsonl` como
dataset, corre `encode_index.py` + `verificar_indice.py`, y baja
`index.faiss` + `metadata.jsonl`.

**Fricciones encontradas y resueltas en el camino** (documentadas porque
se van a repetir si alguien más corre el notebook):

| Problema | Causa | Fix |
|---|---|---|
| `AssertionError: no hay dataset con chunks.jsonl` | Kaggle anida el dataset bajo `/kaggle/input/datasets/<usuario>/<nombre>/`, no `/kaggle/input/<nombre>/` directo | `glob('*/chunks.jsonl')` → `rglob('chunks.jsonl')` (no depende de la profundidad) |
| `CUDA error: no kernel image is available for execution on the device` | La P100 (arquitectura `sm_60`) ya no está soportada por el build de PyTorch de la imagen actual de Kaggle (soporta `sm_70`+) | Cambiar acelerador de sesión de P100 a **T4** (`sm_75`) |
| Reproducibilidad del proceso largo | "Run All" en sesión interactiva no sobrevive desconexión de pestaña/inactividad | **"Save & Run All (Commit)"** — corre headless en infraestructura de Kaggle, independiente del navegador. Verificar que el checkbox **"Run with GPU"** esté marcado en ese diálogo — no hereda automáticamente el accelerator de la sesión interactiva |

**Comportamiento observado durante la corrida completa:** el ritmo
reportado (`ms/chunk`) es un promedio acumulado desde el inicio, así que
reacciona lento a cambios. Hubo un tramo (~chunks 9.600–24.800) donde la
tasa **instantánea** subió ~11× (de ~90-150 ms/chunk a ~1.650 ms/chunk,
estable) — coincide con la zona de **catálogo masivo**: chunks
empaquetados a ~1.800 palabras cuestan más por la complejidad cuadrática
de atención en secuencias más largas. Volvió a rango normal después. Para
diagnosticar esto en vivo hay que calcular la tasa instantánea entre
checkpoints, no leer el acumulado — el acumulado tarda miles de chunks en
reflejar una recuperación real.

---

## 5. Correcciones al brief original — todas medidas antes de aplicar

| Decisión del brief | Lo que se encontró | Ajuste |
|---|---|---|
| Ordenar por `chunk_id` (string) para el mapeo 1:1 | `"_c1000"` < `"_c999"` lexicográficamente — documentos con >999 chunks (catálogos masivos) quedan mal intercalados | Ordenar por tupla `(doc_id, posicion)`, no por el string. Test de regresión cubre este caso exacto |
| `num_tokens` recalculado con tokenizador real | Solo hace falta el tokenizador, no el forward pass completo del encoder — corrió en 30s sobre los 86.046 chunks, no una muestra | Se hizo sobre el corpus completo desde el inicio. Ratio real/estimado (vs. la vieja estimación ×1,9 palabras) p50 = 0,82 — mismo orden de magnitud, sin bug, la estimación tiraba alto |
| Verificación del mapeo 1:1 | Un índice deliberadamente desalineado (rotando una línea de `metadata.jsonl`) seguía dando **8/8 correcto en auto-búsqueda** — el chequeo "obvio" no detecta el bug | El verificador re-encodea una muestra en un proceso nuevo y compara coseno contra el vector almacenado — eso sí baja a 0,34 con el índice roto. Es el único chequeo que detecta desalineamiento |

---

## 6. Diferido a A/B en dev set (no implementado por defecto)

- **Prepend de header** (título + fenómeno) antes de encodear: flag
  `--con-contexto`, apagado por defecto. Si se activa, encodea
  `contexto + fenómeno + texto` pero **`metadata.jsonl` guarda `texto`
  limpio**, sin el header — el manifiesto registra si estuvo activo para
  que el A/B quede trazable.
- **Segundo encoder + fusión RRF:** no se construye sin medir primero que
  uno solo no alcanza.

---

## 7. Hallazgos de extracción relacionados (batch separado, no bloquea esta fase)

Durante la validación de esta fase se encontraron / confirmaron issues de
la capa de extracción — **no de embeddings**, documentados aparte en
`informe_fixes_extraccion.md`:

- **`F3-CEOBS-030`:** no es un offset simple de +3 en 16 chunks como se
  creyó inicialmente — son **129 párrafos (24% del documento)** con al
  menos dos offsets de cmap distintos según la fuente del run, y el texto
  recuperado pierde además las fronteras de palabra
  (`"ListofAcronymsandAbbreviations"`). Son dos bugs superpuestos, no uno.
  **Decisión: excluir esos fragmentos** (marcar `text: ""`), no intentar
  reconstruir — el costo de arreglar ambas capas para un solo documento no
  se justifica.
- **RTL árabe invertido** en `F2-UNOOSA-013/025`: PyMuPDF emite los runs
  de texto árabe en orden invertido. Es el **26% del residual de
  "corte_real"** en la muestra medida — más impacto que los dos ítems que
  sí estaban en el brief original de extracción. No se tocó (fuera de
  encargo, necesita su propia medición) pero queda como el ítem de mayor
  prioridad si se abre otra ronda de extracción.
- Sospechas descartadas por medición: homoglifos en los 5 docs `lang=ru`
  (son ruso auténtico, 98-99,6% cirílico — la sospecha real vive en 18
  documentos *latinos* con homoglifos sueltos, ya evaluados y descartados
  antes por costo/beneficio) y 3 de 34 etiquetas `lang` mixtas que resultan
  ser texto tabular mal detectado (impacto bajo: `lang` solo elige
  segmentador de pysbd, no llega al encoder).

---

## 8. Estado al momento de escribir esto

Corrida completa en curso en Kaggle (GPU T4, modo commit/headless).
Proyección tras estabilizarse post-catálogo-masivo: **~5,9h totales**,
dentro del límite de sesión de 9h. Pendiente confirmar si
`encode_index.py` hace checkpointing incremental a disco (relevante para
saber si un corte de sesión es recuperable con `--reanudar` o si perdería
la corrida completa).
