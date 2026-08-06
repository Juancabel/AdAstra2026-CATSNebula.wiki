<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ingesta de Datos (B) — Decisiones de diseño</h1>
<p><strong>Alcance:</strong> JSON, XLSX, imágenes y PBF.
<strong>Estado:</strong> terminado. 988 documentos en <code>data/documents_data.jsonl</code>.
<strong>Para:</strong> consulta del equipo. Al final se indica qué partes sí van al informe técnico.</p>
<hr>
<h2>1. Resultado</h2>

Formato | Documentos | Notas
-- | -- | --
JSON | 955 | 5 esquemas distintos, mapeo explícito por institución
PBF | 27 | de 73 tiles; 88.2% de redundancia entre zooms eliminada
XLSX | 4 | los otros 3 son metadata del reto, no corpus
Imagen | 2 | de 9; el resto son fotos sin texto
Total | 988 | archivo íntegro, 6.64 MB


<p>Correr <code>validate_jsonl.py</code> después de cada ingesta.</p>
<hr>
<h2>12. Estado de la codificación</h2>
<ul>
<li><strong>Separadores de línea Unicode:</strong> cero. Resuelto en 1.1.0.</li>
<li><strong>Mojibake:</strong> 1 palabra en 988 documentos (<code>UNIÂ¢N</code> por <code>UNIÓN</code> en una lista
de veredas de una alerta). Se deja: reingerir 988 documentos por una palabra
no compensa, y la alerta sigue siendo recuperable por su <code>tema_clave</code>.</li>
<li><strong>Homoglifos:</strong> 1 (<code>С</code> cirílica en el título de una cita). Se deja, mismo motivo.</li>
<li><strong>Caracteres "ambiguos" que marca VS Code:</strong> comillas curvas, guiones largos,
ordinales, símbolos de moneda, letras griegas de notación química. Todo
legítimo. Se puede silenciar el aviso con
<code>"editor.unicodeHighlight.ambiguousCharacters": false</code>.</li>
</ul>
<hr>
<h2>13. Qué de esto sí va al informe técnico</h2>
<p>La mayor parte de este documento es interno. Pero la §2 del spec pide describir
el preprocesamiento, y hay cuatro decisiones que <strong>sí</strong> conviene incluir, porque
están medidas y justificadas con números:</p>
<ol>
<li><strong>Deduplicación de tiles PBF.</strong> El §2.1 advierte explícitamente sobre la
duplicación por zoom. <em>"Detectamos 88.2% de redundancia (11.906 features,
1.409 únicos) y la eliminamos asignando cada feature al tile más granular
conservando su representación más rica."</em></li>
<li><strong>Mapeo de campos por institución.</strong> <em>"Los 964 archivos JSON presentan cinco
esquemas distintos; un extractor genérico habría vaciado los 363 archivos de
Alertas Tempranas, donde el contenido reside en <code>alerta_meta</code> y no en el
cuerpo."</em></li>
<li><strong>El corpus supera los tres idiomas declarados.</strong> Refuerza la elección de
encoder multilingüe que pide el §4.3.</li>
<li><strong>Normalización y <code>doc_id</code> determinista.</strong> Es la base del criterio de
reproducibilidad, que es criterio de eliminación.</li>
</ol>
<p>El resto —umbrales, trampas de openpyxl, exclusiones— es contexto de equipo.</p></body></html><!--EndFragment-->
</body>
</html>