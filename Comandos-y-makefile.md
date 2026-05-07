# Comandos y Makefile
 
Todos los comandos del proyecto están disponibles con `make`. Ejecuta `make help` dentro del proyecto generado para ver la referencia rápida.
 
---
 
## Referencia completa
 
### Entorno
 
| Comando | Descripción |
|---|---|
| `make setup` | Instala dependencias core + dev + extras del tipo ML |
| `make install-deps` | Solo dependencias del tipo ML (sin dev) |
| `make info` | Muestra versiones de Python y paquetes instalados |
 
### Pipeline de datos y modelos
 
| Comando | Descripción |
|---|---|
| `make data` | Ejecuta `make_dataset.py` — carga y limpieza |
| `make features` | Ejecuta `build_features.py` — preprocesado y split |
| `make train` | Ejecuta `train_model.py` — entrena y guarda modelos |
| `make predict` | Ejecuta `predict_model.py` — métricas y figuras |
| `make run` | `main.py` completo — equivale a data + features + train + predict |
 
### Calidad de código
 
| Comando | Descripción |
|---|---|
| `make test` | `pytest -v` — ejecuta todos los tests |
| `make smoke` | Solo tests marcados con `@pytest.mark.smoke` — verificación rápida |
| `make lint` | `ruff check` — análisis estático sin modificar |
| `make format` | `ruff format` — aplica formato automáticamente |
 
### Rendimiento
 
| Comando | Descripción |
|---|---|
| `make profile` | Ejecuta `main.py` con cProfile, genera `reports/profile.prof` |
 
Visualizar el perfil:
 
```bash
make profile
uv run snakeviz reports/profile.prof
```
 
### Jupyter
 
| Comando | Descripción |
|---|---|
| `make lab` | Lanza JupyterLab en `localhost:8888` |
| `make notebook` | Lanza Jupyter Notebook en `localhost:8888` |
 
### Monitorización *(según configuración)*
 
| Comando | Condición | Descripción |
|---|---|---|
| `make tb` | `ml_type: redes_neuronales` | TensorBoard en `localhost:6006` |
| `make mlflow` | `use_mlflow: true` | MLflow UI en `localhost:5000` |
 
### Documentación
 
| Comando | Descripción |
|---|---|
| `make docs` | `sphinx-apidoc` + build HTML en `docs/build/html/` |
 
### Limpieza
 
| Comando | Descripción |
|---|---|
| `make clean` | Elimina `__pycache__` y cachés de pytest/ruff |
| `make clean-models` | Elimina `.joblib` y `.pt` de `models/` |
| `make clean-figures` | Elimina figuras PNG de `reports/figures/` |
| `make clean-all` | Todo lo anterior |
 
---
 
## Comandos `uv` frecuentes
 
```bash
# Activar el entorno virtual
source .venv/bin/activate
 
# Instalar dependencias (tras clonar o cambiar pyproject.toml)
uv sync --extra dev --extra <ml_type>
 
# Instalar una dependencia nueva y añadirla al proyecto
uv add nombre-paquete
 
# Instalar solo en dev
uv add --dev nombre-paquete
 
# Ejecutar sin activar el entorno
uv run python main.py
uv run pytest tests/
```
 
### Extras disponibles
 
Los grupos de dependencias se instalan con `--extra`:
 
| Extra | Contenido |
|---|---|
| `dev` | pytest, pytest-cov, ruff, snakeviz, sphinx, jupyter |
| `supervisado` | scikit-learn, shap, xgboost, lightgbm |
| `no_supervisado` | scikit-learn, umap-learn |
| `redes_neuronales` | torch, torchvision, tensorboard |
| `hibrido` | scikit-learn, umap-learn, xgboost, lightgbm |
| `mlflow_tracking` | mlflow |
 
---
 
## Flujo de trabajo típico
 
```bash
# 1. Activar entorno
source .venv/bin/activate
 
# 2. Colocar dataset
cp /ruta/a/mi/dataset.csv .
 
# 3. Ajustar configuracion en main.py
#    DATA_FILE, TARGET_COL, SCALER_TYPE, TEST_SIZE, USE_PCA
 
# 4. Explorar datos
make lab
# Abrir notebooks/0-0-...-DescargaDatos.ipynb
 
# 5. Ejecutar pipeline completo
make run
 
# 6. Revisar resultados
#    reports/resultados_*.csv  (metricas comparativas)
#    reports/figures/          (graficas generadas)
 
# 7. Iterar
make clean-models   # limpiar modelos anteriores
make run            # re-entrenar con cambios
```
 
