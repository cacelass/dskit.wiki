# Estructura del proyecto generado

---

## Arbol completo

```
nombre_proyecto/
|
|- main.py                         # Punto de entrada. run_full_pipeline() y try_model()
|- pyproject.toml                  # Dependencias y grupos opcionales por feature
|- Makefile                        # Targets del flujo de trabajo
|- .env.example
|- .copier-answers.yml             # Respuestas del wizard (habilita copier update)
|
|- <project_slug>/                 # Paquete Python principal
|   |- data/make_dataset.py        # Carga pandas + DuckDB (si use_duckdb=true)
|   |- features/build_features.py  # Escalado, codificacion, PCA, split
|   |- models/
|   |   |- train_model.py          # _build_models(), train_models()
|   |   |- predict_model.py        # evaluate_models(), try_model(), explain_models()*
|   |- visualization/visualize.py  # Todas las graficas
|   |- utils/paths.py              # Rutas absolutas del proyecto
|
|- api/                            # solo si use_api=true
|   |- main.py                     # FastAPI: /health /info /predict
|   |- schemas.py                  # Pydantic V2
|
|- tuning/                         # solo si use_optuna=true
|   |- tune_model.py               # Objetivos Optuna + tune_models()
|
|- monitoring/                     # solo si use_monitoring=true
|   |- monitor.py                  # check_drift, check_performance, run_monitoring
|
|- data/
|   |- raw/                        # Datos originales sin modificar
|   |- interim/                    # Transformaciones intermedias
|   |- processed/                  # X_train.csv, X_test.csv, y_train.csv...
|   |- external/
|
|- models/                         # Pesos exportados
|   |- *.joblib                    # Modelos scikit-learn
|   |- *_final.pt                  # Red neuronal (pesos finales)
|   |- *_best.pt                   # Red neuronal (mejores pesos si PATIENCE > 0)
|   |- artifacts/
|       |- scaler.joblib
|       |- encoders.joblib
|       |- pca.joblib
|       |- target_encoder.joblib
|       |- threshold.joblib
|       |- feature_names.joblib
|       |- best_params_<modelo>.joblib    # solo si use_optuna=true
|
|- reports/
|   |- figures/                    # PNG generados por el pipeline
|   |- monitoring/                 # drift_report.csv + drift_report.html
|   |- resultados_*.csv            # Metricas comparativas
|   |- tuning_results.csv          # Resultados Optuna (si use_optuna=true)
|
|- tests/
|   |- conftest.py                 # Fixtures adaptadas al task_type
|   |- test_train_model.py
|   |- test_predict_model.py
|   |- test_build_features.py
|   |- test_make_dataset.py
|   |- test_visualize.py
|   |- test_api.py                 # solo si use_api=true
|   |- test_tuning.py              # solo si use_optuna=true
|   |- test_monitoring.py          # solo si use_monitoring=true
|
|- notebooks/
|   |- 0-0-DescargaDatos.ipynb
|   |- 0-1-ProcesamientoDatos.ipynb
|   |- 0-2-Ejecucion.ipynb
|
|- ayuda/README.md                 # Referencia rapida de comandos
```

`*` Solo presente si la opcion correspondiente esta activada.

---

## Archivos clave

### `main.py`

Tres funciones principales:

- `run_full_pipeline()` -- ejecuta todo el flujo en orden
- `try_model()` -- modo interactivo: introduce tus features y el modelo predice
- `main()` -- menu: elegir entre pipeline (0) o probar el modelo (1)

Edita las constantes de configuracion:

```python
DATA_FILE   = 'dataset.csv'
TARGET_COL  = 'target'
TEST_SIZE   = 0.2
SCALER_TYPE = 'standard'
USE_PCA     = None          # None | 0.95 | int
OPTUNA_TRIALS = 30          # si use_optuna=true
```

### `predict_model.py` -- `try_model()`

Carga automaticamente los artefactos guardados en `models/artifacts/`:

1. Lista los modelos disponibles en `models/`
2. Pide al usuario introducir el valor de cada feature
3. Aplica el mismo preprocesado del entrenamiento (scaler, encoders, PCA)
4. Predice y muestra:
   - **Clasificacion**: prediccion, probabilidades y clase original decodificada
   - **Regresion**: valor numerico predicho

---

## Artefactos persistidos

| Archivo | Contenido |
|---|---|
| `scaler.joblib` | Scaler ajustado en train |
| `encoders.joblib` | LabelEncoders de features categoricas |
| `target_encoder.joblib` | LabelEncoder del target (si era categorico) |
| `pca.joblib` | PCA ajustado en train |
| `threshold.joblib` | Umbral de decision optimo (clasificacion binaria) |
| `feature_names.joblib` | Nombres de features en el orden correcto |
| `best_params_<modelo>.joblib` | Mejores hiperparametros de Optuna |
| `<modelo>.joblib` | Modelo entrenado (supervisado/hibrido) |
| `<nn_model>_final.pt` | Pesos finales de la red neuronal |
| `<nn_model>_best.pt` | Mejores pesos (si PATIENCE > 0) |

---

## `.copier-answers.yml`

Generado en la raiz del proyecto. Permite actualizar con:

```bash
cd mi_proyecto
copier update --trust
```

No borrar si quieres poder actualizar.