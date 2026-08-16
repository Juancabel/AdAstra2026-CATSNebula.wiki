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

---

Si quieres, puedo convertir esta misma sección en una versión aún más “wiki style” con formato de página de proyecto, por ejemplo:
- “Objetivo”
- “Arquitectura”
- “Flujo de trabajo”
- “Módulos”
- “Evidencia”
- “Uso”
- “Mantenimiento / extensiones futuras”