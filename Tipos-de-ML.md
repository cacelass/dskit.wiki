<html><head></head><body><h1>Tipos de ML</h1>
<p>Según el valor de <code>ml_type</code>, dskit genera una arquitectura de código completamente distinta. Esta página describe qué hace cada modo y cuándo elegirlo.</p>
<hr>
<h2>Supervisado</h2>
<p><strong><code>ml_type: supervisado</code></strong></p>
<p>El modo más común. Entrena y compara modelos clásicos de scikit-learn para predecir una variable objetivo etiquetada.</p>
<h3>Cuándo usarlo</h3>
<p>Tienes un dataset con etiquetas (target conocido) y quieres predecir si algo pertenece a una clase (<code>clasificacion</code>) o predecir un valor numérico (<code>regresion</code>).</p>
<h3>Modelos disponibles</h3>

Modelo | Tipo
-- | --
RandomForest | Clasificación y regresión
KNN | Clasificación y regresión
LogisticRegression | Solo clasificación
DecisionTree | Clasificación y regresión
XGBoost | Clasificación y regresión (opcional)
LightGBM | Clasificación y regresión (opcional)


<h3>Cambiar la estrategia</h3>
<p>Edita <code>STRATEGY</code> en <code>main.py</code>:</p>
<pre><code class="language-python">STRATEGY          = 'pca_clf'   # ← cambia aquí
N_CLUSTERS        = 5           # para kmeans_features
LABELED_FRACTION  = 0.3         # para semi_supervisado
</code></pre>
<p>No es necesario regenerar el proyecto para cambiar de estrategia.</p></body></html>