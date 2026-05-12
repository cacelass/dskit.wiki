# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es/1.0.0/).

---

## [1.7.2] - 2026-05-11

### Corregido
- `try_model` estaba dentro del bloque `task_type == clasificacion` en `predict_model.py` -- no se generaba en regresion. Movida fuera del bloque con logica interna separada por task_type
- `THRESHOLD = DECISION_THRESHOLD` sin condicion en supervisado/regresion -- NameError al arrancar
- `{% else %}` mal anidado en bloque `ml_type` en `main.py` -- TemplateError en render
- Imports de `test_model` / `try_model` en `main.py` completados para todos los task_type
- `mlflow.end_run()` añadido en `predict_model.py` (evaluate_models) para evitar "Run with UUID ... is already active"
- `_find_best_k` importado condicionalmente segun `model_type` en tests
- Tests `predict_new` y `predict_proba_new` ya no hardcodean "RandomForest"
- `_tasks` en linea unica para evitar whitespace Jinja que rompia shell
- Check de version mlflow eliminado de `_tasks` (incompatible entre versiones)
- Validador de `project_slug` ampliado con lista de nombres de librerias Python reservados

---

## [1.7.1] - 2026-05-10

### Corregido
- Bug 1: `_tasks` tenia comandos `rm` duplicados y en orden incorrecto
- Bug 2: `.PHONY` generaba lineas en blanco con bloques Jinja condicionales
- Bug 3: Directorios opcionales (`api/`, `tuning/`, `monitoring/`) siempre se generaban aunque estuvieran desactivados. Resuelto con `_exclude` y Jinja en `copier.yml`
- `mlflow.end_run()` añadido antes de cada `mlflow.start_run()` en el bucle de `train_models`
- `api/main.py` y `api/schemas.py` con nombres correctos (antes `api_main.py`, `api_schemas.py`)
- `.copier-answers.yml` placeholder añadido en `template/` (con punto, oculto)

---

## [1.7.0] - 2026-05-09

### Añadido
- `use_monitoring`: drift KS/chi2, performance vs baseline JSON, informe HTML. `make monitor`
- `model_type: SVM`: SVC/SVR en Pipeline con StandardScaler interno. Optuna objective incluido
- `.copier-answers.yml` placeholder en `template/` para que `copier update` funcione

---

## [1.6.0] - 2026-05-09

### Añadido
- `use_optuna`: HPO automatica con Optuna. `make tune` optimiza y guarda `best_params_*.joblib`. `train_models()` los carga automaticamente. `OPTUNA_TRIALS` configurable en `main.py`

---

## [1.5.0] - 2026-05-09

### Añadido
- `use_duckdb`: `load_data_duckdb()` y `query_duckdb()` sobre CSV/Parquet/JSON. `make query` lanza shell interactivo

---

## [1.4.0] - 2026-05-09

### Añadido
- `use_api`: API REST FastAPI con `/health`, `/info`, `/predict`. Adaptado a los 4 ml_type. `make serve`

### Corregido
- Modelo guardado como `*_final.pt` (antes `*.pt`)
- `pyarrow` añadido al extra `redes_neuronales`

---

## [1.3.0] - 2026-05-06

### Corregido
- 30+ bugs en regresion, hibrido, redes_neuronales y tests. Ver CHANGELOG.md en el repo para detalle completo

---

## [1.2.0] - 2026-05-05

### Añadido
- Deteccion MPS (Apple Silicon): CUDA > MPS > CPU en train_model y predict_model
- Validation split (`VAL_SPLIT`) y `Loss/val` en TensorBoard
- Early stopping (`PATIENCE`) con restauracion de mejores pesos
- `torch.manual_seed` para reproducibilidad

---

## [1.1.3] - 2026-05-01

### Corregido
- Unicode en comentarios de `copier.yml` sustituido por ASCII
- `_answers_file` funcionando correctamente