# Tipos de ML
 
Según el valor de `ml_type`, dskit genera una arquitectura de código completamente distinta. Esta página describe qué hace cada modo y cuándo elegirlo.
 
---
 
## Supervisado
 
**`ml_type: supervisado`**
 
El modo más común. Entrena y compara modelos clásicos de scikit-learn para predecir una variable objetivo etiquetada.
 
### Cuándo usarlo
Tienes un dataset con etiquetas (target conocido) y quieres predecir si algo pertenece a una clase (`clasificacion`) o predecir un valor numérico (`regresion`).
 
### Modelos disponibles
 
| Modelo | Tipo |
|---|---|
| RandomForest | Clasificación y regresión |
| KNN | Clasificación y regresión |
| LogisticRegression | Solo clasificación |
| DecisionTree | Clasificación y regresión |
| XGBoost | Clasificación y regresión (opcional) |
| LightGBM | Clasificación y regresión (opcional) |
 
### Pipeline generado
 
```
load_data → preprocess_data → train_models → evaluate_models → visualize
```
 
1. **`make data`** — carga y limpieza del dataset
2. **`make features`** — escalado, codificación, PCA opcional
3. **`make train`** — entrena todos los modelos activos con CV
4. **`make predict`** — métricas, figuras y CSV de resultados
### Salidas en `reports/`
 
- `resultados_*.csv` — comparativa de métricas ordenada
- `cm_<modelo>.png` — matriz de confusión (clasificación)
- `real_vs_pred_<modelo>.png` — scatter (regresión)
- `residuals_<modelo>.png` — residuos (regresión)
- `shap_bar_<modelo>.png` / `shap_beeswarm_<modelo>.png` — si `use_shap=true`
---
 
## No supervisado
 
**`ml_type: no_supervisado`**
 
Clustering sin etiquetas. Incluye herramientas para elegir el número óptimo de clusters antes de entrenar.
 
### Cuándo usarlo
No tienes etiquetas o quieres descubrir estructura oculta en los datos: segmentación de clientes, detección de grupos, reducción de dimensionalidad exploratoria.
 
### Modelos disponibles
 
| Modelo | Descripción |
|---|---|
| KMeans | Particionamiento en k clusters esféricos |
| AgglomerativeClustering | Clustering jerárquico, permite dendrograma |
 
### Pipeline generado
 
```
load_data → preprocess_data → find_optimal_k → train_models → evaluate_models
```
 
El paso `find_optimal_k` calcula automáticamente métricas para k en un rango (por defecto 2–10):
- **Inercia (Elbow)** — busca el codo en la curva
- **Silhouette score** — maximizar (rango [-1, 1])
- **Davies-Bouldin index** — minimizar
### Visualizaciones incluidas
 
- `dendrograma.png` — estructura jerárquica (AgglomerativeClustering)
- `elbow_silhouette.png` — curvas para elegir k
- `umap_2d.png` — proyección UMAP del espacio de features
- `pca_variance.png` — varianza explicada acumulada
### Elegir k
 
1. `make run` genera los gráficos en `reports/figures/`
2. Observa el dendrograma: el corte horizontal más largo indica el k natural
3. Observa el codo de la curva de inercia
4. Elige el k que maximiza silhouette
5. Edita `N_CLUSTERS` en `main.py`
---
 
## Redes neuronales
 
**`ml_type: redes_neuronales`**
 
Entrena una red PyTorch. La arquitectura se elige en el wizard con `nn_model`. TensorBoard integrado para monitorizar el entrenamiento.
 
### Cuándo usarlo
Cuando los modelos clásicos no capturan la complejidad del problema, tienes suficientes datos, o el dominio lo justifica (señales temporales, alta dimensionalidad, patrones no lineales complejos).
 
### Arquitecturas
 
| Arquitectura | Ideal para |
|---|---|
| `MLP` | Datos tabulares generales. Punto de partida recomendado |
| `CNN1D` | Señales 1D, sensores, patrones locales entre features contiguas |
| `LSTM` | Series temporales con dependencias largas |
| `GRU` | Como LSTM, entrena más rápido con resultados similares |
| `Transformer` | Relaciones globales, alta dimensionalidad |
 
### Hiperparámetros configurables en `main.py`
 
```python
EPOCHS      = 50
BATCH_SIZE  = 32
LR          = 1e-3
CHECKPOINT  = 10    # guarda checkpoint cada N epochs; 0 = desactivado
VAL_SPLIT   = 0.1  # fraccion de train reservada para validacion
PATIENCE    = 0    # early stopping; 0 = desactivado
USE_PCA     = None  # None | 0.95 | int
```
 
### TensorBoard
 
```bash
make tb   # http://localhost:6006
```
 
Se registran por epoch: `Loss/train`, `Loss/val` y `LR`. Ver ambas curvas permite detectar overfitting visualmente. Si `PATIENCE > 0`, el entrenamiento se detiene cuando `Loss/val` deja de mejorar y restaura los mejores pesos automáticamente.
 
### Checkpoints
 
El entrenamiento guarda checkpoints automáticamente:
 
```
models/
├── checkpoint-10.pt
├── checkpoint-20.pt
├── <nn_model>_best.pt    # solo si PATIENCE > 0
└── <nn_model>_final.pt
```
 
Para reanudar desde un checkpoint:
 
```python
from proyecto.models.train_model import load_checkpoint
 
model, optimizer, epoch_inicio = load_checkpoint(
    input_dim=..., output_dim=...,
    checkpoint_path="models/checkpoint-10.pt",
)
```
 
---
 
## Híbrido
 
**`ml_type: hibrido`**
 
Combina técnicas no supervisadas con modelos supervisados. El pipeline implementa una de las cinco estrategias disponibles, configurable en `main.py`.
 
### Cuándo usarlo
Cuando quieres aprovechar la estructura no supervisada de los datos para mejorar la predicción supervisada: reducción de dimensionalidad previa, features derivadas de clustering, o cuando solo una parte del dataset tiene etiquetas.
 
### Estrategias
 
| Estrategia | Descripción |
|---|---|
| `pca_clf` | PCA → reduce dimensiones → clasificador supervisado |
| `umap_clf` | UMAP (no lineal) → clasificador supervisado |
| `kmeans_features` | Distancias a centroides KMeans → features adicionales → clasificador |
| `iso_feature` | Anomaly score (IsolationForest) → feature extra → clasificador |
| `semi_supervisado` | LabelSpreading sobre datos parcialmente etiquetados |
 
### Cambiar la estrategia
 
Edita `STRATEGY` en `main.py`:
 
```python
STRATEGY          = 'pca_clf'   # ← cambia aquí
N_CLUSTERS        = 5           # para kmeans_features
LABELED_FRACTION  = 0.3         # para semi_supervisado
```
 
No es necesario regenerar el proyecto para cambiar de estrategia.
 
