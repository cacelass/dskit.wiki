# Variables del wizard
 
Copier muestra únicamente las preguntas relevantes según las respuestas anteriores. Las variables condicionales no aparecen si no aplican a tu configuración.
 
---
 
## Referencia completa
 
| Variable | Tipo | Valores posibles | Condición | Descripción |
|---|---|---|---|---|
| `project_name` | str | texto libre | siempre | Nombre legible del proyecto |
| `project_slug` | str | auto-generado | siempre | Nombre del paquete Python (solo `[a-z0-9_]`) |
| `project_author_name` | str | texto libre | siempre | Nombre del autor |
| `project_author_email` | str | email válido | siempre | Email del autor (validado) |
| `project_description` | str | texto libre | siempre | Descripción breve |
| `ml_type` | str | ver abajo | siempre | Tipo de ML — determina qué código se genera |
| `task_type` | str | `clasificacion` · `regresion` | supervisado, redes_neuronales, hibrido | Tipo de tarea supervisada |
| `use_mlflow` | bool | `true` · `false` | siempre | Integra MLflow para tracking de experimentos |
| `nn_model` | str | ver abajo | solo `redes_neuronales` | Arquitectura de red neuronal |
| `model_type` | str | ver abajo | supervisado, hibrido | Modelo a entrenar (uno o todos) |
| `cluster_model` | str | `todos` · `KMeans` · `AgglomerativeClustering` | solo `no_supervisado` | Algoritmo de clustering |
| `use_shap` | bool | `true` · `false` | supervisado, hibrido | Añade explicabilidad SHAP |
| `use_xgboost` | bool | `true` · `false` | supervisado, hibrido | Añade XGBoost a `_build_models()` |
| `use_lightgbm` | bool | `true` · `false` | supervisado, hibrido | Añade LightGBM a `_build_models()` |
| `project_open_source_license` | str | `No license file` · `MIT` · `BSD-3-Clause` | siempre | Licencia del proyecto |
| `python_version` | str | `3.10` – `3.13` | siempre | Versión de Python del entorno |
| `project_version` | str | semver | siempre | Versión inicial del proyecto |
 
---
 
## `ml_type` — el selector principal
 
Esta variable es la más importante: determina toda la arquitectura de código generada.
 
| Valor | Qué genera |
|---|---|
| `supervisado` | Clasificación o regresión con scikit-learn. RandomForest, KNN, LogisticRegression, DecisionTree, XGBoost, LightGBM |
| `no_supervisado` | Clustering con KMeans y AgglomerativeClustering. Elbow, silhouette, dendrograma, UMAP |
| `redes_neuronales` | Redes PyTorch. MLP, CNN1D, LSTM, GRU, Transformer. TensorBoard integrado |
| `hibrido` | Combina técnicas no supervisadas con supervisadas: PCA+clf, UMAP+clf, KMeans features, IsolationForest, semi-supervisado |
 
---
 
## `task_type` — clasificación o regresión
 
Solo aparece cuando `ml_type` es `supervisado`, `redes_neuronales` o `hibrido`.
 
- **`clasificacion`**: métricas Accuracy, F1, Precision, Recall. Genera matrices de confusión y distribuciones de probabilidad.
- **`regresion`**: métricas RMSE, MAE, MAPE, R². Genera scatter real vs predicho y gráficos de residuos.
---
 
## `nn_model` — arquitecturas de red neuronal
 
Solo aparece cuando `ml_type` es `redes_neuronales`.
 
| Arquitectura | Cuándo usar |
|---|---|
| `MLP` | Datos tabulares sin estructura temporal. La opción por defecto |
| `CNN1D` | Patrones locales entre features contiguas (señales, sensores) |
| `LSTM` | Dependencias temporales largas (series temporales) |
| `GRU` | Como LSTM pero más ligero y rápido de entrenar |
| `Transformer` | Relaciones globales complejas, alta dimensionalidad |
 
---
 
## `model_type` — selector de modelo supervisado
 
Solo aparece cuando `ml_type` es `supervisado` o `hibrido`.
 
- `todos` — genera e incluye todos los modelos activos. El pipeline los entrena y compara.
- Cualquier otro valor — genera **únicamente** ese modelo: solo su import, docstring, instanciación y tests.
| Valor | Modelo |
|---|---|
| `todos` | Todos los activos |
| `RandomForest` | RandomForestClassifier / RandomForestRegressor |
| `XGBoost` | XGBClassifier / XGBRegressor |
| `LightGBM` | LGBMClassifier / LGBMRegressor |
| `LogisticRegression` | LogisticRegression (solo clasificación) |
| `KNN` | KNeighborsClassifier / KNeighborsRegressor |
| `DecisionTree` | DecisionTreeClassifier / DecisionTreeRegressor |
 
---
 
## Flags opcionales
 
### `use_shap`
Añade la función `explain_models()` en `predict_model.py`. Genera para cada modelo:
- `shap_bar_<modelo>.png` — importancia media absoluta de features
- `shap_beeswarm_<modelo>.png` — distribución de valores SHAP
Solo disponible en `supervisado` e `hibrido`.
 
### `use_xgboost` / `use_lightgbm`
Añaden el modelo correspondiente a `_build_models()` cuando `model_type == "todos"`. Si `model_type` es directamente `XGBoost` o `LightGBM`, estos flags son redundantes (el modelo se incluye de todas formas).
 
### `use_mlflow`
Integra MLflow en el pipeline:
- Tracking automático de métricas por run
- Registro de modelos en el Model Registry como `<project_slug>_<NombreModelo>`
- Artifacts: pesos `.joblib` / `.pt` + figuras de evaluación
- `make mlflow` lanza la UI en `localhost:5000`
---
 
## Validaciones automáticas
 
Copier valida antes de generar:
 
- **`project_slug`**: solo caracteres `[a-z0-9_]`, debe empezar por letra minúscula. Espacios y guiones de `project_name` se convierten automáticamente.
- **`project_author_email`**: debe contener `@` y un dominio con punto.
Si la validación falla, Copier muestra el mensaje de error y vuelve a pedir el valor.
 
