# Variables del wizard

Copier muestra unicamente las preguntas relevantes segun las respuestas anteriores.

---

## Referencia completa

| Variable | Tipo | Valores posibles | Condicion | Descripcion |
|---|---|---|---|---|
| `project_name` | str | texto libre | siempre | Nombre legible del proyecto |
| `project_slug` | str | auto-generado | siempre | Nombre del paquete Python (solo `[a-z0-9_]`) |
| `project_author_name` | str | texto libre | siempre | Nombre del autor |
| `project_author_email` | str | email valido | siempre | Email del autor (validado) |
| `project_description` | str | texto libre | siempre | Descripcion breve |
| `ml_type` | str | ver abajo | siempre | Tipo de ML -- determina que codigo se genera |
| `task_type` | str | `clasificacion` - `regresion` | supervisado, redes_neuronales, hibrido | Tipo de tarea |
| `nn_model` | str | ver abajo | solo `redes_neuronales` | Arquitectura de red neuronal |
| `model_type` | str | ver abajo | supervisado, hibrido | Modelo a entrenar (uno o todos) |
| `cluster_model` | str | `todos` - `KMeans` - `AgglomerativeClustering` | solo `no_supervisado` | Algoritmo de clustering |
| `use_xgboost` | bool | `true` - `false` | supervisado, hibrido | Añade XGBoost |
| `use_lightgbm` | bool | `true` - `false` | supervisado, hibrido | Añade LightGBM |
| `use_shap` | bool | `true` - `false` | supervisado, hibrido | Añade explicabilidad SHAP |
| `use_mlflow` | bool | `true` - `false` | siempre | Integra MLflow |
| `use_monitoring` | bool | `true` - `false` | siempre | Drift detection y performance tracking |
| `use_optuna` | bool | `true` - `false` | siempre | HPO automatica con Optuna |
| `use_duckdb` | bool | `true` - `false` | siempre | Carga con DuckDB (CSV/Parquet/JSON + SQL) |
| `use_api` | bool | `true` - `false` | siempre | Genera API REST con FastAPI |
| `project_open_source_license` | str | `No license file` - `MIT` - `BSD-3-Clause` | siempre | Licencia |
| `python_version` | str | `3.10` a `3.13` | siempre | Version de Python |
| `project_version` | str | semver | siempre | Version inicial |

---

## `ml_type` -- el selector principal

| Valor | Que genera |
|---|---|
| `supervisado` | Clasificacion o regresion con scikit-learn: RandomForest, KNN, LogisticRegression, DecisionTree, SVM, XGBoost, LightGBM |
| `no_supervisado` | Clustering: KMeans, AgglomerativeClustering. Elbow, silhouette, dendrograma, UMAP |
| `redes_neuronales` | PyTorch: MLP, CNN1D, LSTM, GRU, Transformer. TensorBoard, early stopping, validation split |
| `hibrido` | Combina no supervisado con supervisado: PCA+clf, UMAP+clf, KMeans features, IsolationForest, semi-supervisado |

---

## `model_type` -- selector de modelo

Solo aparece cuando `ml_type` es `supervisado` o `hibrido`.

| Valor | Modelo |
|---|---|
| `todos` | Todos los modelos activos |
| `RandomForest` | RandomForestClassifier / Regressor |
| `XGBoost` | XGBClassifier / Regressor |
| `LightGBM` | LGBMClassifier / Regressor |
| `LogisticRegression` | Solo clasificacion |
| `KNN` | KNeighborsClassifier / Regressor |
| `DecisionTree` | DecisionTreeClassifier / Regressor |
| `SVM` | SVC / SVR en Pipeline con StandardScaler interno |

---

## `nn_model` -- arquitecturas de red neuronal

| Arquitectura | Cuando usar |
|---|---|
| `MLP` | Datos tabulares. La opcion por defecto |
| `CNN1D` | Patrones locales entre features contiguas (senales, sensores) |
| `LSTM` | Dependencias temporales largas |
| `GRU` | Como LSTM pero mas ligero |
| `Transformer` | Relaciones globales, alta dimensionalidad |

---

## Flags opcionales

### `use_optuna`
Genera `tuning/tune_model.py` con objetivos Optuna por modelo. `make tune` optimiza y guarda `best_params_<modelo>.joblib`. El siguiente `make train` los carga automaticamente.

Configurable en `main.py`:
```python
OPTUNA_TRIALS = 30  # numero de trials por modelo
```

### `use_monitoring`
Genera `monitoring/monitor.py` sin dependencias externas nuevas (solo scipy). `make monitor` ejecuta:
- **Drift**: Kolmogorov-Smirnov para numericas, chi-cuadrado para categoricas
- **Performance**: metricas actuales vs baseline JSON
- **Informe**: `reports/monitoring/drift_report.html` navegable

### `use_api`
Genera `api/main.py` con FastAPI. `make serve` lanza en `localhost:8000`.
- `GET /health` -- estado del servicio
- `GET /info` -- metadata del modelo y features
- `POST /predict` -- prediccion sobre nuevos datos

### `use_duckdb`
Genera `load_data_duckdb()` y `query_duckdb()` en `make_dataset.py`. `make query` lanza el shell DuckDB interactivo.

```python
# Ejemplo de uso
df = load_data_duckdb("ventas.csv",
    query="SELECT region, SUM(importe) FROM datos GROUP BY region")
```

---

## Validaciones automaticas

- `project_slug`: solo `[a-z][a-z0-9_]*`. No puede coincidir con nombres de librerias Python (mlflow, sklearn, torch, etc.)
- `project_author_email`: debe contener `@` y dominio con punto