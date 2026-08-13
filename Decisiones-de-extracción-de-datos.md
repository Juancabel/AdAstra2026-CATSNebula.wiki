# Ingesta de Datos — Decisiones de diseño (corrida única, A+B fusionados)

**Alcance:** los 8 formatos del corpus: JSON, XLSX, imágenes (jpg/avif), PBF, PDF, CSV, TXT.
**Estado:** cerrado. **1.826 documentos** en `data/documents.jsonl` (200.8 MiB), determinismo probado dos veces (sha256 idéntico).
**Para:** consulta del equipo. Al final se indica qué partes sí van al informe técnico.

---

## 0. Cómo llegamos aquí (para quien lea esto por primera vez)

Este documento describe el resultado de tres sesiones de trabajo, no una:

1. **Ingesta B** — Jade (Persona B) extrae JSON/XLSX/imágenes/PBF: 988 documentos.
2. **Idioma + chunking** — se detectan bugs reales de ingesta (líneas huérfanas, PBF mal deduplicado, índice oficial con clave equivocada) y se corrigen; nace `chunk.py`.
3. **DOC_ID oficial + OCR** — un Q&A de los organizadores cambia la premisa de identidad de todo el corpus (`doc_id` ya no se hashea, lo entrega ADL), y en la misma sesión se hace la corrida única final sobre los 8 formatos, con OCR para 51 PDF escaneados.

La versión anterior de este documento describía solo el resultado de la sesión 1 (988 documentos, `doc_id` = hash). Ese estado **ya no existe**: fue reemplazado por la corrida única de la sesión 3. Se conserva aquí todo lo que sigue siendo cierto, y se marca explícitamente lo que cambió.

**Cambio de reparto de facto:** el plan original asignaba PDF/CSV/TXT a la Persona A. Esa rama nunca entregó un `documents_text.jsonl` funcional (el commit resultó ser un stub), así que en la sesión 3 esos tres formatos terminaron extrayéndose dentro del mismo `extractores_datos.py` que ya traía JSON/XLSX/imagen/PBF. **Pendiente sin cerrar:** coordinar con A quién mantiene esa parte de aquí en adelante, para no duplicar trabajo sobre `ingest_data.py`.

---

## 1. Resultado final

| Formato | Documentos | Notas |
|---|---:|---|
| JSON | 954 | 5 esquemas distintos, mapeo explícito por institución (§4) |
| PDF | 759 | 51 requirieron OCR (§7) |
| PBF | 73 | de 73 teselas — **ya no se descarta ninguna** (§6, cambió respecto a la versión anterior de este documento) |
| CSV | 26 | extractor nuevo de esta última sesión (§5) |
| JPG | 8 | 4 con texto útil vía OCR, 4 fotos sin texto (se conservan vacías, §8) |
| XLSX | 4 | los otros 3 del corpus son metadata del reto, no corpus (§9) |
| AVIF | 1 | sin texto útil (se conserva vacío) |
| TXT | 1 | |
| **Total** | **1.826** | `doc_id` únicos: 1826/1826 · `fuente` sin correspondencia en el índice: 0 · fallos: 0 |

Confirmado por los organizadores por escrito: *"El corpus contiene 1.826 documentos [...]: 459 archivos de F1, 479 de F2 y 888 de F3. El archivo Indice_Datos_Codefest.xlsx debe tomarse como fuente oficial para identificar los documentos."* Y en una respuesta posterior: *"cada documento tiene un DOC_ID en Indice_Datos_Codefest.xlsx. Deben emparejar los resultados mediante ese DOC_ID oficial y conservar fuente como metadata."*

**Ya no existe un archivo separado de "fallos de ingesta".** En el estado anterior, todo lo que no llegaba a un umbral mínimo se registraba en `fallos_ingesta_data.jsonl` y se excluía del corpus. Ahora **toda fila del índice oficial se emite como documento**, con texto vacío si genuinamente no hay contenido que extraer (§8). "Fallos: 0" no significa que todo tenga texto — significa que nada se perdió silenciosamente.

---

## 2. `doc_id`: ya no se calcula, lo entrega ADL

**Esto es lo más importante que cambió y afecta a todo el equipo.**

### Qué decían las versiones anteriores de este documento (obsoleto)

```python
doc_id = sha1(normalize_text(texto_extraido))[:12]
```

Esa decisión estaba bien fundamentada para el problema que resolvía en su momento (evitar que el orden del sistema de archivos afectara los IDs, detectar duplicados de contenido) y sigue siendo la explicación correcta de *por qué no se usa un contador ni un hash de bytes*. Pero resolvía el problema equivocado: asumía que el equipo tenía que **asignar** la identidad, cuando el reto ya la definía.

### Qué dicen los organizadores (confirmado 3 veces por escrito, Ing. Francisco Manrique)

> *"La última frase del cuadro de la Sección 10.2 corresponde a un error de versionamiento del documento y ya se está corrigiendo. El emparejamiento a nivel de documento se realiza mediante el campo doc_id, el cual será suministrado por ADL junto con los datos."*

> *"Eso es un error del handbook en su primera versión. El emparejamiento es con el doc_id suministrado."*

> *"cada documento tiene un DOC_ID en Indice_Datos_Codefest.xlsx. Deben emparejar los resultados mediante ese DOC_ID oficial y conservar fuente como metadata."*

Consecuencia práctica: `doc_id` se lee de la columna `DOC_ID` de `Indice_Datos_Codefest.xlsx` (formato `F1-AIINDEX-001`), vía `indice_oficial.py`. `DOC_ID` nulo o ausente para un archivo del corpus es un error bloqueante, no un caso a silenciar. La unicidad de los 1.826 `doc_id` es una garantía de origen (los asigna ADL, un archivo por fila), no algo que haya que verificar con lógica propia — aunque se verifica en código de todos modos, por si el índice trae un error.

**El hash de contenido no desapareció, cambió de trabajo.** Sigue siendo útil para detectar duplicados de contenido bajo `fuente` distinta (§10), así que se conserva en `extra.content_sha1` (antes `identity.compute_doc_id`, ahora `identity.compute_content_sha1`).

### Qué queda obsoleto de decisiones intermedias

Entre la sesión 1 y esta, hubo una propuesta intermedia (nunca aplicada) de usar `doc_id = sha1(fuente)` para resolver el problema de los 11 `doc_id` compartidos por duplicados de contenido. Esa propuesta también quedó obsoleta: ni hash de contenido ni hash de `fuente` — es una lectura directa de columna. Si en algún momento alguien la retoma pensando que sigue siendo la solución vigente, no lo es.

### `extra.doc_id_oficial` ya no existe como campo separado

En el Contrato 1 original, `extra.doc_id_oficial` guardaba el valor que hoy **es** directamente `doc_id`. Mantenerlo duplicado en `extra` sería redundante.

---

## 3. Normalización de texto (`NORMALIZER_VERSION 1.1.0`)

Sin cambios respecto a la versión anterior de este documento — esta parte del diseño no dependía de la identidad de los documentos y sigue vigente tal cual:

| Categoría | Acción | Qué cubre |
|---|---|---|
| NFC | unifica | `á` precompuesta vs `a` + tilde combinante |
| `Zl` / `Zp` | → `\n` | **U+2028, U+2029** |
| `Cf` | eliminar | BOM, zero-width, soft hyphen, marcas direccionales |
| `Zs` | → espacio | `\xa0` y todos los espacios tipográficos |
| `Cc` | eliminar | controles, salvo `\n` y `\t` |

Colapsa espacios repetidos, quita los del final de línea, reduce 3+ saltos a exactamente 2. No convierte saltos de línea en espacios (C usa la estructura de párrafos) y no toca comillas curvas ni guiones largos (texto original sin modificaciones).

**Lo que sí cambió de nombre:** `test_vectores_congelados` pasó a llamarse `test_normalizacion_congelada` — ahora congela el texto normalizado en sí, no un digest derivado de él, porque el digest ya no determina la identidad del documento. Sigue siendo la alarma que salta si alguien toca `normalize_text()` sin querer; lo que cambia ahora es el hash de contenido en `extra`, no el `doc_id`.

---

## 4. JSON — mapeo de campos por institución

Sin cambios en el enfoque; los conteos absolutos bajaron levemente (964 → 954 archivos JSON) porque en la sesión final se excluyeron 13 archivos adicionales que no estaban en el índice de ADL (§9). El razonamiento de fondo sigue siendo válido tal cual se documentó:

### Familia A — artículo web (~493 archivos en el corte anterior)
`Atlantic_Council`, `CSIS_Aerospace`, `SWF_Counterspace`, `INPE`, `SIPRI`, `CEOBS`, `ESA_Space_Debris`.

```python
texto = title + body_paragraphs[]
extra = url, date
```

**Trampa 1: `body_text` y `body_paragraphs` son el mismo contenido.** Usar ambos duplicaba el texto de cada documento. Se usa solo `body_paragraphs`, que además conserva la frontera de párrafo.

**Trampa 2: `tags` y `topics` son la taxonomía del sitio, no del artículo.** Atlantic Council trae 138 tags por artículo; SIPRI trae 19 topics. Se excluyen del texto indexado.

**Trampa 3: `excerpt` suele ser copia de `body_paragraphs[0]`.** Se excluye.

### Familia B — casos especiales

**`Alertas_Tempranas` (363 archivos, el grupo más grande del corpus)**
Los 363 traen `title: "Mapa"` y `body_paragraphs` con solo nombres de grupos armados. El contenido real vive en `alerta_meta`:

```python
texto = alerta_meta.tipo + alerta_meta.municipios
      + alerta_meta.tema_clave + body_paragraphs[]
```

Título sintético compuesto: `"Alerta 001-17 — Cartagena de Indias (Bolívar)"`.

**Este sigue siendo el mejor argumento a favor del mapeo por institución:** un extractor genérico habría generado 363 documentos indistinguibles y sin valor.

**`CEEEP` (82 archivos)** — revista académica sin cuerpo: `title + abstract`.

**`CENIA` (15 archivos)** — `title + sections[].heading + sections[].paragraphs[] + lists[]`. Se descartan `links` e `images` (navegación, no contenido).

### Familia C — catálogos de scraping
Manifiestos del proceso de descarga (`*_catalog.json`, `*_registro.json`, `tiles-index.json`). Lista negra de campos de ruido conocidos (URLs, tamaños, timestamps, hashes, códigos internos), no lista blanca — `SWF_report-data.json` (estructura `seccion/campo/valor` con el título y hallazgos del informe Counterspace 2026) se vaciaba con lista blanca.

### Red de seguridad
Si el mapeo de una institución no produce texto, se intenta extracción genérica por lista negra antes de darlo por perdido. Cubre archivos con esquema desviado dentro de una misma fuente.

---

## 5. CSV (extractor nuevo de la última sesión)

`extraer_csv` se añadió a `extractores_datos.py` en la sesión de DOC_ID/OCR — antes no existía y era uno de los huecos que la Fase 0 de verificación de esa sesión detectó antes de lanzar la corrida final. Reutiliza `aplanar_valor()`, la misma lógica de serialización fila-a-fila que XLSX (§9: `columna: valor | columna: valor`). 26 documentos CSV en el corpus final.

*(El handoff de origen no detalla más que esto sobre CSV — si aparecen trampas específicas del formato, documentarlas aquí.)*

---

## 6. PBF (Mapbox Vector Tiles) — rediseñado, ya no son 27 documentos

**Esta sección reemplaza por completo la versión anterior**, que describía una deduplicación distinta (27 documentos desde 73 teselas). El resultado final son **73 documentos** — todas las teselas quedan recuperables.

### El problema original
73 teselas con 11.906 features, de las cuales solo 1.409 son únicas (88.2% de redundancia): el mismo municipio aparece hasta 26 veces en distintos niveles de zoom. Sin deduplicar, una consulta sobre presencia de grupos armados en un municipio recuperaría decenas de fragmentos casi idénticos.

### Por qué la primera versión (27 documentos) se abandonó
La primera implementación mezclaba dos decisiones — dónde indexar un feature y qué atributos usar — en un solo criterio con desempate alfabético. Eso vació **25 de las teselas de zoom 6** sin ningún criterio real, y dejó **21 `fuente` no recuperables**: teselas que existen en el corpus y en el índice de ADL, pero que nunca se emitían como documento. Como F1@3 empareja por `doc_id` pero el corpus tiene que cubrir todo lo que ADL entregó, una tesela "fusionada silenciosamente" con otra es, en la práctica, un documento que nunca puede ganar una consulta que lo busque específicamente por su identidad.

### La solución vigente
Dos decisiones, ahora separadas y ambas resueltas por tesela, no por feature:

| Decisión | Criterio |
|---|---|
| **Dónde se indexa cada feature (deduplicación de contenido)** | Se emite en **todas** las teselas del zoom máximo que lo contienen — no en una sola "ganadora" — evitando el desempate alfabético que vaciaba teselas arbitrariamente |
| **Qué atributos se usan** | La versión **más rica** encontrada en cualquier zoom (algunas teselas traen `au_popup_window_*`, texto ya redactado; otras no) |
| **Teselas de zoom bajo** (vistas agregadas, sin features propios tras deduplicar) | Se les compone un **resumen de cobertura deduplicado** en vez de dejarlas vacías o fusionarlas con otra, para que sigan siendo recuperables por su `fuente` |

Resultado: **73 documentos**, todos recuperables. Todos los 1.409 features únicos resultaron estar en zoom 6, confirmando que los zooms 3, 4 y 5 eran íntegramente vistas agregadas.

### Otros bugs resueltos en el camino
- **Popups triplicados** (`"Los Lobos Los Lobos Los Lobos"`): las variantes es/pt/en del mismo popup eran textualmente idénticas y se concatenaban sin deduplicar.
- **Rama de popup sin prefijo**: generaba un falso positivo en el verificador de registros. Se uniformó con prefijo `popup:`.
- **`num_features_indexados` contaba líneas, no features**: se cambió a un contador explícito.

### Verificación previa obligatoria
Antes de deduplicar, `dedup_pbf.py` comprueba que un mismo `fid` describa siempre el mismo municipio (si `fid` fuera un contador por tesela, deduplicar por él fusionaría entidades distintas). Los 1.409 `fid` resultaron consistentes.

### Serialización
Se priorizan los campos `au_popup_window_es/pt/en` (texto ya redactado para lectura humana) sobre atributos crudos tipo `b_ADM2_PT: Cocos | au_area km: 1234.5`. Se descartan geometría y códigos internos (`fid`, `b_ADM1_PCODE`...).

---

## 7. PDF y OCR (nuevo — este formato era originalmente de A)

759 documentos PDF en el corpus final; **51 requirieron OCR** porque son escaneos sin capa de texto extraíble. Decisiones tomadas y bien fundamentadas — no tocar sin motivo:

- **Métrica de disparo: caracteres/página, no palabras/página.** El corpus tiene PDF en chino, que no usa espacios entre palabras. Medido en palabras, un informe chino denso puntúa artificialmente bajo (≈27) y parece vacío; en caracteres puntúa ≈465. `MIN_CARACTERES_PDF_POR_PAGINA = 50`.
- **La distribución justifica el corte:** 51 documentos por debajo de 3.6 caracteres/página, el siguiente en 103.2 — una banda vacía de 29× que hace el disparo robusto entre corridas.
- **Determinismo probado:** DPI fijo a 300 + Tesseract 5.5.3 → sha256 idéntico en dos corridas completas de ~39 min cada una (OCR de los 51 escaneados, 648 páginas). El DPI **debe** quedar fijo en el código — el default de PyMuPDF rompería la reproducibilidad, que es un criterio de eliminación del reto.
- **Calidad medida contra baseline nativo:** comparando func%/alfa%/proporción de letras sueltas del OCR contra PDF nativos de CENIA, los rangos se solapan; el OCR es indistinguible salvo ~2.5pt de alfa% localizados en membretes (sellos/firmas), no en el cuerpo del texto.
- **Salvaguarda:** el OCR solo se acepta si aporta más caracteres que la capa de texto original. Nunca degrada un documento que ya tenía texto extraíble.
- **`extra.motor_pdf: "ocr"`** queda registrado para los 51 escaneados — trazable, y una palanca para tratarlos distinto en recuperación si el membrete llegara a generar ruido.
- **Caso dejado deliberadamente fuera:** un PDF a 103 caracteres/página que resultó ser solo una cita bibliográfica repetida. Rescatarlo subiría el corte y reduciría la banda vacía de 29× a 1.6× (frágil). Se deja como hueco de cobertura conocido; su texto nombra la fuente con precisión, así que BM25 aún puede recuperarlo por coincidencia léxica. La constante de corte está lista para revertir si el equipo decide que vale la pena.

Costo total: ~39 min por corrida de ingesta con OCR incluido.

---

## 8. Imágenes (jpg/avif) y la política de "vacío ≠ descartado"

De las 9 imágenes del corpus (8 jpg + 1 avif), 4 jpg tienen texto útil recuperado vía `pytesseract` (`lang="spa+eng+por"`); las 5 restantes (4 jpg + 1 avif) son fotos sin texto o solo llevan un título de portada.

**Esto es un cambio de política respecto a la primera versión de este documento.** Antes, las imágenes sin texto útil se descartaban del corpus (solo 2 de 9 quedaban indexadas). La política vigente, confirmada por escrito por los organizadores, es la contraria:

> *"Las imágenes incluidas en el índice deben procesarse mediante OCR cuando sea posible; si no contienen texto, se conserva su metadata sin inventar contenido."*

Es decir: **toda fila del índice oficial es un documento**, tenga o no texto extraíble. Las 5 imágenes sin texto útil se emiten con `text: ""` y su metadata completa (`doc_id`, `fuente`, `formato`, `fenomeno`), no se excluyen. El principio de fondo ("mejor no indexar ruido que indexar basura") se mantiene para el *contenido* — no se inventa texto ni se acepta un OCR ilegible como si fuera bueno — pero ya no se traduce en "eliminar el documento completo".

Tesseract sigue siendo dependencia del sistema, no de `requirements.txt`: solo hace falta para ingesta, y `generador.py` nunca toca una imagen directamente, así que no afecta reproducibilidad.

---

## 9. XLSX

Sin cambios respecto a la versión anterior. Una fila = una unidad, serializada como `columna: valor | columna: valor`, con el nombre de hoja como contexto semántico (`"Private investment"` vs `"Publications by country"`).

**Trampas resueltas:**
- `openpyxl` devuelve enteros como float (`Author ID: 2104401652.0`); se formatean como enteros.
- Fechas de Excel formateadas a ISO (`2025-10-01`), no al `repr` de Python.
- En `read_only=True`, `ws.max_row` puede devolver `None`; se itera directamente en vez de confiar en las dimensiones.

4 documentos XLSX entran al corpus; los otros 3 XLSX del proyecto (incluido `Indice_Datos_Codefest.xlsx` mismo) son metadata del reto, no corpus — ver §11.

---

## 10. Duplicados de contenido bajo `fuente` distinta

Con `doc_id` ahora asignado por ADL en vez de calculado por hash, **ya no hay `doc_id` compartidos** (eso era un problema del esquema de hash de contenido, resuelto de raíz al cambiar de esquema de identidad — ver §2). Pero el fenómeno de fondo —contenido idéntico bajo `fuente` distinta— sigue existiendo en el corpus y sigue siendo relevante para D:

- **CEOBS ×9** — el scraper capturó nueve veces la página de listados.
- **SWF ×2** — Shenlong es la nave reutilizable china: dos URLs del mismo documento.

Ahora que cada uno tiene su propio `doc_id` oficial (asignado por ADL, no fusionable por el equipo), **no se puede ni se debe deduplicar por `doc_id` en el top-3** como se planteaba antes — cada fila del índice de ADL es, por definición, un documento distinto para efectos de evaluación, aunque el contenido coincida. `extra.content_sha1` sigue sirviendo para *detectar* estos casos y para que D decida si vale la pena una heurística de diversidad en el ranking (ej. no gastar los 3 slots en documentos con el mismo `content_sha1`), pero la decisión ya no es "fusionar identidades", es "elegir con criterio cuando compiten documentos redundantes".

---

## 11. Archivos excluidos deliberadamente

| Archivo | Motivo |
|---|---|
| `Indice_Datos_Codefest.xlsx` | Es el índice oficial, no contenido — se usa como fuente de `doc_id`, no se indexa. |
| `FASE ORDENADA CODEFEST.xlsx` | Parece ground truth incluido por error. Reportado a los organizadores; postura del equipo: no construir nada sobre él. |
| `Extracto_Preguntas_50_v2.pdf` | Contiene las mismas 50 preguntas que el XLSX anterior. Excluido igual que su contraparte. **Pendiente:** el correo original a organizadores sobre el XLSX probablemente no cubrió este PDF — avisar al equipo, porque que aparezcan dos veces sube la probabilidad de que sea intencional. |
| 10 artefactos de scraping (`*_catalogo`/`*_registro` de CEEEP, CEOBS, MAPP_OEA, RESDAL, SIPRI) | Ninguno figura en el índice de ADL; el ground truth no puede referenciarlos, y tres se estaban indexando sin aportar nada. |
| `~$*.xlsx` | Archivos de bloqueo de Excel. |
| `.DS_Store`, `Thumbs.db` | Basura del sistema operativo (exclusión silenciosa). |

---

## 12. Idioma (`lang`)

Detección final sobre los 1.826 documentos, con `py3langid` (no `langdetect`: 200 corridas del mismo texto con `langdetect` dieron `en` 99 veces y `pt` 101 — no reproducible, y reproducibilidad es criterio de eliminación).

| `lang` | Documentos |
|---|---:|
| en | 994 |
| es | 616 |
| und | 115 |
| pt | 61 |
| fr | 10 |
| zh | 9 |
| ar | 5 |
| ru | 5 |
| de, ja, an, ko | 2 cada uno |
| pl, ms, la | 1 cada uno |

**Sin lista blanca de idiomas.** Restringido a `{es,en,pt}`, el handbook chino sale `en` con confianza 0.998 — un falso positivo con alta confianza, no un caso ambiguo que un umbral pudiera atrapar.

**`und` es una regla, no una falta de confianza:** se asigna por diseño a `pbf`, `xlsx`, `csv` — un volcado PBF clasifica como `es` con confianza 1.000, más alto que artículos cortos legítimos, así que ese idioma "detectado" no significa nada.

**Verificaciones pendientes, no bloqueantes:**
- Los 5 documentos `ru`: revisar si son homoglifos cirílicos sobre texto europeo (ya se encontró un caso de `Schӧn`/`Hӓne` con cirílicas mezcladas) — de ser así, la etiqueta es falsa y además degrada los embeddings de un encoder tipo BGE-M3, que tokeniza `ӧ` cirílica distinto de `ö` latina.
- 33 documentos `mixto`: revisar si es bilingüismo real o ruido de membrete del OCR.

---

## 13. Estado de la codificación

- **Separadores de línea Unicode (U+2028/U+2029):** cero. Resuelto en `NORMALIZER_VERSION 1.1.0`.
- **Mojibake:** 1 palabra conocida en todo el corpus (`UNIÂ¢N` por `UNIÓN`, en una lista de veredas de una alerta). Se deja: reingerir todo el corpus por una palabra no compensa, y el documento sigue siendo recuperable por su `tema_clave`.
- **Homoglifos:** 1 conocido (`С` cirílica en el título de una cita). Se deja, mismo motivo.
- **Caracteres "ambiguos" que marca VS Code:** comillas curvas, guiones largos, ordinales, símbolos de moneda, letras griegas de notación química. Todo legítimo, no tocar. Se puede silenciar el aviso con `"editor.unicodeHighlight.ambiguousCharacters": false`.

---

## 14. Herramientas de verificación

| Script | Qué hace |
|---|---|
| `inventory_corpus.py` | Inventario por formato y fenómeno, detecta patrones (tiles, paginación) |
| `inspect_data_formats.py` | Reconocimiento de esquemas antes de escribir extractores |
| `validate_jsonl.py` | Integridad del JSONL: separadores Unicode, campos, duplicados, homoglifos. **Pendiente ajustar:** el criterio de "0 documentos con `text` vacío" debe pasar a "los vacíos son exactamente los N esperados", no "cero" — con la política de §8, 0 ya no es la condición correcta. |
| `verificar_registros.py` | Detecta líneas huérfanas en datos tipo registro (bug de valores multilínea) |
| `inspect_duplicados.py` | Agrupa documentos con `content_sha1` repetido, con su texto y rutas |
| `detectar_mojibake.py` | Busca codificación corrompida (`UNIÂ¢N` por `UNIÓN`) |
| `ver_contexto_unicode.py` | Muestra caracteres raros con su frase alrededor |
| `dedup_pbf.py` | Verifica consistencia de `fid` y calcula la asignación de features por tesela (§6) |
| `indice_oficial.py` | Lee `Indice_Datos_Codefest.xlsx`, resuelve `doc_id` por `Carpeta + "/" + Nombre`, valida completitud contra el corpus |
| `merge_documents.py` | **Ya no se usa** — quedaba de la arquitectura de dos ramas (A+B) que se abandonó en favor de la corrida única |

Correr `validate_jsonl.py` después de cada ingesta.

---

## 15. Qué de esto sí va al informe técnico

La §2 del spec pide describir el preprocesamiento. Cinco decisiones conviene incluirlas, porque están medidas y justificadas con números:

1. **`doc_id` suministrado por ADL, no calculado.** Es la corrección de una premisa del handbook confirmada por escrito por los organizadores; vale la pena dejar constancia de que el equipo lo verificó contra el Q&A oficial, no que lo asumió.
2. **Deduplicación de teselas PBF.** *"Detectamos 88.2% de redundancia (11.906 features, 1.409 únicos) y la eliminamos asignando cada feature a todas las teselas del zoom más granular que lo contienen, conservando su representación más rica — sin dejar ninguna de las 73 teselas sin cobertura."*
3. **OCR de PDF escaneados con disparo por caracteres/página, no palabras/página**, justificado por la presencia de PDF en chino en el corpus — y validado con determinismo (sha256 idéntico en dos corridas) y calidad comparable a la capa nativa.
4. **Mapeo de campos JSON por institución.** *"Los archivos JSON presentan cinco esquemas distintos; un extractor genérico habría vaciado los 363 archivos de Alertas Tempranas, donde el contenido reside en `alerta_meta` y no en el cuerpo."*
5. **El corpus supera los tres idiomas declarados** (15 valores de `lang` detectados). Refuerza la elección de un encoder multilingüe amplio (BGE-M3 o `multilingual-e5-large`, ambos XLM-RoBERTa) sobre uno afinado a es/en/pt.

El resto —trampas de openpyxl, exclusiones puntuales, nombres de scripts— es contexto de equipo, no material para el informe de 8 páginas.
