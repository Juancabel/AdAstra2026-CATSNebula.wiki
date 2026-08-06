# Ingesta de Datos (B) — Decisiones de diseño

**Alcance:** JSON, XLSX, imágenes y PBF.
**Estado:** terminado. 988 documentos en `data/documents_data.jsonl`.
**Para:** consulta del equipo. Al final se indica qué partes sí van al informe técnico.

---

## 1. Resultado

| Formato | Documentos | Notas |
|---|---:|---|
| JSON | 955 | 5 esquemas distintos, mapeo explícito por institución |
| PBF | 27 | de 73 tiles; 88.2% de redundancia entre zooms eliminada |
| XLSX | 4 | los otros 3 son metadata del reto, no corpus |
| Imagen | 2 | de 9; el resto son fotos sin texto |
| **Total** | **988** | archivo íntegro, 6.64 MB |

Todo lo no indexado está registrado en `data/fallos_ingesta_data.jsonl` con su motivo.

---

## 2. Identidad de documentos

### `doc_id` = hash del contenido, no de los bytes

```python
doc_id = sha1(normalize_text(texto_extraido))[:12]
```

**Por qué no hashear los bytes del archivo:** los formatos de Office son
contenedores ZIP con metadata embebida (marcas de tiempo, versión de la app).
Descargar el mismo archivo de SharePoint dos veces, o abrirlo y guardarlo sin
cambiar nada, produce bytes distintos para contenido idéntico. Cada integrante
tendría IDs diferentes para el mismo documento.

**Por qué no un contador (`DOC-001`, `DOC-002`):** dependería del orden en que
el sistema de archivos devuelva los archivos. Una re-ejecución en otra máquina
reordena todo y los IDs quedan apuntando a documentos distintos, mientras el
índice FAISS conserva los antiguos. Nada falla en voz alta: simplemente se
devuelve el texto equivocado.

**Efecto secundario útil:** dos archivos con contenido idéntico reciben el mismo
`doc_id` automáticamente. Así se detectó la duplicación entre niveles de zoom de
los tiles PBF sin escribir una sola línea de lógica geográfica.

### Extracción vacía = error, no documento vacío

`compute_doc_id("")` lanza `ValueError`. Es intencional: si se permitiera,
**todos** los documentos con extracción fallida compartirían el mismo hash y se
sobrescribirían entre sí en `metadata.jsonl`.

---

## 3. Normalización de texto (`NORMALIZER_VERSION 1.1.0`)

### Qué hace

Una sola pasada por categoría Unicode:

| Categoría | Acción | Qué cubre |
|---|---|---|
| NFC | unifica | `á` precompuesta vs `a` + tilde combinante |
| `Zl` / `Zp` | → `\n` | **U+2028, U+2029** |
| `Cf` | eliminar | BOM, zero-width, soft hyphen, marcas direccionales |
| `Zs` | → espacio | `\xa0` y todos los espacios tipográficos |
| `Cc` | eliminar | controles, salvo `\n` y `\t` |

Después: colapsa espacios repetidos, quita los del final de línea, y reduce
3+ saltos a exactamente 2.

### El bug que motivó la versión 1.1.0

`json.dumps()` escapa `\n` y `\r`, pero **no** escapa U+2028 ni U+2029. Esos
caracteres sobrevivían al JSONL, y cualquier herramienta que parta el archivo
por líneas veía tres líneas donde habíamos escrito un solo objeto. VS Code lo
reportaba como *"unusual line terminators"*.

Se detectó a tiempo, antes de construir el índice.

### Lo que NO hace, a propósito

- **No convierte saltos de línea en espacios.** La estructura de párrafos se
  conserva porque C la usa como señal de frontera de chunk.
- **No toca comillas curvas ni guiones largos** (`'` `"` `—`). Son tipografía
  legítima del scraping web. La Tabla 1 pide *texto original sin modificaciones*
  y el emparejamiento del NDCG@10 es sobre contenido textual: cuanto menos nos
  alejemos del original, mejor.

### Regla crítica

Si alguien modifica `normalize_text()`, **todos los `doc_id` del corpus
cambian** y hay que reconstruir el índice FAISS y `metadata.jsonl` completos.

`tests/test_identity.py::test_vectores_congelados` compara contra hashes fijos
y falla ruidosamente si eso ocurre. Después del Día 3, tocar ese archivo
requiere acuerdo de los cuatro y subir `NORMALIZER_VERSION`.

---

## 4. JSON — mapeo de campos por institución

**964 archivos, 5 esquemas distintos.** Un extractor genérico habría producido
basura silenciosa en la mayoría.

### Familia A — artículo web (≈493 archivos)

`Atlantic_Council`, `CSIS_Aerospace`, `SWF_Counterspace`, `INPE`, `SIPRI`,
`CEOBS`, `ESA_Space_Debris`.

```python
texto = title + body_paragraphs[]
extra = url, date
```

**Trampa 1: `body_text` y `body_paragraphs` son el mismo contenido.**
`body_text` es la concatenación de `body_paragraphs`. Usar ambos duplicaba el
texto de cada documento: el doble de chunks, todos redundantes, compitiendo
entre sí en el top-10. Se usa **solo `body_paragraphs`**, que además conserva la
frontera de párrafo.

**Trampa 2: `tags` y `topics` son la taxonomía del sitio, no del artículo.**
Atlantic Council trae **138 tags en cada artículo**; SIPRI trae 19 topics. No
describen el contenido. Meterlos al texto indexado es ruido de palabras clave
que degrada el embedding. Se excluyen.

**Trampa 3: `excerpt` suele ser una copia de `body_paragraphs[0]`.** Se excluye.

### Familia B — casos especiales

**`Alertas_Tempranas` (363 archivos, el grupo más grande del corpus)**

Los 363 traen `title: "Mapa"` y `body_paragraphs` con solo nombres de grupos
armados. El contenido real vive en `alerta_meta`:

```python
texto = alerta_meta.tipo + alerta_meta.municipios
      + alerta_meta.tema_clave + body_paragraphs[]
```

Además se compone un título sintético: `"Alerta 001-17 — Cartagena de Indias
(Bolívar)"`, mucho más útil que `"Mapa"` para el experimento de prefijo de
título del Día 5.

**Este es el mejor argumento a favor del mapeo por institución:** un extractor
genérico habría generado 363 documentos indistinguibles y sin valor, y no nos
habríamos enterado hasta el Día 5.

**`CEEEP` (82 archivos)** — revista académica sin cuerpo: `title + abstract`.

**`CENIA` (15 archivos)** — estructura de página web:
`title + sections[].heading + sections[].paragraphs[] + lists[]`.
Se descartan `links` e `images`: son navegación, no contenido.

### Familia C — catálogos de scraping

Manifiestos del proceso de descarga (`*_catalog.json`, `*_registro.json`,
`tiles-index.json`). Se extrae todo **salvo** los campos de ruido conocidos:
URLs, tamaños, timestamps, hashes, códigos internos.

**Se usa lista negra, no blanca.** Al principio era lista blanca y descartaba
contenido real: `SWF_report-data.json` usa una estructura `seccion/campo/valor`
que contiene el título y los hallazgos del informe Counterspace 2026, y quedaba
vacío. En caso de duda, se indexa.

### Red de seguridad

Si el mapeo de una institución no produce texto, se intenta extracción genérica
por lista negra antes de darlo por perdido. Cubre archivos con esquema desviado
dentro de una misma fuente — recordar que el reconocimiento solo muestreó dos
archivos por institución.

---

## 5. XLSX

Una fila = una unidad, serializada como `columna: valor | columna: valor`, con
el **nombre de la hoja como contexto**. El nombre de hoja es información
semántica real (`"Private investment"` vs `"Publications by country"`).

**Trampas resueltas:**

- `openpyxl` devuelve enteros como float: `Author ID: 2104401652.0`. En texto
  indexado eso es peor que el entero. Se formatea a `2104401652`.
- Las fechas de Excel se formatean a ISO (`2025-10-01`), no al `repr` de Python.
- En `read_only=True`, `ws.max_row` puede devolver `None`. Se itera
  directamente en vez de confiar en las dimensiones.

---

## 6. Imágenes (OCR)

`pytesseract` con `lang="spa+eng+por"`. De 9 imágenes, solo 2 tienen texto útil:
las demás son fotos de personas y una imagen de NASA.

**Principio: es mejor no indexar que indexar ruido.** El OCR sobre una foto
produce cadenas como `"O0O l1l"` que entran al índice, se vectorizan, y compiten
por posiciones en el top-10 contra texto real.

Tesseract es dependencia **del sistema**, no de `requirements.txt`. Solo hace
falta para la ingesta; `generador.py` nunca toca una imagen, así que no afecta
al criterio de reproducibilidad.

---

## 7. PBF (Mapbox Vector Tiles)

### El problema

73 tiles con **11.906 features**, de los cuales solo **1.409 son únicos**:
**88.2% de redundancia**. El mismo municipio aparece hasta 26 veces en distintos
niveles de zoom.

Sin deduplicar, una consulta sobre presencia de grupos armados en un municipio
recuperaría 26 fragmentos casi idénticos que llenarían los 10 slots del top-10
con la misma información.

### La solución: dos decisiones separadas

Mezclarlas en un solo criterio concentraba los 1.409 features en **3 documentos
gigantes**, lo cual era peor que el problema original: un documento con cientos
de municipios tiene un embedding sin significado concreto y rankea alto para
cualquier consulta territorial.

| Decisión | Criterio | Por qué |
|---|---|---|
| **Dónde** se indexa el feature | tile de zoom **más alto** | zoom alto = área pequeña = documento coherente |
| **Qué atributos** se usan | la versión **más rica** encontrada | la riqueza varía entre tiles: unos traen `au_popup_window_*` (texto ya redactado) y otros no |

Resultado: 27 documentos, mediana de 13 features cada uno. Todos los 1.409
features quedaron en zoom 6, lo que confirma que los zooms 3, 4 y 5 eran
íntegramente vistas agregadas.

### Verificación previa obligatoria

Antes de deduplicar, `dedup_pbf.py` comprueba que un mismo `fid` describa
siempre el mismo municipio. Si `fid` fuera un contador por tile, deduplicar por
él fusionaría entidades distintas y corrompería el corpus en silencio.
Los 1.409 `fid` resultaron consistentes.

### Serialización

Se priorizan los campos `au_popup_window_es/pt/en`: son texto ya redactado para
lectura humana y recuperan mucho mejor que `b_ADM2_PT: Cocos | au_area km:
1234.5`. Se descartan geometría y códigos internos (`fid`, `b_ADM1_PCODE`...).

---

## 8. Umbrales de descarte por formato

```python
MIN_PALABRAS_POR_FORMATO = {
    "imagen": 20,   # el OCR de una foto produce ruido real
    "pbf": 8,       # un tile con 2 atributos no aporta nada
    "json": 0,      # un artículo corto SIGUE SIENDO un documento legítimo
    "xlsx": 0,
}
```

**Por qué no un umbral único.** Al principio eran 20 para todo, y estaba
descartando documentos legítimos: un artículo de CSIS sobre el coste de la
Space Force, una noticia de INPE, ocho newsletters de SWF y un dataset del
AI Index.

**Descartar un documento significa que nunca se podrá recuperar.** Si el ground
truth lo referencia, es pérdida directa de F1@3. El umbral solo se aplica donde
el ruido es real.

---

## 9. Archivos excluidos deliberadamente

| Archivo | Motivo |
|---|---|
| `Indice_Datos_Codefest.xlsx` | Manifiesto del corpus, no contenido. Se usa como referencia. |
| `FASE ORDENADA CODEFEST.xlsx` | **Parece ground truth incluido por error.** Consultar a los organizadores. |
| `~$*.xlsx` | Archivos de bloqueo de Excel |
| `.DS_Store`, `Thumbs.db` | Basura del sistema operativo (exclusión silenciosa) |

Indexar los dos primeros permitiría que una consulta recupere el índice del
corpus en vez de una respuesta.

---

## 10. Hallazgos que afectan a otros

### Para C — elección de encoder

**El corpus tiene más de tres idiomas.** Hay un documento completo en chino
(`SWF_5-handbook-for-new-actors-in-space-chinese.json`) y rastros de japonés.
Un encoder que solo cubra es/en/pt dejaría esos documentos mal representados.
BGE-M3 y `multilingual-e5-large` (ambos XLM-RoBERTa) sí los cubren.

Consecuencia adicional: la detección de idioma del Día 2 **no puede asumir tres
valores**. Nada de `assert lang in ("es","en","pt")`.

### Para D — deduplicación en el top-3

Quedan 3 grupos de documentos con contenido idéntico bajo `fuente` distinta:

- **CEOBS ×9** — el scraper capturó nueve veces la página de listados
- **SWF ×2** — Shenlong *es* la nave reutilizable china: dos URLs del mismo documento

**Se indexan todos** (para no perder cobertura de `fuente`, que es la clave de
emparejamiento del §10.2.1), pero hay que **deduplicar por `doc_id` al construir
el top-3**, o dos de los tres slots se gastan en lo mismo.

```python
vistos = set()
docs_finales = []
for doc_id, puntuacion in ranking_documentos:
    if doc_id in vistos:
        continue
    vistos.add(doc_id)
    docs_finales.append(doc_id)
    if len(docs_finales) == 3:
        break
```

### Para A — versión del normalizador

Su `identity.py` debe estar en **1.1.0**. Verificación:

```bash
python -c "import sys; sys.path.insert(0,'src'); import identity; print(identity.NORMALIZER_VERSION)"
```

Si corrió con 1.0.0, `migrar_doc_ids.py` recalcula los `doc_id` desde su JSONL
sin necesidad de reingerir — pero primero escanea el corpus buscando
U+2028/U+2029, porque para esos archivos concretos la migración no es
equivalente (la 1.0.0 los convertía en espacio, la 1.1.0 en salto de línea).

---

## 11. Herramientas de verificación

| Script | Qué hace |
|---|---|
| `inventory_corpus.py` | Inventario por formato y fenómeno, detecta patrones (tiles, paginación) |
| `inspect_data_formats.py` | Reconocimiento de esquemas antes de escribir extractores |
| `validate_jsonl.py` | Integridad del JSONL: separadores Unicode, campos, duplicados, homoglifos |
| `inspect_duplicados.py` | Agrupa los `doc_id` repetidos con su texto y rutas |
| `detectar_mojibake.py` | Busca codificación corrompida (`UNIÂ¢N` por `UNIÓN`) |
| `ver_contexto_unicode.py` | Muestra caracteres raros con su frase alrededor |
| `dedup_pbf.py` | Verifica consistencia de `fid` y calcula la asignación de features |
| `migrar_doc_ids.py` | Migra un JSONL de 1.0.0 a 1.1.0 sin reingerir |
| `merge_documents.py` | Fusiona A + B, detecta colisiones de `fuente` |

Correr `validate_jsonl.py` después de cada ingesta.

---

## 12. Estado de la codificación

- **Separadores de línea Unicode:** cero. Resuelto en 1.1.0.
- **Mojibake:** 1 palabra en 988 documentos (`UNIÂ¢N` por `UNIÓN` en una lista
  de veredas de una alerta). Se deja: reingerir 988 documentos por una palabra
  no compensa, y la alerta sigue siendo recuperable por su `tema_clave`.
- **Homoglifos:** 1 (`С` cirílica en el título de una cita). Se deja, mismo motivo.
- **Caracteres "ambiguos" que marca VS Code:** comillas curvas, guiones largos,
  ordinales, símbolos de moneda, letras griegas de notación química. Todo
  legítimo. Se puede silenciar el aviso con
  `"editor.unicodeHighlight.ambiguousCharacters": false`.

---

## 13. Qué de esto sí va al informe técnico

La mayor parte de este documento es interno. Pero la §2 del spec pide describir
el preprocesamiento, y hay cuatro decisiones que **sí** conviene incluir, porque
están medidas y justificadas con números:

1. **Deduplicación de tiles PBF.** El §2.1 advierte explícitamente sobre la
   duplicación por zoom. *"Detectamos 88.2% de redundancia (11.906 features,
   1.409 únicos) y la eliminamos asignando cada feature al tile más granular
   conservando su representación más rica."*
2. **Mapeo de campos por institución.** *"Los 964 archivos JSON presentan cinco
   esquemas distintos; un extractor genérico habría vaciado los 363 archivos de
   Alertas Tempranas, donde el contenido reside en `alerta_meta` y no en el
   cuerpo."*
3. **El corpus supera los tres idiomas declarados.** Refuerza la elección de
   encoder multilingüe que pide el §4.3.
4. **Normalización y `doc_id` determinista.** Es la base del criterio de
   reproducibilidad, que es criterio de eliminación.

El resto —umbrales, trampas de openpyxl, exclusiones— es contexto de equipo.
