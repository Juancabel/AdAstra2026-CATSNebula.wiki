# Contrato 1 — `documents.jsonl`

> **Actualizado 2026-08-13**, a partir de las sesiones de *ingesta B*, *idioma/chunking* y
> *DOC_ID oficial/OCR*. Reemplaza la versión anterior de este documento, cuya premisa
> central sobre `doc_id` quedó obsoleta. Ver §0 para el detalle de qué cambió y por qué.

---

## 0. Registro de cambios (léase antes que el resto)

| Cambio | Antes | Ahora | Motivo |
|---|---|---|---|
| **`doc_id`** | `sha1(normalize_text(texto))[:12]`, calculado por el equipo | **Provisto por ADL**: columna `DOC_ID` de `Indice_Datos_Codefest.xlsx` (ej. `F1-AIINDEX-001`) | Confirmado 3 veces por los organizadores (Ing. Francisco Manrique) en el Q&A oficial. La frase del §10.2 del handbook que decía "empareja por `fuente`" es un error de versionamiento que ya reconocieron por escrito. |
| **Arquitectura de ingesta** | Dos ramas paralelas (`ingest_text.py` de A, `ingest_data.py` de B) fusionadas por `merge_documents.py` | **Una sola corrida**: `ingest_data.py` como orquestador único sobre los 8 formatos | La rama de A nunca llegó a producir `documents_text.jsonl`; su commit resultó ser un stub. Se consolidó todo en un solo script para no seguir bloqueados. |
| **`formato`** | `pdf, html, md, csv, json, xlsx, imagen, pbf` | `json, pdf, pbf, csv, jpg, xlsx, avif, txt` — **sin `html` ni `md`** (no existen en el corpus), **sin el genérico `imagen`** (se separa en `jpg`/`avif`) | Confirmado por Q&A: "usen el formato real y todos los tipos de archivo deben ser considerados". El corpus final no tiene ni un HTML ni un Markdown. |
| **Documentos con `text` vacío** | Se descartaban si no alcanzaban un umbral mínimo | **Se conservan**: `doc_id` + metadata, `text: ""`, sin inventar contenido | Confirmado por Q&A: *"si no contienen texto, se conserva su metadata sin inventar contenido"*. Descartar significa que ese documento nunca puede recuperarse — y ahora sabemos que ADL sí los cuenta como documentos del corpus. |
| **`lang`** | Restringido conceptualmente a `es/en/pt` | **Sin lista blanca** — el corpus final tiene 15 valores distintos, incluido `und` | Hay documentos completos en chino y japonés; una lista blanca de 3 idiomas los distorsiona. |

**Huecos de este documento:** la versión que se compartió para esta actualización solo traía las secciones 1, 2 y 11 (las §3, §5, §6, etc. referenciadas en la tabla de campos — `fuente`, `extra`, `title` — no vinieron incluidas). Actualicé lo que sí llegó y dejé notas en la tabla de §2 donde sospecho que el contenido de esas secciones también depende del cambio de `doc_id`. Si esas secciones existen en la wiki real, conviene revisarlas: es casi seguro que todavía describen `doc_id` como hash.

---

## 1. Qué es

Un archivo JSON Lines con **un objeto por documento del corpus**, entendiendo "documento" como lo define ADL en `Indice_Datos_Codefest.xlsx`: una fila del índice oficial, no necesariamente un archivo físico (ver PBF, donde varias teselas se consolidan en un documento, y viceversa donde una fila puede no tener contenido extraíble). Es la salida de la ingesta y la entrada del chunking.

**Ya no hay dos generadores ni una fusión.** Un único script recorre el corpus, cruza cada archivo contra el índice oficial para obtener su `doc_id`, extrae texto según el formato, y escribe una línea por documento:

```
corpus_original/ (json · pdf · pbf · csv · jpg · xlsx · avif · txt)
        │
        ▼
Indice_Datos_Codefest.xlsx ──→ indice_oficial.py
        (columna DOC_ID; clave de cruce = Carpeta + "/" + Nombre)
        │
        ▼
ingest_data.py   (orquestador único — corrida única sobre los 8 formatos)
   usa: corpus_paths.py · mapeos_json.py · extractores_datos.py
        (json / xlsx / jpg+avif vía OCR / pbf vía dedup_pbf.py / pdf +OCR / csv / txt)
        · identity.py (normalización + hash de contenido, ya no de identidad)
        │
        ▼
data/documents.jsonl  (1.826 documentos, 200.8 MiB)  ──→  C (chunking)
```

**Nota de coordinación pendiente:** el pdf/csv/txt que originalmente iba a extraer A quedó absorbido dentro de `extractores_datos.py` durante la sesión de DOC_ID/OCR, porque el código de A existía pero nunca se había corrido con éxito. Falta cerrar con A quién valida y mantiene esa parte del pipeline de aquí en adelante — no debería haber dos personas tocando `ingest_data.py` sin coordinarse.

---

## 2. Esquema

```json
{
  "doc_id": "F2-ESA-001",
  "fuente": "F2_Seguridad_Entorno_Espacial/ESA_Space_Debris/pdfs/SDO_Publications/debris_2025.pdf",
  "nombre_archivo": "debris_2025.pdf",
  "formato": "pdf",
  "fenomeno": 2,
  "lang": "en",
  "title": "Space Debris Environment Report 2025",
  "text": "Texto completo, limpio y normalizado del documento...",
  "extra": {
    "observatorio": "ESA_Space_Debris",
    "codigo_observatorio": "ESA",
    "url": "https://www.esa.int/...",
    "date": "2025-06-14",
    "content_sha1": "a3f9c21b7e04",
    "motor_pdf": "ocr"
  }
}
```

### Campos

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `doc_id` | cadena | Sí | **Ya no se calcula.** Se lee de la columna `DOC_ID` de `Indice_Datos_Codefest.xlsx`, vía `indice_oficial.py`. Formato oficial tipo `F1-AIINDEX-001` / `F2-ESA-001`. `DOC_ID` nulo o ausente → excepción (falla ruidoso, no se adivina). Unicidad verificada en código: los 1.826 son únicos por construcción, porque los asigna ADL, no un hash sobre contenido potencialmente duplicado. |
| `fuente` | cadena | Sí | Ruta relativa desde la raíz del corpus, con `/`, verbatim. Ya **no** es la clave de emparejamiento con el ground truth (eso cambió a `doc_id`, ver §0) — pero sigue siendo la clave de cruce contra el índice oficial (`Carpeta + "/" + Nombre`) y hay que seguir guardándola exacta: el §10.2.1 corregido la conserva como metadata de trazabilidad. |
| `nombre_archivo` | cadena | Sí | Solo el nombre del archivo. |
| `formato` | cadena | Sí | `json`, `pdf`, `pbf`, `csv`, `jpg`, `xlsx`, `avif`, `txt` — la extensión real en minúsculas, no una lista fija. Vocabulario final de `corpus_paths.infer_formato()`; ya no incluye `html` ni `md` (no hay ningún archivo de esos formatos en el corpus) ni el genérico `imagen`. |
| `fenomeno` | entero | Sí | 1, 2 o 3. De `corpus_paths.infer_fenomeno()`. Distribución final: F1 459 · F2 479 · F3 888. |
| `lang` | cadena \| null | Sí | Código detectado por `py3langid` (determinista; se prefirió sobre `langdetect`, que no es reproducible entre corridas). **No restringido a `es/en/pt`.** El corpus final tiene 15 valores: `en, es, und, pt, fr, zh, ar, ru, de, ja, an, ko, pl, ms, la`. `und` se asigna **por regla**, no por umbral de confianza, a los formatos estructurados (`pbf`, `xlsx`, `csv`) que un detector de idioma natural clasificaría con falsa confianza. `null` solo debería aparecer de forma transitoria si el pipeline corre por fases; en `documents.jsonl` final no debería haber ningún `null`. |
| `title` | cadena \| null | Sí | Título del documento si se puede obtener. `null` si no. *(Contenido de la sección original no disponible en esta actualización — revisar si sigue vigente.)* |
| `text` | cadena | Sí | Texto completo normalizado con `identity.normalize_text()` (`NORMALIZER_VERSION 1.1.0`). **Puede ser una cadena vacía `""` de forma legítima** — no es un error ni un documento a descartar. Sucede en extracciones genuinamente vacías: fotos sin texto, un JSON que es literalmente `[]`. Está expresamente autorizado por los organizadores ("se conserva su metadata sin inventar contenido"); el validador debe tratarlo como caso esperado, con un conteo conocido (6 en la corrida final: 4 `jpg` + 1 `avif` + `DEFENSA21_articulos-2.json`), no como "cualquier vacío es fallo". |
| `extra` | objeto | Sí | Puede ir vacío (`{}`), pero la clave debe existir. Ya **no** lleva `doc_id_oficial` (era el valor que ahora *es* directamente `doc_id`). Sí lleva `content_sha1` — el hash de contenido que antes era el `doc_id` (`identity.compute_content_sha1()`), útil para detectar duplicados de contenido bajo `fuente` distinta (ver el wiki de decisiones de ingesta, §"Duplicados"). Para PDF también registra `motor_pdf` (`"nativo"` o `"ocr"`), y probablemente páginas/fallback — confirmar nombres exactos de esas claves contra `extractores_datos.py`, no están detallados con precisión en el handoff de origen. |

---

## 11. Resumen para pegar en el código

**Importante:** esto es una reconstrucción a partir de la descripción del handoff, no una copia literal de `indice_oficial.py`/`ingest_data.py`. Confirmar nombres exactos de funciones contra el código antes de pegar esto en algo que se vaya a ejecutar.

```python
from identity import compute_content_sha1, normalize_text
from corpus_paths import infer_fenomeno, infer_formato
from indice_oficial import obtener_doc_id_oficial  # confirmar nombre real

ruta_relativa = ruta_archivo.relative_to(raiz_corpus).as_posix()
clave_indice = f"{ruta_archivo.parent.name}/{ruta_archivo.name}"  # Carpeta + "/" + Nombre

doc_id = obtener_doc_id_oficial(clave_indice)  # lanza excepción si no existe o es nulo
texto_normalizado = normalize_text(texto_crudo)  # puede ser "" — es válido

documento = {
    "doc_id": doc_id,
    "fuente": ruta_relativa,
    "nombre_archivo": ruta_archivo.name,
    "formato": infer_formato(ruta_relativa),
    "fenomeno": infer_fenomeno(ruta_relativa),
    "lang": None,        # se llena en una pasada posterior con py3langid
    "title": None,
    "text": texto_normalizado,
    "extra": {
        "content_sha1": compute_content_sha1(texto_normalizado) if texto_normalizado else None,
    },
}
f.write(json.dumps(documento, ensure_ascii=False) + "\n")
```

**Regla crítica que se mantiene igual que antes:** si alguien modifica `normalize_text()`, cambia el `content_sha1` de todo el corpus (ya no el `doc_id`, que es inmune a eso). `tests/test_normalizacion_congelada` (antes `test_vectores_congelados`) congela el texto normalizado, no un digest, y falla ruidosamente si `normalize_text()` cambia sin querer.
