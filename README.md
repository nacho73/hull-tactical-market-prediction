# Hull Tactical Market Prediction (Kaggle) 📈
**Quantitative Strategy with ML / Estrategia cuantitativa con ML**

🇪🇸 **[Versión en Español abajo]**

---

## 🇬🇧 English

### Description
This repository contains a notebook for the ongoing Kaggle competition **Hull Tactical Market Prediction**.

The goal is to build an allocation (position) strategy based on market signals, optimizing risk-adjusted performance metrics (e.g., Sharpe ratio).

### Project Objective
Develop a reproducible pipeline to:
* Prepare and transform time-series data.
* Train gradient boosting models (LightGBM / CatBoost) and combine predictions (ensemble).
* Convert predictions into a decision rule (position/exposure) with hyperparameter calibration (e.g., K, AMP).
* Generate the submission file following Kaggle's required format.

### Technical Approach (Summary)
* **Time Series:** Windowing and transformations that strictly prevent data leakage (no future information is used to build past features).
* **Models:** LightGBM and CatBoost as baselines, with combination/robustness achieved via multiple random seeds.
* **Trading Rule:** Non-linear transformation of the signal to map it to a controlled exposure (e.g., using `tanh`), adjusting `K` (sensitivity) and `AMP` (amplitude).
* **Reproducibility:** Designed to run seamlessly in the Kaggle environment, saving outputs to `/kaggle/working`.

### Repository Structure
```text
.
├── notebooks/
│   └── 01_hull_tactical_fixed_rule_model.ipynb
├── src/
│   ├── __init__.py
│   └── placeholder.py
├── data/
│   ├── raw/         # (empty) Kaggle data is not uploaded to GitHub
│   └── processed/   # (empty)
├── models/          # local artifacts (ignored by git)
├── outputs/         # local artifacts (ignored by git)
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

> **Data Note:** This repo does not include datasets. In Kaggle, the data is automatically mounted in `/kaggle/input/...`.

### How to Run

#### Kaggle (Recommended)
1. Open the competition page and create a new Notebook.
2. Import the notebook from the `notebooks/` folder.
3. In the right sidebar, click **Add Input** and add the official competition dataset.
4. Click **Run All**.
5. The submission file will be generated in `/kaggle/working/` (following the notebook's workflow).

#### Local Execution (Optional)
This project is oriented towards the Kaggle environment. To run it locally:

**1. Create environment and install dependencies:**
```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
```

**2. Prepare the data:** Download the data locally (respecting Kaggle's terms) and adjust the paths in the notebook if necessary.

**3. Launch Jupyter:**
```bash
jupyter lab
```
> *Note: Some specific Kaggle runtime utilities might not be available locally. In that case, the notebook may include environment detection to disable those specific parts outside of Kaggle.*

### Results
* The notebook implements a robust strategy focused on stability (volatility and exposure control) and avoids typical time-series biases.
* For exact results (metrics / leaderboard position), please refer to the output and logs in Kaggle when running the notebook.

### License
This project is distributed under the **MIT** License. See the `LICENSE` file for details.

---

## 🇪🇸 Español

### Descripción
Este repositorio contiene un notebook para la competición de Kaggle **Hull Tactical Market Prediction** (en curso).

El objetivo es construir una estrategia de asignación (posición) basada en señales de mercado, optimizando métricas de rendimiento/riesgo (p. ej., Sharpe).

### Objetivo del proyecto
Desarrollar un pipeline reproducible para:
* Preparar y transformar datos de series temporales.
* Entrenar modelos de gradient boosting (LightGBM / CatBoost) y combinar predicciones (ensemble).
* Convertir predicciones en una regla de decisión (posición/exposición) con calibración de hiperparámetros (p. ej., K, AMP).
* Generar el archivo de submission siguiendo el formato exigido por Kaggle.

### Enfoque técnico (resumen)
* **Series temporales:** tratamiento con ventanas y transformaciones que evitan data leakage (no se utiliza información futura para construir features del pasado).
* **Modelos:** LightGBM y CatBoost como base, con combinación/robustez vía múltiples semillas.
* **Regla de trading:** transformación no lineal de la señal para mapearla a una exposición controlada (por ejemplo mediante `tanh`), ajustando `K` (sensibilidad) y `AMP` (amplitud).
* **Reproducibilidad:** diseñado para ejecutarse en el entorno de Kaggle, con salidas en `/kaggle/working`.

### Estructura del repositorio
```text
.
├── notebooks/
│   └── 01_hull_tactical_fixed_rule_model.ipynb
├── src/
│   ├── __init__.py
│   └── placeholder.py
├── data/
│   ├── raw/         # (vacío) no se suben datos de Kaggle a GitHub
│   └── processed/   # (vacío)
├── models/          # artefactos locales (ignorados por git)
├── outputs/         # artefactos locales (ignorados por git)
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

> **Nota sobre datos:** este repo no incluye datasets. En Kaggle, los datos se montan automáticamente en `/kaggle/input/...`.

### Cómo ejecutar

#### Kaggle (recomendado)
1. Abrir la página de la competición y crear un Notebook.
2. Importar el notebook desde la carpeta `notebooks/`.
3. En la barra lateral **Add Input**, añadir el dataset/input oficial de la competición.
4. Ejecutar **Run All**.
5. El submission se generará en `/kaggle/working/` (según el flujo del notebook).

#### Ejecución local (opcional)
Este proyecto está orientado al entorno Kaggle. Para ejecutar en local:

**1. Crear entorno e instalar dependencias:**
```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
```

**2. Disponer de los datos:** Descargar los datos localmente (respetando los términos de Kaggle) y ajustar rutas en el notebook si fuera necesario.

**3. Abrir Jupyter:**
```bash
jupyter lab
```
> *Nota: Algunas utilidades específicas del runtime de Kaggle pueden no estar disponibles en local. En ese caso, el notebook puede incluir una detección de entorno para desactivar esas partes fuera de Kaggle.*

### Resultados
* El notebook implementa una estrategia robusta orientada a estabilidad (control de volatilidad/exposición) y evita sesgos típicos de series temporales.
* Para resultados exactos (métricas/posición en leaderboard), consultar el output y logs en Kaggle cuando se ejecute el notebook.

### Licencia
Este proyecto se distribuye bajo licencia **MIT**. Ver el archivo `LICENSE`.
