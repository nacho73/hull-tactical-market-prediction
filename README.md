
# Hull Tactical Market Prediction (Kaggle) — Estrategia cuantitativa con ML

Este repositorio contiene un notebook para la competición de Kaggle **Hull Tactical Market Prediction** (en curso).  
El objetivo es construir una estrategia de asignación (posición) basada en señales de mercado, optimizando métricas de rendimiento/riesgo (p. ej., Sharpe).

---

## Objetivo del proyecto

Desarrollar un pipeline reproducible para:

- Preparar y transformar datos de series temporales.
- Entrenar modelos de *gradient boosting* (LightGBM / CatBoost) y combinar predicciones (*ensemble*).
- Convertir predicciones en una **regla de decisión** (posición/exposición) con calibración de hiperparámetros (p. ej., `K`, `AMP`).
- Generar el archivo de **submission** siguiendo el formato exigido por Kaggle.

---

## Enfoque técnico (resumen)

- **Series temporales**: tratamiento con ventanas y transformaciones que evitan *data leakage* (no se utiliza información futura para construir features del pasado).
- **Modelos**: LightGBM y CatBoost como base, con combinación/robustez vía múltiples semillas.
- **Regla de trading**: transformación no lineal de la señal para mapearla a una exposición controlada (por ejemplo mediante `tanh`), ajustando `K` (sensibilidad) y `AMP` (amplitud).
- **Reproducibilidad**: diseñado para ejecutarse en el entorno de Kaggle, con salidas en `/kaggle/working`.

---

## Estructura del repositorio

```

.
├── notebooks/
│   └── 01_hull_tactical_fixed_rule_model.ipynb
├── src/
│   ├── **init**.py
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

````

**Nota sobre datos:** este repo **no incluye datasets**. En Kaggle, los datos se montan automáticamente en `/kaggle/input/...`.

---

## Cómo ejecutar

### Kaggle (recomendado)
1. Abrir la página de la competición y crear un **Notebook**.
2. Importar el notebook desde `notebooks/`.
3. En la barra lateral **Add Input**, añadir el dataset/input oficial de la competición.
4. Ejecutar **Run All**.
5. El submission se generará en `/kaggle/working` (según el flujo del notebook).

### Ejecución local (opcional)
Este proyecto está orientado al entorno Kaggle. Para ejecutar en local:
1. Crear entorno e instalar dependencias:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate

   pip install -r requirements.txt
````

2. Disponer de los datos localmente (respetando los términos de Kaggle) y ajustar rutas en el notebook si fuera necesario.
3. Abrir Jupyter:

   ```bash
   jupyter lab
   ```

> Algunas utilidades específicas del runtime de Kaggle pueden no estar disponibles en local. En ese caso, el notebook puede incluir una detección de entorno para desactivar esas partes fuera de Kaggle.

---

## Resultados

* El notebook implementa una estrategia robusta orientada a estabilidad (control de volatilidad/exposición) y evita sesgos típicos de series temporales.
* Para resultados exactos (métricas/posición en leaderboard), consultar el output y logs en Kaggle cuando se ejecute el notebook.

---

## Licencia

Este proyecto se distribuye bajo licencia **MIT**. Ver el archivo `LICENSE`.

