# Fase D — Recuperación y `generador.py`: decisiones para el informe técnico

Página de wiki de CATSNebula. Documenta las decisiones tomadas en la sesión de
recuperación (Persona D) para que sirvan de insumo directo al `informe_tecnico.pdf`.
Todo lo de abajo está implementado y verificado; no es propuesta, es lo que se
entrega.

**Estado:** `resultados.jsonl` generado, válido y reproducible. Riesgo de
eliminación por pipeline: retirado. Pendiente obligatorio: informe técnico
(en curso, A). Pendiente opcional: reranker (mañana), dev set (descartado por
tiempo).

---

## 1. Encoder de consultas — confirmado contra `encode_index.py`

`generador.py` encodea las 50 consultas por el **mismo camino exacto** con que
se construyó el índice (verificado leyendo `encode_index.py`, no asumido):

| Parámetro | Valor | Por qué importa |
|---|---|---|
| Librería | `sentence-transformers` (`SentenceTransformer`) | FlagEmbedding daría otro pooling → otro espacio. Se confirmó por el `pip install` del notebook y el código. |
| Modelo | `BAAI/bge-m3`, dense | MIT, 1024-dim, contexto 8192. Multilingüe (15 idiomas en el corpus, no 3). |
| Revisión | `5617a9f61b028005a4858fdac845db406aefb181` | El nombre no basta: HF puede mover `main`. |
| Normalización | `normalize_embeddings=True` (L2) | Coseno = producto interno bajo `IndexFlatIP`. |
| Precisión | fp32 puro (sin fp16/bf16/TF32) | fp16 da resultados distintos CPU vs GPU. |
| `max_seq_length` | 8192 (explícito) | Sin fijarlo, los chunks largos de catálogo (~3.400 tokens) se truncarían distinto. |
| Prefijos | **Ninguno** (`query:`/`passage:`) | BGE-M3 dense es simétrico; query y passage se encodean igual. (Un futuro e5 SÍ los necesitaría.) |

---

## 2. Índice y métrica

`IndexFlatIP` sobre vectores L2-normalizados = **coseno exacto, determinista**.
Búsqueda exacta (no aproximada): con ~84k × 1024 el índice pesa ~345 MB y la
búsqueda es sub-segundo en CPU, que es donde evalúan. IVF/HNSW no aportan a este
tamaño e **introducen no-determinismo** (orden de inserción, semillas de
clustering) — criterio de eliminación. Mapeo 1:1 `id interno FAISS ↔ línea de
metadata.jsonl` garantizado por construir vector y metadato en el mismo bucle,
en orden `(doc_id, posicion)`.

---

## 3. Agregación fragmento → documento (F1@3) — `max`

La relevancia de un documento se agrega desde sus fragmentos. Se eligió
**max-pooling**: el documento puntúa por su **mejor** fragmento.

Justificación (por mecanismo, no por medición — no hubo dev set):

- El corpus tiene **asimetría brutal de chunks por documento** (hay documentos
  con miles de chunks). `sum` premiaría el **tamaño**, no la relevancia: un
  documento largo acumula puntaje solo por tener muchos fragmentos, aunque
  ninguno sea agudo.
- `mean` es el error opuesto: **diluiría** un fragmento perfecto entre miles de
  mediocres, castigando a los documentos largos.
- `max` es inmune al número de chunks. Lo único que "regala" frente a `sum` es
  la corroboración (un doc con muchos fragmentos relevantes no puntúa más que
  uno con un solo acierto), pero ese beneficio queda enterrado bajo el sesgo de
  longitud dada esta distribución.

Es una perilla (`AGREGACION` en `generador.py`, valores `max`/`sum`/`mean`).
**Sin dev set no se puede medir el óptimo**; `max` se deja como default mejor
razonado y defendible.

---

## 4. Construcción de fragmentos (NDCG@10) y regla de 250 palabras

- Se devuelven **exactamente 10 fragmentos**, uno por chunk recuperado, en orden
  de similitud.
- **Regla de 250 palabras (§9.2.1):** todo fragmento de salida pasa por un
  subdividor que garantiza ≤ 250 palabras. Se aplica **defensivamente a todo
  fragmento**, no solo a los marcados `catalogo_masivo` (un chunk normal también
  podría excederse).
- El subdividor respeta fronteras de más a menos lingüísticas: fin de oración →
  salto de línea → `;` / `|` → barra de registro con espacios → patrón de
  catálogo CSV `)/Palabra` → (último recurso) corte por palabra. El corte por
  palabra solo cae sobre blobs de registros que no tienen ninguna oración.
- Si un chunk se subdivide, los sub-fragmentos **conservan el `chunk_id`
  original** (trazabilidad, no emparejamiento — §9.2.1). El baseline toma la
  primera pieza ≤ 250; elegir la "mejor" sub-pieza es tuning que requiere dev set.
- **Sin dependencias externas nuevas:** el subdividor está inline en
  `generador.py`. No se importa `chunk.py` para no arrastrar pysbd (ni sus
  transitivas) al runtime del organizador → menos superficie para
  "dependencia externa fallida".

---

## 5. Deduplicación por `doc_id`

Los 3 documentos de salida se agrupan por `doc_id` (dedup natural). El
emparejamiento oficial de documento es por **`doc_id` de ADL** (confirmado en
Q&A; el §10.2.1 que decía `fuente` era error de versionamiento). Hay contenido
idéntico bajo distinto `fuente`; colapsarlo por texto es un refinamiento que
también requeriría dev set, no se hizo.

---

## 6. Fuente de las 50 consultas — `consultas.jsonl`

El Q&A no especifica qué archivo de consultas alimenta `generador.py`, así que
se **shippea el propio** `consultas.jsonl` (50 líneas, parseadas del extracto
oficial `Extracto_Preguntas_50_v2.pdf`, `query_id` + `texto`). Como es el
contenido oficial q001–q050, aunque el organizador metiera su propio archivo el
resultado sería el mismo. `generador.py` acepta `--consultas` como override y es
tolerante a un par de formatos (jsonl / txt) por robustez.

---

## 7. Modelo shippeado (offline) y reproducibilidad

Los pesos de `BAAI/bge-m3` se incluyen en `entrega/modelos/bge-m3/`.
`generador.py` carga de esa carpeta si existe; **no descarga de HuggingFace**.
Esto cumple "cargar localmente sin dependencias externas fallidas" y hace la
corrida reproducible aunque el organizador no tenga internet. (Fallback a HF si
la carpeta faltara, así funciona en ambos escenarios.)

**Nota de verificación:** confirmar la carga offline apagando internet
(`$env:HF_HUB_OFFLINE=1`) y re-corriendo el verificador — que la carpeta exista
no prueba que `generador.py` la use en vez de la caché de HF.

---

## 8. Verificación: control negativo del encoding — material fuerte para el informe

`verificar_generador.py` re-encodea el `texto` de N chunks reales, los busca en
el índice y exige que cada uno se encuentre a sí mismo con **coseno ≈ 1.0**.

Por qué es el chequeo correcto y no uno ingenuo: la auto-búsqueda "obvia" da
30/30 correcto **incluso con la metadata desalineada** — no detecta el problema.
Solo el **re-encodeo comparativo** lo caza: si el pooling/normalización de
`generador.py` no coincidiera con el de indexación, el coseno se desplomaría
(1.000 → ~0.34). Es el mismo principio que ya cazó un desalineamiento en la fase
de embeddings.

**Resultado en la corrida real:** 30/30 chunks, peor coseno **1.0000**, 0 fallos
→ query y corpus caen en el mismo espacio; el pipeline de recuperación es
confiable. *(Buen ejemplo para el informe de "verificar con control negativo, no
con el chequeo que siempre pasa".)*

---

## 9. Determinismo (checklist de `generador.py`)

- Corre en CPU, Python ≥ 3.9.5, **usa** el índice entregado (no lo reconstruye).
- `resultados.jsonl` autovalidado: exactamente 50 líneas, 3 docs + 10 fragmentos,
  llaves del esquema al pie de la letra, ningún fragmento > 250 palabras.
- Sin aleatoriedad; fp32; TF32 desactivado; `torch.manual_seed(0)`.
- Desempates de ranking deterministas (score desc, luego id/`doc_id` asc).
- **UTF-8 explícito en todo `open()`** (reproducibilidad Windows → Linux).

---

## 10. Limitaciones conocidas relevantes a la salida (para el informe)

- **Fragmentos con oraciones incompletas.** §3.3 pide completitud lingüística;
  el corpus tiene ≈26% de chunks de prosa sin terminador y 112 PDF con
  encabezados truncados (limitación heredada del chunking, medida en handoff §7).
  Minimizada (docs con >50% chunks rotos: 70% → 7%), pero no cero, e
  **inarreglable ahora sin re-indexar**. No causa rechazo (§9.3.2 no revisa
  completitud); costo marginal en NDCG.
- **Corte duro en blobs de catálogo.** Los ~8.750 chunks `catalogo_masivo` son
  registros sin oraciones; al subdividir a ≤250, el corte cae en frontera de
  registro o, en el peor caso, por palabra. No hay oración que cortar.
- **Sin dev set.** `AGREGACION`, el reranker y un eventual híbrido BM25 **no se
  pueden medir**; las decisiones son por mecanismo, no por métrica. Decisión
  consciente por restricción de tiempo (equipo de 2, sin horas para juicio
  manual de relevancia).

---

## Archivos de esta fase

`generador.py` (baseline denso, autovalidante) · `verificar_generador.py`
(control negativo de encoding) · `consultas.jsonl` (50 consultas oficiales) ·
`entrega/modelos/bge-m3/` (pesos shippeados).
