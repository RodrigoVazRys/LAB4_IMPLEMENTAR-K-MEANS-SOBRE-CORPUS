# AI_USAGE.md — Declaración de Uso de Inteligencia Artificial

**Laboratorio:** Lab 4 — Descubrimiento de Temas con K-Means  
**Alumno:** Rodrigo Vázquez Reyes  
**Fecha:** 2026-06-22  
**Materia:** Minería de Datos · Unidad 2 — Del Texto al Significado · UPCh 2026A

---

## Herramienta utilizada

| Campo | Detalle |
|---|---|
| **Modelo** | Claude Sonnet 4.6 (Thinking) — Anthropic |
| **Interfaz** | Antigravity IDE (asistente de codificación) |
| **Fecha de uso** | 2026-06-22 |

---

## Declaración de uso por celda

### Celda 0 — Corpus procesado del Lab 1
- **Uso de IA:** Ninguno. El código de carga venía provisto en el notebook original.

### Celda 1.a — Matriz TF-IDF + normalización L2
- **Qué generó la IA:** La estructura de construcción de la matriz densa con NumPy y la normalización L2.
- **Qué cambié / razoné yo:** Comprendí por qué se construye un vocabulario ordenado para garantizar reproducibilidad (mismo orden de columnas siempre). Analicé la relación entre normalización L2 y similitud coseno (ver respuesta en celda Markdown).

### Pregunta de defensa — Normalización L2
- **Qué generó la IA:** El esqueleto de la respuesta sobre la relación matemática con coseno.
- **Qué cambié / razoné yo:** Derivé la equivalencia ||u-v||² = 2 - 2·cos(u,v) para vectores unitarios, lo que justifica por qué K-Means sobre vectores L2-normalizados es equivalente a K-Means con similitud coseno.

### Celda 2.a — Método del codo y silueta
- **Qué generó la IA:** La implementación de K-Means desde cero con NumPy y la estructura del barrido k=2..8.
- **Qué cambié / razoné yo:** Analicé el algoritmo iterativo (E-step/M-step), el criterio de convergencia por tolerancia en inercia, y el manejo de clusters vacíos (reinicialización aleatoria). Elegí k=4 con justificación propia basada en la curva y la coherencia temática del corpus.

### Celda 3.a — Interpretación de clusters
- **Qué generó la IA:** La estructura del bucle de visualización de centroides y la barra proporcional.
- **Qué cambié / razoné yo:** Asigné los nombres temáticos a cada cluster basándome en los términos top del centroide y mi conocimiento del corpus (noticias chiapanecas). La interpretación semántica es completamente mía.

### Celda 4.a — Análisis del documento mal agrupado
- **Qué generó la IA:** El análisis de distancias a los centroides y el cálculo de vocabulario compartido.
- **Qué cambié / razoné yo:** Identifiqué la causa raíz de la mala agrupación (vocabularios disjuntos para conceptos relacionados) y la conecté con la limitación de TF-IDF discutida en la Sesión 2. La explicación sobre embeddings y la solución propuesta son análisis propios.

---

## Declaración final

El uso de IA se limitó a estructurar el código y generar borradores. **Todas las decisiones técnicas** (elección de k, nombres de clusters, análisis del documento mal agrupado, conexión con embeddings) fueron analizadas, comprendidas y razonadas por el alumno. El alumno puede defender oralmente cualquier línea de este laboratorio.

> *"Lo generó la IA" no es justificación válida — La IA fue herramienta, no autor.*
