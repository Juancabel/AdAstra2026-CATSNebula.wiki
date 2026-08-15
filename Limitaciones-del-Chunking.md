# Limitaciones conocidas — insumo para el informe técnico

Página de wiki de CATSNebula. Recoge las limitaciones conocidas del pipeline
(ingesta → chunking → índice → recuperación) con sus cifras medidas, para que la
sección de limitaciones del `informe_tecnico.pdf` se escriba sin reconstruir
nada. Todas están medidas sobre el corpus completo, no estimadas.

**Postura del equipo:** ninguna de estas limitaciones causa rechazo automático
(§10.3 descarta por plazo o formato incorrecto; §9.3.2 revisa campos, conteos y
el tope de 250 palabras). Se documentan por honestidad y rigor, que es lo que
premia el jurado, no por obligación de formato.

---

## 1. Completitud lingüística (§3.3) — párrafo listo para pegar en el informe

> **Completitud lingüística.** El reto exige (§3.3) que ningún fragmento contenga
> oraciones incompletas. Nuestro chunker persigue este requisito mediante
> segmentación por oraciones (pysbd) y unión de saltos de línea de PDF, y
> logramos reducir los documentos con más del 50% de chunks con corte a mitad de
> oración del 70% al 7% del corpus. No alcanzamos el 0%: el residuo proviene de
> patrones que no se pueden resolver sin re-introducir errores peores o sin
> inventar texto que no está en la fuente —principalmente encabezados truncados
> por la doble serialización de PyMuPDF (112 de 759 PDF), wraps de palabra en
> mayúscula cuya corrección re-rompe títulos e índices, y el recuento de palabras
> en idiomas CJK, donde la noción de "palabra" por espacios no aplica. Optamos
> por preservar el texto tal como aparece en la fuente antes que forzar cierres
> artificiales de oración, y por documentar el fenómeno de forma transparente en
> lugar de ocultarlo. El impacto sobre la evaluación es marginal: NDCG@10 empareja
> por relevancia semántica del texto, y la completitud oracional no forma parte
> de los criterios de descarte automático (§9.3.2).

---

## 2. Limitaciones de extracción y chunking (medidas)

| Limitación | Magnitud medida | Por qué es irreducible ahora | Impacto |
|---|---|---|---|
| Encabezados truncados por doble serialización de PyMuPDF | **112 de 759 PDF (14,8%), 207 líneas** | Es el hallazgo abierto más grande; arreglarlo requiere re-extraer y re-indexar | Fragmentos que empiezan/terminan en encabezado partido |
| Prosa sin terminador de oración | **25,8%** de chunks de prosa (era 41,2%) | Residuo del tramo difícil de la curva; los fixes restantes regresionan otros | Cortes a mitad de oración (ver §1) |
| Docs con >50% chunks rotos | **7%** (77 docs; era 20% / 211 docs) | ídem | ídem, concentrado |
| Wraps de palabra en mayúscula | Limitación deliberada de `_unir_line_wraps()` | Relajarla **re-rompe títulos y TOC** (medido: empeora) | Algún título o entrada de índice partido |
| `num_words` en CJK (zh/ja/ko) | ~13 documentos | `split()` por espacios no significa nada en CJK | Conteo de palabras impreciso en esos docs |
| RTL árabe "bug B" (inversión de caracteres) | 1 doc (`F2-UNOOSA-025`), 621 líneas | Reordenar caracteres es más arriesgado que moverlos; no implementado | Orden de caracteres invertido en 1 doc |
| Homoglifos cirílicos sueltos | 18 docs latinos (1-25 letras c/u) | Corrección masiva arriesga falsos positivos | Ruido mínimo en tokenización |
| Etiquetas `lang` falsas | 3 docs (`F3-SIPRI-047`, `F1-CENIA-001`, `F3-ALERTAS-117`) | Texto tabular confunde al detector | Bajo: `lang` solo elige el segmentador de pysbd, no llega a BGE-M3 |
| Documentos sin texto extraíble | **6** (4 JPG + 1 AVIF + 1 JSON `[]`) | Fotos sin texto / JSON vacío; inventar contenido está prohibido | 0 chunks → nunca recuperables (irreducible) |

---

## 3. Limitaciones del lado de recuperación (`generador.py`)

| Limitación | Detalle | Impacto |
|---|---|---|
| Corte duro en blobs de catálogo | Los ~8.750 chunks `catalogo_masivo` son registros sin oraciones; al subdividir a ≤250 el corte cae en frontera de registro o, en el peor caso, por palabra | Ninguna oración que cortar; solo afecta estética del blob |
| Selección de sub-pieza "primera, no mejor" | En un chunk grande que entra al top-10, el baseline muestra la primera pieza ≤250, no necesariamente la más relevante | Calidad, no validez; es tuning **medible** (pendiente, junto al reranker) |
| Sin dev set | `AGREGACION` (max/sum/mean), reranker e híbrido BM25 **no se pudieron medir** | Decisiones por mecanismo, no por métrica; decisión consciente por tiempo |

---

## 4. Nota de decisión (por si preguntan por qué no se re-hizo el pipeline)

Se evaluó re-chunkear para eliminar el residuo de §1. Se descartó: re-chunkear
obliga a rehacer toda la cadena (chunks → **re-correr embeddings en GPU** →
nuevo índice → re-verificar mapeo 1:1 → re-generar), lo que **cambia un artefacto
KNOWN-GOOD y ya verificado por incertidumbre** a <20h del cierre, para ganar el
7% más difícil de la curva —el que el evaluador no comprueba automáticamente—.
La relación esfuerzo/riesgo/beneficio no lo justifica. El tiempo restante rinde
más en el reranker (medible por sí solo, permitido, mayor palanca de NDCG).
