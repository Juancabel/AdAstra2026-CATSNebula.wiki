# Wiki - AdAstra2026
## CATS Nebula 
---
**Members:**
- Danna Lucia Castillo - d.castillop@uniandes.edu.co
- Jhoan Sebastian Sanchez - js.sanchezs12@uniandes.edu.co
- Leidy Johanna Lozano - l.lozanof@uniandes.edu.co
- Juan Camilo Beltran - jc.beltrang1@uniandes.edu.co
---
### Important links
- [Corpus Documents (Original)](https://fuerzaaereacolombia-my.sharepoint.com/:f:/g/personal/codefest_adastra_fac_mil_co1/IgC3hH-NTWtWRZG6olk9IxwqAZSmksIJCEIXVT5UoanCkaI?e=AZdMbo)
- [Corups Documents (Owned)](https://uniandes-my.sharepoint.com/:f:/g/personal/jc_beltrang1_uniandes_edu_co/IgByKktc1hVJQKr0y56G_mctAS2pzlWUfyoGzjl0uNwfN98?e=fn7FZI)
### AI Summary of the document (We can modify it) 

<hr style="border: 3px solid #666;">

# CODEFEST AD ASTRA 2026 — Resumen Etapa 1: Base de Conocimiento

> Especificación Técnica v1.0 (Julio 2026) — Fuerza Aeroespacial Colombiana & Universidad de los Andes

---

## 1. Contexto Importante

- **Reto general:** construir una arquitectura inteligente multiagente para análisis estratégico de fenómenos con impacto en el dominio aéreo y espacial, usando fuentes abiertas.
- **Tres niveles de análisis:** global (tecnología espacial, cambio climático, riesgos globales), regional (América Latina y el Caribe) y nacional (observatorios colombianos).
- **Tres fenómenos temáticos:**
  1. **IA e innovación en entornos militares** — uso de IA en Defensa Nacional, tendencias globales/regionales, oportunidades y riesgos.
  2. **Seguridad espacial y órbita baja terrestre (LEO)** — congestión orbital, basura espacial (space debris), a partir de reportes/análisis (no datos orbitales primarios).
  3. **Dinámicas territoriales en América Latina** — seguridad, gobernanza, migración, desigualdad, desarrollo humano, contrastado con fuentes colombianas.
- **Estructura de la competencia:** dos etapas — **Etapa 1 (virtual)**: construcción y evaluación de base de conocimiento vectorial (este documento). **Etapa 2 (presencial)**: integración de un asistente conversacional sobre esta infraestructura.
- **Objetivo específico de Etapa 1:** evaluar exclusivamente la **calidad de recuperación** (retrieval) — no la generación de respuestas.
- **Insumos provistos por ADL (sin procesamiento):** PDF, HTML, JSON, CSV, XLSX (AI Index), imágenes (portadas/figuras), PBF (mapas). Cada archivo = un "documento" con `doc_id` único.

---

## 2. Información Técnica Importante

### 2.1 Preprocesamiento
- Extracción de texto adaptada por formato (PDF, HTML, Markdown/TXT, JSON, CSV/XLSX, imágenes vía OCR, PBF vía atributos capa por capa).
- Limpieza: normalización UTF-8, detección de idioma, eliminación de boilerplate/cabeceras/pies de página.
- Cada documento recibe un `doc_id` único e inmutable.

### 2.2 Chunking (fragmentación)
- Estrategias posibles: tamaño fijo, por oración, por párrafo, jerárquica/estructural, semántica con superposición (o híbridas), justificadas en el informe técnico.
- **Requisito obligatorio:** ningún fragmento puede cortar oraciones a la mitad (completitud lingüística).
- **Metadata obligatoria por chunk:** `doc_id`, `chunk_id`, `fuente`, `formato` (pdf/html/md), `fenomeno` (1/2/3), `posicion`, `num_tokens`, `texto`.

### 2.3 Encoders y Embeddings
- Solo modelos **encoder** (familia BERT); **prohibido usar decoders/LLMs generativos** (GPT, LLaMA, Gemini, Claude, etc.) en cualquier etapa de indexación o recuperación.
- Deben ser modelos públicos de HuggingFace con licencia libre (preferible Apache 2.0/MIT/CC BY).
- Criterios de selección: soporte multilingüe (ES/EN/PT), dimensionalidad del vector, longitud máxima de entrada (típ. 512 tokens), desempeño en benchmarks (MTEB/BEIR), licencia, eficiencia computacional.
- Se permite usar **múltiples encoders** en paralelo, cada uno con su propio índice FAISS.

### 2.4 Índice Vectorial FAISS
- Tipos de índice: `IndexFlatL2`/`IndexFlatIP` (exacto), `IndexIVFFlat` (aproximado, basado en clustering), `IndexHNSW` (grafo, aproximado de alta calidad).
- Recomendado para este reto: `IndexFlatIP` con vectores normalizados (equivale a similitud coseno).
- FAISS solo guarda vectores + IDs internos; la metadata se guarda aparte (JSON Lines) y debe mapear exactamente `id interno FAISS ↔ chunk_id`.
- Persistencia: `faiss.write_index()` / `faiss.read_index()`.

### 2.5 Flujo completo de indexación
Documentos ADL → Extracción y limpieza → Chunking → Encoder(s) → Vectores → Índice FAISS + Almacén de metadata.

### 2.6 Grafo de Conocimiento (Bonus, opcional)
- Representación `G = (E, R, T)` de entidades y relaciones tipadas.
- Construcción: NER (reconocimiento de entidades) → RE (extracción de relaciones) → construcción del grafo (NetworkX, Neo4j, RDFLib), conservando trazabilidad a `doc_id`/`chunk_id`.
- Se vincula a la base vectorial para enriquecer la recuperación.

### 2.7 Módulo de Recuperación
- Flujo: consulta en lenguaje natural → mismo encoder del índice → vector de consulta → búsqueda FAISS → recuperación de metadata → top-k fragmentos y documentos.
- Métrica de similitud: **coseno** (equivalente a producto interno si los vectores están normalizados).
- **Prohibido usar modelos generativos** en reranking, filtrado, reformulación de consulta o síntesis de resultados.
- **Combinación de múltiples índices** (si hay varios encoders): CombSUM, CombMNZ, o Reciprocal Rank Fusion (RRF, k₀ típico = 60).
- Integración opcional con el grafo de conocimiento (tratándolo como un índice adicional en la fusión).
- **Agregación a nivel documento:** agrupar chunks por `doc_id`, calcular puntuación agregada (max pooling, suma, o media ponderada), seleccionar top 3.
- Post-filtros permitidos sobre metadata (fenómeno, formato, fecha, idioma) o sobre vectores (umbral mínimo de similitud).

---

## 3. Formato de Salida

- **Fragmento vs. documento:** el fragmento (`chunk_id`) es la unidad mínima indexada; el documento (`doc_id`) es el archivo original. La relevancia del documento se infiere de sus fragmentos.
- Por cada consulta se entregan:
  - **3 documentos** más relevantes (ordenados).
  - **10 fragmentos** más relevantes (ordenados), cada uno ≤ 250 palabras.
- Reglas de las 250 palabras: dividir chunks largos respetando oraciones completas; se puede concatenar chunks cortos adyacentes; si un chunk se divide, todos los sub-fragmentos comparten el mismo `chunk_id` (solo trazabilidad, no emparejamiento).
- **Formato:** archivo `resultados.jsonl` — JSON Lines, exactamente **50 líneas** (una por consulta `q001`–`q050`).
- Esquema por línea: `query_id`, `documents[]` (rank, doc_id — exactamente 3), `fragments[]` (rank, chunk_id, doc_id, text — exactamente 10).

---

## 4. Método de Evaluación

- **Dataset:** 50 consultas en lenguaje natural (`q001`–`q050`), balanceadas entre los 3 fenómenos y 3 idiomas (ES/EN/PT). Ground truth no público, construido manualmente por el equipo organizador.
- **Dos métricas independientes:**
  1. **NDCG@10** (nivel fragmento): mide calidad del ranking de los 10 fragmentos, penalizando errores en posiciones altas. Emparejamiento por contenido textual (`text`), no por `chunk_id`.
  2. **F1@3** (nivel documento): precisión y recall del conjunto de 3 documentos devueltos vs. ground truth. Emparejamiento por campo `fuente`, no por `doc_id` arbitrario.
- **Clasificación:**
  - Tabla A: ranking por NDCG@10.
  - Tabla B: ranking por F1@3.
  - **Leaderboard unificado:** Conteo de Borda — cada equipo recibe `N - posición` puntos en cada tabla; el total decide el ranking final. Desempates: por la otra métrica, y si persiste, por NDCG@10.
- Entregas fuera de plazo o con formato incorrecto no se evalúan.

---

## 5. Proyecto Propuesto — Entregables (Etapa 1)

Un único directorio `entrega/` con:

1. **Base vectorial** (obligatorio):
   - `base_vectorial/encoder_<nombre>/index.faiss` (formato binario estándar FAISS).
   - `base_vectorial/encoder_<nombre>/metadata.jsonl` (un objeto JSON por fragmento, mismo orden que los IDs de FAISS).
   - Una subcarpeta por encoder si se usa más de uno.
   - Grafo opcional: `base_vectorial/grafo/grafo.graphml`.
2. **`resultados.jsonl`** — exactamente 50 líneas, esquema de la Sección 9.
3. **`informe_tecnico.pdf`** (máx. 8 páginas): estrategia de chunking y justificación, encoder(s) y criterios, tipo de índice FAISS, y descripción del grafo si aplica.
4. **`generador.py`** — script reproducible que use el índice, lea las consultas y genere `resultados.jsonl`. Si no es reproducible, se excluye de la evaluación.

### Estructura de directorios esperada
```
entrega/
├── resultados.jsonl
├── generador.py
├── informe_tecnico.pdf
└── base_vectorial/
    ├── encoder_<nombre>/
    │   ├── index.faiss
    │   └── metadata.jsonl
    ├── encoder_<nombre2>/          (si aplica)
    │   ├── index.faiss
    │   └── metadata.jsonl
    └── grafo/                      (bonus, si aplica)
        └── grafo.graphml
```

---

## 6. Puntos Clave a No Olvidar

- ❌ No usar modelos generativos/decoders en ninguna parte del pipeline de indexación o recuperación.
- ✅ Respetar límite de 250 palabras/fragmento y oraciones completas (nunca cortar a mitad de frase).
- ✅ Exactamente 3 documentos y 10 fragmentos por consulta, 50 consultas totales.
- ✅ Mantener correspondencia exacta entre IDs internos de FAISS y `chunk_id`/metadata.
- ✅ El emparejamiento de evaluación es por **contenido** (`text` / `fuente`), no por los IDs internos del equipo.
- ✅ Documentar y justificar todas las decisiones de diseño en el informe técnico (máx. 8 páginas).

<hr style="border: 3px solid #666;">

### Brainstorming - Add here any ideas you have! 
---
### General Requirements 
---
### Methodology 

#### Technology Stack
---
### Contratos de entrada y salida.

- [Salida de las fases de preprocesamiento](https://github.com/Juancabel/AdAstra2026-CATSNebula/wiki/Contrato-de-extracci%C3%B3n-de-texto)
