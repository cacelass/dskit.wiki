# Tipos de ML

Segun el valor de `ml_type`, dskit genera una arquitectura de codigo completamente distinta.

---

## Supervisado

**`ml_type: supervisado`**

Entrena y compara modelos clasicos para predecir una variable objetivo etiquetada.

### Modelos disponibles

| Modelo | Tipo |
|---|---|
| RandomForest | Clasificacion y regresion |
| KNN | Clasificacion y regresion |
| LogisticRegression | Solo clasificacion |
| DecisionTree | Clasificacion y regresion |
| SVM | Clasificacion (SVC) y regresion (SVR), con Pipeline+scaler interno |
| XGBoost | Clasificacion y regresion (opcional) |
| LightGBM | Clasificacion y regresion (opcional) |

### Pipeline

```
load_data -> preprocess_data -> [tune_models] -> train_models -> evaluate_models -> visualize
```

El paso `tune_models` solo se ejecuta si `use_optuna=true`. Los `best_params_<modelo>.joblib` se cargan automaticamente en el siguiente `make train`.

### Modo try_model

Tras entrenar, el menu interactivo ofrece probar el modelo con tus propios datos:

```bash
python main.py
# Ejecutar pipeline completo (0) o probar el modelo con tus datos (1)? 1
# > Introduce el valor de feat_0: 1.5
# > Introduce el valor de feat_1: -0.3
# ...
# Prediccion: 1  |  Probabilidad: 0.87  |  Clase: "positivo"
```

---

## No supervisado

**`ml_type: no_supervisado`**

Clustering sin etiquetas.

### Modelos disponibles

| Modelo | Descripcion |
|---|---|
| KMeans | Particionamiento en k clusters esfericos |
| AgglomerativeClustering | Clustering jerarquico, permite dendrograma |

### Pipeline

```
load_data -> preprocess_data -> find_optimal_k -> train_models -> evaluate_models
```

`find_optimal_k` calcula inercia (Elbow), silhouette y Davies-Bouldin para k en rango 2-10.

---

## Redes neuronales

**`ml_type: redes_neuronales`**

Red PyTorch con arquitectura configurable.

### Arquitecturas

| Arquitectura | Ideal para |
|---|---|
| `MLP` | Datos tabulares. Punto de partida recomendado |
| `CNN1D` | Senales 1D, sensores |
| `LSTM` | Series temporales con dependencias largas |
| `GRU` | Como LSTM, entrena mas rapido |
| `Transformer` | Relaciones globales, alta dimensionalidad |

### Hiperparametros en `main.py`

```python
EPOCHS      = 50
BATCH_SIZE  = 32
LR          = 1e-3
CHECKPOINT  = 10    # guarda checkpoint cada N epochs; 0 = desactivado
VAL_SPLIT   = 0.1  # fraccion de train para validacion (Loss/val en TensorBoard)
PATIENCE    = 0    # early stopping; 0 = desactivado
USE_PCA     = None
```

### TensorBoard

```bash
make tb   # http://localhost:6006
```

Registra `Loss/train`, `Loss/val` y `LR` por epoch. Con `PATIENCE > 0`, para cuando `Loss/val` deja de mejorar y restaura los mejores pesos (`*_best.pt`).

### Checkpoints

```
models/
|- checkpoint-10.pt
|- <nn_model>_best.pt    # solo si PATIENCE > 0
|- <nn_model>_final.pt
```

---

## Hibrido

**`ml_type: hibrido`**

Combina tecnicas no supervisadas con modelos supervisados.

### Estrategias

| Estrategia | Descripcion |
|---|---|
| `pca_clf` | PCA -> clasificador supervisado |
| `umap_clf` | UMAP no lineal -> clasificador supervisado |
| `kmeans_features` | Distancias a centroides como features adicionales |
| `iso_feature` | Anomaly score (IsolationForest) como feature extra |
| `semi_supervisado` | LabelSpreading con datos parcialmente etiquetados |

### Cambiar estrategia

En `main.py` (sin regenerar el proyecto):

```python
STRATEGY         = 'pca_clf'
N_CLUSTERS       = 5        # para kmeans_features
LABELED_FRACTION = 0.3      # para semi_supervisado
```