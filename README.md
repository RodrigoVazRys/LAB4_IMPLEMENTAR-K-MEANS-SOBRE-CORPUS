# Lab 4 — Descubrimiento de Temas con K-Means · NLP

**Minería de Datos · Unidad 2 · SEMANA 5 — SESIÓN 2 · UPCh 2026A**

---

## Descripción

Clustering no supervisado sobre vectores TF-IDF del corpus chiapaneco:
- Construcción de la **matriz documento × término** (TF-IDF)
- **Normalización L2** para agrupar por similitud coseno
- **K-Means desde cero** implementado con NumPy
- **Método del codo** (inercia) y **coeficiente de silueta** para elegir k
- **Interpretación temática** de cada cluster por los términos de mayor peso en el centroide
- **Análisis del documento mal agrupado** y conexión con embeddings semánticos

---

## Requisitos previos

- Python 3.11 instalado y en el PATH
- `corpus_procesado.json` del Lab 1 en esta carpeta
- Git Bash **o** CMD (símbolo del sistema)

---

## Setup del entorno (una sola vez)

### Git Bash

```bash
# 1. Crear el entorno virtual
python -m venv .venv

# 2. Activarlo
source .venv/Scripts/activate

# 3. Instalar dependencias
pip install -r requirements.txt
```

### CMD (Símbolo del sistema)

```cmd
:: 1. Crear el entorno virtual
python -m venv .venv

:: 2. Activarlo
.venv\Scripts\activate.bat

:: 3. Instalar dependencias
pip install -r requirements.txt
```

---

## Iniciar JupyterLab

```bash
source .venv/Scripts/activate   # Git Bash
jupyter lab Lab4_KMeans_Clustering.ipynb
```

---

## Archivos del proyecto

| Archivo | Descripción |
|---|---|
| `Lab4_KMeans_Clustering.ipynb` | Notebook principal con todos los TODOs resueltos |
| `corpus_procesado.json` | Corpus tokenizado del Lab 1 (cópialo aquí) |
| `requirements.txt` | Dependencias del entorno virtual |
| `AI_USAGE.md` | Declaración de uso de IA (honestidad académica) |
| `README.md` | Este archivo |
| `elbow_silhouette.png` | Gráfica generada: curvas de codo y silueta |

---

## Conceptos clave implementados

- **Matriz TF-IDF** documento × término (densa, con NumPy)
- **Normalización L2**: equivalencia con similitud coseno en K-Means
- **K-Means desde cero**: E-step (asignación) + M-step (actualización de centroides)
- **Inercia** (WCSS): métrica de compacidad para el método del codo
- **Coeficiente de silueta** (sklearn): calidad de separación de clusters
- **Interpretación semántica** por términos top del centroide
- **Análisis de fallo** de TF-IDF vs embeddings

---

## Desactivar el entorno virtual

```bash
deactivate
```
