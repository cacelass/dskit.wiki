# Comandos y Makefile

Todos los comandos disponibles con `make help` dentro del proyecto generado.

---

## Referencia completa

### Entorno

| Comando | Descripcion |
|---|---|
| `make setup` | Instala dependencias core + dev + extras del tipo ML |
| `make install-deps` | Solo dependencias del tipo ML (sin dev) |
| `make info` | Muestra versiones de Python y paquetes instalados |

### Pipeline de datos y modelos

| Comando | Descripcion |
|---|---|
| `make data` | Ejecuta `make_dataset.py` -- carga y limpieza |
| `make features` | Ejecuta `build_features.py` -- preprocesado y split |
| `make train` | Ejecuta `train_model.py` -- entrena y guarda modelos |
| `make predict` | Ejecuta `predict_model.py` -- metricas y figuras |
| `make run` | `main.py` completo (data + features + tune? + train + predict) |

### Calidad de codigo

| Comando | Descripcion |
|---|---|
| `make test` | `pytest -v` -- ejecuta todos los tests |
| `make smoke` | Solo tests marcados con `@pytest.mark.smoke` |
| `make lint` | `ruff check` -- analisis estatico sin modificar |
| `make format` | `ruff format` -- aplica formato automaticamente |

### Rendimiento

| Comando | Descripcion |
|---|---|
| `make profile` | `cProfile` de `main.py` -- genera `reports/profile.prof` |

### Jupyter

| Comando | Descripcion |
|---|---|
| `make lab` | JupyterLab en `localhost:8888` |
| `make notebook` | Jupyter Notebook en `localhost:8888` |

### Opcionales (segun configuracion)

| Comando | Condicion | Descripcion |
|---|---|---|
| `make monitor` | `use_monitoring=true` | Drift detection y performance report |
| `make tune` | `use_optuna=true` | HPO con Optuna (OPTUNA_TRIALS trials por modelo) |
| `make serve` | `use_api=true` | FastAPI en `localhost:8000` (docs en `/docs`) |
| `make query` | `use_duckdb=true` | Shell DuckDB interactivo sobre `data/raw/` |
| `make tb` | `redes_neuronales` | TensorBoard en `localhost:6006` |
| `make mlflow` | `use_mlflow=true` | MLflow UI en `localhost:5000` |

### Documentacion

| Comando | Descripcion |
|---|---|
| `make docs` | `sphinx-apidoc` + build HTML en `docs/build/html/` |

### Limpieza

| Comando | Descripcion |
|---|---|
| `make clean` | Elimina `__pycache__` y caches de pytest/ruff |
| `make clean-models` | Elimina `.joblib` y `.pt` de `models/` |
| `make clean-figures` | Elimina figuras PNG de `reports/figures/` |
| `make clean-all` | Todo lo anterior |

---

## Comandos `uv` frecuentes

```bash
# Activar el entorno virtual
source .venv/bin/activate

# Instalar dependencias
uv sync --extra dev --extra supervisado

# Con features opcionales
uv sync --extra dev --extra supervisado --extra api --extra optuna

# Instalar una dependencia nueva
uv add nombre-paquete

# Ejecutar sin activar el entorno
uv run python main.py
uv run pytest tests/
```

### Extras disponibles

| Extra | Contenido |
|---|---|
| `dev` | pytest, pytest-cov, ruff, snakeviz, sphinx, jupyter |
| `supervisado` | scikit-learn, shap (si use_shap), xgboost, lightgbm |
| `no_supervisado` | scikit-learn, umap-learn |
| `redes_neuronales` | torch, torchvision, tensorboard, polars, pyarrow |
| `hibrido` | scikit-learn, umap-learn, xgboost, lightgbm |
| `mlflow_tracking` | mlflow |
| `api` | fastapi, uvicorn, pydantic>=2.0, httpx |
| `optuna` | optuna, optuna-dashboard |
| `duckdb` | duckdb, pyarrow |

---

## Flujo de trabajo tipico

```bash
# 1. Activar entorno
source .venv/bin/activate

# 2. Colocar dataset
cp /ruta/a/mi/dataset.csv .

# 3. Ajustar configuracion en main.py
#    DATA_FILE, TARGET_COL, SCALER_TYPE, TEST_SIZE, USE_PCA

# 4. Explorar datos
make lab

# 5. (Opcional) Optimizar hiperparametros
make tune

# 6. Ejecutar pipeline completo
make run

# 7. Revisar resultados
#    reports/resultados_*.csv    (metricas comparativas)
#    reports/figures/            (graficas generadas)

# 8. Probar el modelo con tus datos
python main.py
# Elegir opcion 1

# 9. Iterar
make clean-models
make run
```