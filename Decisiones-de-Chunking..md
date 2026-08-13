# Wiki — Chunking (`chunk.py`)

Cómo `chunk.py` convierte `documents.jsonl` (1.826 documentos) en
`chunks.jsonl`, y qué limitaciones conocidas tiene el resultado. Versión del
chunker documentada: **`CHUNKER_VERSION = "1.2.0"`**.

---

## 1. En una frase

Cada documento se parte en **unidades atómicas** (oraciones para prosa, filas
para datos tabulares) y luego esas unidades se **empaquetan** en chunks de
~200 palabras (tope 250), sin partir nunca una unidad por la mitad.

---

## 2. Diseño en dos fases

| Fase | Función | Coste | Depende del tamaño de chunk |
|---|---|---|---|
| 1. Segmentar | `segmentar_documento()` | Caro (pysbd ~48 s sobre el corpus) | No |
| 2. Empaquetar | `empaquetar()` | Barato | Sí |

Se separan para poder **cachear** la fase 1 y barrer tamaños de chunk sin
re-segmentar. La caché es **versionada por `CHUNKER_VERSION`**: si se generó
con otra versión, se ignora sola (evita re-chunkear sobre segmentación vieja).

---

## 3. Tres ramas de segmentación

| Rama | Formatos | Unidad atómica | Herramienta |
|---|---|---|---|
| Prosa | pdf, json, txt | La oración | pysbd (+ `_unir_line_wraps`) |
| Registro | csv, xlsx, pbf, jpg | La línea (`campo: valor \| …`) | `splitlines()` |
| Registro grande | csv/… con >2000 filas | La línea, pero empaquetada gruesa | (ver §5) |

Una unidad que aun así supera el tope (p. ej. una celda XLSX con cientos de
títulos) pasa por una **escalera** `_partir_unidad_larga()` que la trocea de
más a menos estructural: `;` → `|` → línea → oración → se deja entera. Nunca
parte una oración real salvo que ella sola supere el tope.

---

## 4. Line-wraps del PDF (`_unir_line_wraps`)

**Problema:** el extractor conserva el salto de línea visual del PDF. pysbd,
al ver `"…51 notable\nmachine learning…"`, tomaba ese `\n` como fin de oración
y partía la oración en dos → chunks cortados a mitad de frase.

**Solución:** antes de pysbd, unir los saltos que son line-wrap. Regla
determinista:

| Contexto del `\n` | Acción | Motivo |
|---|---|---|
| Char previo NO terminador + siguiente **minúscula** | **Une** | wrap real de una oración |
| Char previo es `.!?:;…` | Respeta | fin de oración |
| Siguiente en **mayúscula o dígito** | Respeta | título, nueva oración, ítem de TOC |
| Escritura sin caja (CJK, árabe) | Respeta | no aplica el concepto de minúscula |
| `palabra-\npalabra` (guion de corte) | Une sin espacio | palabra cortada por el ancho |

Impacto medido: chunks de prosa sin cierre de oración **69,2% → 41,2%**;
documentos con la mayoría de chunks rotos **734 → 211**.

---

## 5. Catálogos masivos

Tres CSV bibliométricos de AI_Index tienen >100.000 filas. Como "un registro =
una unidad", los 26 CSV producían **92.608 chunks** (el 1,4% de los documentos
dominando el índice por masa).

| Parámetro | Valor | Motivo |
|---|---|---|
| `UMBRAL_UNIDADES_CATALOGO` | 2000 filas | Banda vacía real: 4.369 vs 1.343 filas (3,25×) |
| `OBJETIVO_PALABRAS_CATALOGO` | 1800 palabras | Lejos del techo de BGE-M3 (8.192 tokens) |

Efecto: los 26 CSV bajan a **~8.750 chunks**, sin cortar jamás una fila. Estos
chunks superan las 250 palabras de salida (§9.2.1); **D los subdivide al
responder** con `subdividir_para_salida()` (corta por fila, comparten
`chunk_id`).

---

## 6. Esquema de identificadores

| Campo | Valor | Nota |
|---|---|---|
| `doc_id` | Columna `DOC_ID` del índice oficial (ADL) | No se hashea |
| `chunk_id` | `{doc_id}_c{posicion:03d}` | Calza con el ejemplo del spec §9.3.1 |

El `chunk_id` **NO** es el ID interno de FAISS. El mapeo 1:1 FAISS↔`metadata`
lo garantiza D escribiendo `metadata.jsonl` en el orden de inserción de
vectores, no el contenido del `chunk_id`.

---

## 7. Limitaciones conocidas

Ninguna de estas es un bug de partición (el empaquetador nunca corta una
unidad). Son residuos de la **capa de extracción** que sobreviven en el texto,
o límites deliberados de la heurística. Se documentan para calibrar
expectativas y para el informe técnico.

| Limitación | Ejemplo | Origen | ¿Corregible en chunking? |
|---|---|---|---|
| **Wraps de palabra en mayúscula** | "…member Jack" \| "Clark, foundation…" | pysbd parte en el `\n` y `_unir_line_wraps` no une (siguiente en mayúscula) | Sí, pero con riesgo: unir mayúsculas re-rompe títulos/TOC. Trade-off deliberado |
| **Marcadores de sección a media página** | "…access. **1.3 Frontier AI Research Chapter 1: Research and Development**" | Running header en el centro de la página; el detector de boilerplate solo mira ventana de cabecera/pie | No — es extracción (re-ingesta) |
| **Números de figura / datos de gráfica** | "…by country, 2022", "0 5 10 15 20 25 30 35", "0.05, Clinical trial" | Ejes, leyendas y pies de figura extraídos como texto corrido | No — es extracción |
| **Superíndices de nota al pie** | "…institutions.5", "…exponentially.6" | El dígito de la nota queda pegado tras el punto | Cosmético; la oración está completa |
| **`num_words` en CJK** | Chino/japonés/coreano | `split()` no cuenta "palabras" en escrituras sin espacios | Pendiente: otra unidad de medida |
| **`num_tokens` estimado** | Todos | palabras × 1.9; falta el tokenizador real de BGE-M3 | Recalcular al elegir encoder |

### Sobre el impacto en recuperación
- Las gráficas/datos y las notas al pie **no engañan** a la recuperación: un
  chunk que termina en "0 5 10 15 20 25" simplemente no matchea consultas. El
  daño es dilución (cuando comparten chunk con prosa real), no ruido activo.
- Los marcadores de sección a media página **sí** corrompen oraciones reales;
  es el residuo de extracción de mayor prioridad si se hace otra pasada.
- Los wraps de mayúscula parten nombres propios entre chunks; son de frecuencia
  baja pero afectan consultas por entidad ("Jack Clark").

---

## 8. Cómo correrlo

```powershell
# Chunkear
python chunk.py data/documents.jsonl chunks.jsonl --reporte reporte.json

# Medir calidad de corte (antes/después)
python scripts/medir_terminadores.py chunks.jsonl --comparar data/base_terminadores.json

# Clasificar el residual sin terminador
python scripts/clasificar_residual.py chunks.jsonl
```

Cambiar `chunk.py` de forma que altere la segmentación exige **subir
`CHUNKER_VERSION`** (invalida la caché) pero **no** re-ingestar: el chunking
parte de `documents.jsonl`, que no cambia.
