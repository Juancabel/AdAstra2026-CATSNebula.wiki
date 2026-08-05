<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Contrato 1 — <code>documents.jsonl</code></h1>
<p><strong>Estado:</strong> definitivo
<strong>Aplica a:</strong> A (pdf, html, md, csv) y B (json, xlsx, imagen, pbf)
<strong>Consume:</strong> C (fragmentación)</p>
<hr>
<h2>1. Qué es</h2>
<p>Un archivo JSON Lines con <strong>un objeto por archivo del corpus</strong>. Es la salida de
la ingesta y la entrada del chunking. Este documento define su forma exacta:
nadie escribe código de ingesta hasta que estos campos estén acordados.</p>
<p>Cada persona genera su propio archivo y luego se fusionan:</p>
<pre><code>corpus_original/ ──┬─→ ingest_text.py (A) ─→ data/documents_text.jsonl ─┐
                   └─→ ingest_data.py (B) ─→ data/documents_data.jsonl ─┴─→ merge_documents.py ─→ data/documents.jsonl ─→ C
</code></pre>
<hr>
<h2>2. Esquema</h2>
<pre><code class="language-json">{
  "doc_id": "a3f9c21b7e04",
  "fuente": "F2_Seguridad_Entorno_Espacial/ESA_Space_Debris/pdfs/SDO_Publications/debris_2025.pdf",
  "nombre_archivo": "debris_2025.pdf",
  "formato": "pdf",
  "fenomeno": 2,
  "lang": "en",
  "title": "Space Debris Environment Report 2025",
  "text": "Texto completo, limpio y normalizado del documento...",
  "extra": {
    "url": "https://www.esa.int/...",
    "date": "2025-06-14",
    "observatorio": "European Space Agency — Space Debris Office",
    "codigo_observatorio": "ESA-SDO"
  }
}
</code></pre>
<h3>Campos</h3>

Campo | Tipo | Obligatorio | Descripción
-- | -- | -- | --
doc_id | cadena | Sí | sha1(normalize_text(texto))[:12]. Calculado siempre con identity.compute_doc_id().
fuente | cadena | Sí | Ruta relativa desde la raíz del corpus, con /, verbatim. Ver §3.
nombre_archivo | cadena | Sí | Solo el nombre del archivo. Seguro contra la pregunta abierta a los organizadores.
formato | cadena | Sí | pdf, html, md, csv, json, xlsx, imagen, pbf. De corpus_paths.infer_formato().
fenomeno | entero | Sí | 1, 2 o 3. De corpus_paths.infer_fenomeno().
lang | cadena \| null | Sí | es, en, pt. null si aún no se detecta (se llena en el Día 2).
title | cadena \| null | Sí | Título del documento si se puede obtener. null si no. Ver §6.
text | cadena | Sí | Texto completo normalizado con identity.normalize_text().
extra | objeto | Sí | Puede ir vacío ({}), pero la clave debe existir. Ver §5.


<hr>
<h2>11. Resumen para pegar en el código</h2>
<pre><code class="language-python">from identity import compute_doc_id, normalize_text
from corpus_paths import infer_fenomeno, infer_formato

ruta_relativa = ruta_archivo.relative_to(raiz_corpus).as_posix()

documento = {
    "doc_id": compute_doc_id(texto_crudo),
    "fuente": ruta_relativa,
    "nombre_archivo": ruta_archivo.name,
    "formato": infer_formato(ruta_relativa),
    "fenomeno": infer_fenomeno(ruta_relativa),
    "lang": None,
    "title": None,
    "text": normalize_text(texto_crudo),
    "extra": {},
}

f.write(json.dumps(documento, ensure_ascii=False) + "\n")
</code></pre></body></html><!--EndFragment-->
</body>
</html>