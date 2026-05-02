# Estructura del proyecto generado
 
Tras ejecutar `copier copy`, obtienes un proyecto con esta estructura. Los archivos marcados con `*` varían según las opciones elegidas en el wizard.
 
---
 
## Árbol completo
 
```
nombre_proyecto/
│
├── main.py                        # Punto de entrada. Ejecutar: python main.py
├── pyproject.toml                 # Dependencias y metadata del paquete
├── Makefile                       # Targets del flujo de trabajo
├── .env.example                   # Variables de entorno de ejemplo
├── .copier-answers.yml            # Respuestas del wizard (permite copier update)
│
├── <project_slug>/                # Paquete Python principal
│   ├── __init__.py
│   ├── data/
│   │   ├── __init__.py
│   │   └── make_dataset.py        # Carga y limpieza del dataset
│   ├── features/
│   │   ├── __init__.py
│   │   └── build_features.py      # Escalado, codificación, PCA, preparación
│   ├── models/
│   │   ├── __init__.py
│   │   ├── train_model.py         # _build_models(), train_models()
│   │   └── predict_model.py       # evaluate_models(), explain_models()*
│   ├── visualization/
│   │   ├── __init__.py
│   │   └── visualize.py           # Todas las funciones de gráficas
│   └── utils/
│       ├── __init__.py
│       └── paths.py               # Rutas absolutas del proyecto
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py                # Fixtures adaptadas al task_type
│   ├── test_make_dataset.py
│   ├── test_build_features.py
│   ├── test_train_model.py        # Condicionado al modelo activo
│   ├── test_predict_model.py
│   ├── test_proba.py              # Solo clasificación
│   ├── test_paths.py
│   └── test_visualize.py
│
├── notebooks/
│   ├── 0-0-<autor>-DescargaDatos.ipynb
│   ├── 0-1-<autor>-ProcesamientoDatos.ipynb
│   └── 0-2-<autor>-Ejecucion.ipynb     # Celdas adaptadas al ml_type
│
├── data/
│   ├── raw/                       # Datos originales sin modificar
│   ├── interim/                   # Transformaciones intermedias
│   ├── processed/                 # Datos listos para modelar
│   └── external/                  # Fuentes externas
│
├── models/                        # Pesos exportados (.joblib, .pt*)
├── reports/
│   ├── figures/                   # Imágenes PNG generadas por el pipeline
│   └── resultados_*.csv           # Métricas comparativas
│
├── ayuda/
│   └── README.md                  # Referencia rápida de comandos y modelos
│
├── docs/                          # Documentación Sphinx
│   └── source/
│       ├── conf.py
│       └── index.rst
│
└── references/                    # Papers, notas metodológicas
```
 
`*` Solo presente si la opción correspondiente está activada.
 
---
 
## Archivos clave
 
### `main.py`
 
Punto de entrada del pipeline. Contiene:
- Constantes de configuración (`DATA_FILE`, `TARGET_COL`, `TEST_SIZE`, etc.)
- `run_full_pipeline()` — ejecuta todo el flujo en orden
- `main()` — modo interactivo: pipeline completo (0) o probar modelo entrenado (1)
Edita las constantes de la sección de configuración para adaptarlo a tu dataset.
 
### `<project_slug>/data/make_dataset.py`
 
Función `load_data(filepath)`. Carga el CSV y aplica limpieza básica. Adaptar para fuentes distintas (base de datos, API, Parquet...).
 
### `<project_slug>/features/build_features.py`
 
Función `preprocess_data(...)`. Incluye:
- Escalado (`StandardScaler` o `MinMaxScaler`)
- Codificación de variables categóricas
- PCA opcional
- Split train/test con `random_state` fijo
- **Bloque de datos de usuario**: sección dedicada para transformar inputs personalizados con las mismas transformaciones del entrenamiento
Los artefactos de transformación se persisten en `models/` como `.joblib` (`scaler.joblib`, `encoders.joblib`, `pca.joblib`) para reproducibilidad.
 
### `<project_slug>/models/train_model.py`
 
Función `_build_models()` — crea el diccionario de modelos activos.
Función `train_models(...)` — entrena con validación cruzada.
 
Cada modelo está condicionado: si elegiste `model_type != "todos"`, solo existe ese modelo en el código (import, docstring, instanciación y tests).
 
### `<project_slug>/models/predict_model.py`
 
- `evaluate_models(...)` — calcula métricas, genera figuras y CSV de resultados
- `test_model()` — carga el modelo entrenado y lo prueba con nuevos datos
- `explain_models(...)` — genera gráficos SHAP *(solo si `use_shap=true`)*
- `find_best_threshold(...)` — bloque comentado para optimizar umbral en clasificación binaria
### `<project_slug>/utils/paths.py`
 
Define todas las rutas del proyecto usando `.here` para que sean absolutas independientemente del directorio de trabajo:
 
```python
from proyecto.utils.paths import (
    DATA_DIR,
    RAW_DATA_DIR,
    PROCESSED_DATA_DIR,
    MODELS_DIR,
    REPORTS_DIR,
    FIGURES_DIR,
    ARTIFACTS_DIR,   # scaler, encoders, pca, threshold
    RUNS_DIR,        # TensorBoard logs (redes_neuronales)
)
```
 
---
 
## Artefactos persistidos
 
El pipeline guarda artefactos `.joblib` para reproducibilidad entre entornos:
 
| Archivo | Contenido |
|---|---|
| `models/scaler.joblib` | Scaler ajustado en train |
| `models/encoders.joblib` | Encoders de variables categóricas |
| `models/pca.joblib` | PCA ajustado en train (si `USE_PCA` ≠ None) |
| `models/threshold.joblib` | Umbral de decisión óptimo |
| `models/<modelo>.joblib` | Modelo entrenado (supervisado/híbrido) |
| `models/<nn_model>_final.pt` | Pesos de la red neuronal |
| `models/checkpoint-N.pt` | Checkpoints cada N epochs |
 
---
 
## `.copier-answers.yml`
 
Generado automáticamente en la raíz del proyecto con las respuestas del wizard. Permite actualizar el proyecto en el futuro con:
 
```bash
copier update --trust
```
 
**No borrar este archivo** si quieres poder actualizar.
