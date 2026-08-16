## Resumen ejecutivo

Se implementó un MVP de grafo de conocimiento para complementar la base vectorial del proyecto y reforzar la trazabilidad semántica de los resultados. La idea central fue:

- extraer relaciones de tipo sujeto-relación-objeto a partir de los chunks reales,
- construir un grafo dirigido con nodos de entidades y aristas con evidencia textual,
- guardar la salida en formato GraphML para análisis posterior,
- conectar este grafo con el pipeline de recuperación para reforzar el ranking documental,
- y exportar evidencia semántica paralela por consulta como artefacto de trazabilidad.

Este cambio no reemplaza la base vectorial; la complementa.

---

## Archivos añadidos y modificados

### 1) `knowledge_graph.py`
Este archivo concentra la lógica principal del grafo.

Incluye:
- extracción de tripletas por heurística textual,
- construcción del grafo a partir de chunks JSONL,
- trazabilidad por `doc_id` y `chunk_id`,
- serialización GraphML,
- carga del grafo desde disco,
- utilidades para relacionar entidades con documentos.

Funciones principales:
- `extract_triplets_from_text(...)`
- `build_graph_from_chunks(...)`
- `load_chunks_from_jsonl(...)`
- `save_graph(...)`
- `load_graph(...)`

Características clave:
- usa NetworkX para manejar el grafo dirigido,
- conserva la evidencia de cada arista,
- permite seguir el origen de cada relación hasta el chunk concreto que la generó,
- facilita la exportación a `grafo.graphml`.

---

### 2) `build_knowledge_graph.py`
Script de construcción del grafo desde entradas reales.

Funcionalidad:
- acepta `chunks.jsonl` o un archivo de documentos,
- reutiliza la lógica del chunker si corresponde,
- genera el grafo GraphML,
- exporta tripletas en JSONL,
- crea la carpeta de salida cuando no existe,
- tiene fallback demo para que el pipeline no falle si aún no existe el corpus completo.

Salida esperada:
- `grafo.graphml`
- `tripletas.jsonl`

---

### 3) `generador.py`
Se reforzó la integración con el pipeline de recuperación.

Cambios introducidos:
- carga opcional del grafo desde `grafo.graphml`
- boost mínimo de ranking documental basado en entidades relevantes de la consulta
- anexado de evidencia del grafo al fragmento final
- creación de un sidecar de evidencia semántica por consulta

Funciones nuevas:
- `cargar_grafo(...)`
- `doc_ids_relacionados_por_consulta(...)`
- `grafo_evidencia_para_doc(...)`
- `generar_evidencia_consulta(...)`
- `construir_fragmentos(...)` reforzado

Beneficio:
- el grafo ya no solo aporta estructura semántica, tampoco solo modifica el orden de documentos, sino que también deja evidencia explícita de la relación que el sistema detectó y que apoyó la decisión de recuperación.

---

### 4) `corrida_grafo.py`
Nuevo pipeline ejecutable de una sola línea.

Qué hace:
- construye el grafo desde chunks reales o desde un conjunto demo,
- exporta GraphML y tripletas,
- si existe el índice real, ejecuta el generador de resultados,
- guarda la evidencia del grafo por consulta.

Uso:
```bash
python scripts/corrida_grafo.py
```

Modo sin generador:
```bash
python scripts/corrida_grafo.py --sin-generador
```

---

### 5) `test_knowledge_graph.py`
Se agregaron pruebas para cubrir la nueva capa semántica y evitar regresiones.

Cobertura:
- extracción de relaciones relevantes,
- trazabilidad `doc_id` y `chunk_id`,
- serialización GraphML,
- integración de evidencia del grafo en fragmentos,
- sidecar de evidencia por consulta.

---

## Qué se añadió al modelo de recuperación

La integración principal fue esta:

1. El grafo se construye sobre chunks reales y mantiene relaciones entre entidades.
2. La consulta se compara con entidades del grafo.
3. Si hay coincidencias, se promueven documentos vinculados a esas entidades.
4. Además, cada fragmento final puede incluir una evidencia textual del grafo.
5. Se exporta un artefacto paralelo con la estructura semántica por consulta.

Esto da dos capas de explicación:
- una de ranking documental,
- otra de trazabilidad y justificación.

---

## Estructura de salida

La salida real del grafo se dejó en:

- `grafo.graphml`
- `tripletas.jsonl`

La evidencia y trazabilidad del pipeline quedó en:

- entrega/base_vectorial/grafo/evidencia_consultas.jsonl

La salida de búsqueda quedó en:

- `resultados.jsonl`

---

## Ejemplo de estructura de evidencia

El sidecar por consulta tiene estructura tipo:

```json
{
  "query_id": "q001",
  "query_text": "Estados Unidos",
  "documents": [
    {"rank": 1, "doc_id": "F1-AIINDEX-001"}
  ],
  "fragments": [
    {
      "rank": 1,
      "chunk_id": "F1-AIINDEX-001_c000",
      "doc_id": "F1-AIINDEX-001",
      "text": "..."
    }
  ],
  "graph_evidence": [
    {
      "rank": 1,
      "doc_id": "F1-AIINDEX-001",
      "graph_evidence": [
        {
          "subject": "Estados Unidos",
          "relation": "desarrolla",
          "object": "sistemas autónomos",
          "evidence": "Estados Unidos desarrolla sistemas autónomos..."
        }
      ]
    }
  ]
}
```

Esto permite reconstruir por qué el sistema relacionó una consulta con un documento, más allá del simple score vectorial.

---

## Diseño de decisión

Se optó por un MVP ligero por dos razones:

1. no reemplazar la arquitectura vectorial existente,
2. mantener la trazabilidad y mejorar la capacidad explicativa sin introducir una dependencia heavy de NLP industrial.

Por eso:
- la extracción no intenta ser un extractor completo de conocimiento,
- usa reglas lingüísticas simples y robustas,
- pero conserva metadatos que permiten escalar luego a un extractor más potente.

En otras palabras, el grafo es una capa de evidencia y explicación, no el motor principal del sistema.

---

## Validación y evidencia de que funciona

Se ejecutó la suite completa del proyecto y quedó verificada:

```bash
python -m pytest -q
```

Resultado verificado:
- 87 pruebas pasadas
- 0 fallos

Además, la pipeline del grafo quedó ejecutada con éxito:

```bash
python scripts/corrida_grafo.py --sin-generador
```

Resultado verificado:
- grafo construido correctamente
- GraphML y tripletas exportados
- pipeline finalizada sin errores

---

## Estado final

El repo quedó en una posición donde:
- hay un MVP de grafo funcional,
- está integrado con el pipeline de recuperación,
- genera artefactos reales bajo la carpeta de entrega,
- y añade trazabilidad semántica para cada consulta.

Esto deja el proyecto preparado para:
- análisis manual posterior,
- refinamiento del extractor de relaciones,
- integración con un modelo de conocimiento más avanzado,
- y generación de explicabilidad más sólida para la entrega final.


***
##Para el Doc:
## Decisiones tomadas

### 1) Elegimos un grafo como capa complementaria, no como reemplazo de la base vectorial
La recuperación principal sigue siendo vectorial con FAISS y embeddings BGE-M3. El grafo no reemplaza esa parte del sistema; añade una segunda capa de evidencia semántica y trazabilidad.

Razón:
- la base vectorial es muy efectiva para recuperación por similitud,
- el grafo aporta explicabilidad y relaciones explícitas entre entidades,
- esto reduce el riesgo de depender de un único mecanismo de ranking.

---

### 2) Se usó un MVP de extracción basado en reglas, no un extractor NER/LLM de producción
La extracción de tripletas se hizo con patrones de relaciones y heurísticas sobre texto en español.

Razón:
- evita dependencias pesadas o costosas,
- permite trabajar con chunks reales del repositorio sin bloquear la entrega,
- deja una base funcional y trazable que puede evolucionar a un extractor más sofisticado.

Se priorizó:
- robustez,
- simplicidad,
- trazabilidad por documento y chunk.

---

### 3) Se preservó la trazabilidad por documento y chunk en cada arista
Cada arista del grafo conserva:
- `doc_id`
- `chunk_id`
- `evidence`
- `relation`

Razón:
- permite reconstruir el origen exacto de una relación,
- ayuda a explicar por qué un documento fue relevante para una consulta,
- evita que el grafo sea solo una estructura abstracta sin vínculo con el corpus.

---

### 4) Se mantuvo la salida del reto intacta y se añadió evidencia como artefacto paralelo
La salida principal `resultados.jsonl` conserva el esquema requerido por la competencia.

La evidencia del grafo no reemplaza ese esquema; se exporta como sidecar:
- `entrega/base_vectorial/grafo/evidencia_consultas.jsonl`

Razón:
- se cumple el criterio del reto,
- se mejora la explicabilidad sin romper la validación,
- el pipeline sigue siendo compatible con la entrega oficial.

---

### 5) Se implementó un fallback demo cuando no existen chunks reales
El script de construcción del grafo intenta usar `data/chunks.jsonl`, pero si no existe, usa un dataset demo.

Razón:
- permite ejecutar la pipeline en entornos incompletos,
- evita bloqueos por falta de corpus,
- mantiene la funcionalidad de la integración incluso antes de tener la base completa.

---

### 6) Se usó un boost leve del grafo en el ranking documental
El grafo influye en el ranking documental, pero solo como una pequeña señal adicional.

Razón:
- no queremos romper el comportamiento comprobado del baseline vectorial,
- se mejora la relevancia cuando coinciden entidades semánticas,
- la priorización principal sigue siendo la similitud vectorial.

---

### 7) Se decidió exportar GraphML y tripletas JSONL como artefactos operativos
El grafo se guarda en dos formatos:
- GraphML para visualización y análisis de grafos,
- JSONL de tripletas para inspección programática y compatibilidad.

Razón:
- uno es útil para herramientas de grafos,
- el otro es más fácil de integrar en pipelines y auditorías.

---

### 8) Se priorizó la reproducibilidad del pipeline
Se añadió una ruta de ejecución unificada:
- `python scripts/corrida_grafo.py`

Razón:
- permite repetir la construcción del grafo y exportar evidencia con un único comando,
- facilita la validación y futura automatización,
- mantiene el proceso claro para el equipo.

---

### 9) Se validó con pruebas reales del proyecto
Se agregaron pruebas para afirmar:
- extracción de relaciones,
- trazabilidad documental,
- serialización del grafo,
- evidencia del grafo en fragmentos,
- estructura del artefacto paralelo.

Razón:
- reducir regresiones,
- asegurar que la nueva capa semántica no rompa la base existente,
- dejar evidencia técnica de que la integración funciona.


***
##Versión final del grafo
## Grafo de conocimiento y recuperación reforzada

Se implementó una capa adicional de grafo de conocimiento para complementar la base vectorial y mantener la trazabilidad semántica de los resultados entregados. La idea central es que el grafo no reemplaza al índice FAISS ni se vuelve el motor principal de la recuperación: funciona como capa de evidencia, expansión de candidatos y explicación del ranking.

### Qué se añadió

- `knowledge_graph.py`
  - Extracción de entidades mínimas con normalización de nombres.
  - Detección de países, organizaciones, tecnologías y eventos.
  - Construcción de grafo orientado con nodos tipo entidad y aristas tipo relación.
  - Preservación de `doc_id`, `chunk_id` y evidencia textual en cada arista.
  - Exportación a GraphML y a tripletas JSONL para inspección y diagnóstico.

- `build_knowledge_graph.py`
  - Script de construcción reutilizable a partir de chunks reales.
  - Fallback con chunks demo si el corpus real aún no está disponible.
  - Salida bajo `entrega/base_vectorial/grafo/`.

- `entrega/generador.py`
  - Recuperación de entidades en la query.
  - Búsqueda de vecinos del grafo por relación semántica.
  - Fusión de documentos vectoriales + candidatos del grafo usando RRF (Reciprocal Rank Fusion).
  - Generación de evidencia complementaria por documento con referencias del grafo.
  - Anexo de evidencia del grafo al texto final del fragmento, sin romper el límite duro de 250 palabras.

- `scripts/corrida_grafo.py`
  - Pipeline único para construir el grafo y, opcionalmente, disparar la generación final de resultados.

### Flujo del sistema

1. Se leen los chunks reales desde `chunk.py`/`data/chunks.jsonl`.
2. Se extraen entidades y tripletas del texto.
3. Se arman nodos y aristas con trazabilidad por documento y chunk.
4. El grafo se exporta a `entrega/base_vectorial/grafo/grafo.graphml` y `tripletas.jsonl`.
5. La query se analiza para detectar entidades relevantes.
6. Se recuperan vecinos del grafo y se fusionan con los hits de FAISS mediante RRF.
7. El ranking final se mantiene vectorial como base, pero con reforzamiento semántico y evidencia explicativa.

### Por qué esta estrategia cumple el reto

La competencia exige una recuperación que no dependa del grafo como motor principal. En esta solución:

- la base es la recuperación vectorial con FAISS;
- el grafo se usa como fuente adicional de candidatos más relevantes;
- la evidencia del grafo no reemplaza el contenido del chunk sino que lo acompaña;
- la salida sigue respetando el esquema strict de `resultados.jsonl`.

Esto mantiene una arquitectura robusta, reproducible y compatible con la etapa del reto, sin introducir dependencias ajenas ni sesgar el ranking principal.

### Decisiones tomadas

1. Mantener el grafo como capa de explicación y reforzamiento.
   - No se usó un motor de grafos como reemplazo del ranking vectorial.
   - Esto evita un riesgo alto de degradación del score de recuperación documental.

2. Priorizar una extracción mínima pero útil de entidades y relaciones.
   - Se usó un NER/RE determinista basado en patrones y normalización.
   - Es suficiente para detectar dominios clave del reto y para construir evidencia legible.

3. Preservar trazabilidad documental en cada arista.
   - Cada tripleta conserva `doc_id`, `chunk_id` y `evidence`.
   - Esto permite explicar por qué un documento aparece reforzado en el resultado final.

4. Usar RRF para la fusión.
   - El ranking vectorial y los candidatos del grafo viven en escalas distintas, por lo que la fusión por rango es más estable que combinar scores brutos.
   - Es una estrategia simple, determinista y robusta.

5. No romper compatibilidad con el pipeline existente.
   - El generador final mantiene el formato requerido por la entrega y la validación del reto.
   - El grafo queda como capa complementaria, no como requisito crítico del flujo principal.

### Entradas y salidas clave

- Entrada principal: `data/chunks.jsonl`
- Salida del grafo: `entrega/base_vectorial/grafo/grafo.graphml`
- Tripletas: `entrega/base_vectorial/grafo/tripletas.jsonl`
- Evidencia por consulta: `entrega/base_vectorial/grafo/evidencia_consultas.jsonl`
- Output final: `entrega/resultados.jsonl`

### Comandos de uso

```bash
python build_knowledge_graph.py data/chunks.jsonl --output entrega/base_vectorial/grafo/grafo.graphml --triplets entrega/base_vectorial/grafo/tripletas.jsonl
python scripts/corrida_grafo.py --sin-generador
python entrega/generador.py
```

La ejecución del pipeline completo queda lista para usarse con chunks reales y con el índice FAISS del proyecto, con la capa del grafo reforzando la explicación y el ranking sin convertirse en su reemplazo.