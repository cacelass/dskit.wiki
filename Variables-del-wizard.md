<html><head></head><body><h1>Variables del wizard</h1>
<p>Copier muestra únicamente las preguntas relevantes según las respuestas anteriores. Las variables condicionales no aparecen si no aplican a tu configuración.</p>
<hr>
<h2>Referencia completa</h2>

Variable | Tipo | Valores posibles | Condición | Descripción
-- | -- | -- | -- | --
project_name | str | texto libre | siempre | Nombre legible del proyecto
project_slug | str | auto-generado | siempre | Nombre del paquete Python (solo [a-z0-9_])
project_author_name | str | texto libre | siempre | Nombre del autor
project_author_email | str | email válido | siempre | Email del autor (validado)
project_description | str | texto libre | siempre | Descripción breve
ml_type | str | ver abajo | siempre | Tipo de ML — determina qué código se genera
task_type | str | clasificacion · regresion | supervisado, redes_neuronales, hibrido | Tipo de tarea supervisada
use_mlflow | bool | true · false | siempre | Integra MLflow para tracking de experimentos
nn_model | str | ver abajo | solo redes_neuronales | Arquitectura de red neuronal
model_type | str | ver abajo | supervisado, hibrido | Modelo a entrenar (uno o todos)
cluster_model | str | todos · KMeans · AgglomerativeClustering | solo no_supervisado | Algoritmo de clustering
use_shap | bool | true · false | supervisado, hibrido | Añade explicabilidad SHAP
use_xgboost | bool | true · false | supervisado, hibrido | Añade XGBoost a _build_models()
use_lightgbm | bool | true · false | supervisado, hibrido | Añade LightGBM a _build_models()
project_open_source_license | str | No license file · MIT · BSD-3-Clause | siempre | Licencia del proyecto
python_version | str | 3.10 – 3.13 | siempre | Versión de Python del entorno
project_version | str | semver | siempre | Versión inicial del proyecto


<hr>
<h2>Flags opcionales</h2>
<h3><code>use_shap</code></h3>
<p>Añade la función <code>explain_models()</code> en <code>predict_model.py</code>. Genera para cada modelo:</p>
<ul>
<li><code>shap_bar_&lt;modelo&gt;.png</code> — importancia media absoluta de features</li>
<li><code>shap_beeswarm_&lt;modelo&gt;.png</code> — distribución de valores SHAP</li>
</ul>
<p>Solo disponible en <code>supervisado</code> e <code>hibrido</code>.</p>
<h3><code>use_xgboost</code> / <code>use_lightgbm</code></h3>
<p>Añaden el modelo correspondiente a <code>_build_models()</code> cuando <code>model_type == "todos"</code>. Si <code>model_type</code> es directamente <code>XGBoost</code> o <code>LightGBM</code>, estos flags son redundantes (el modelo se incluye de todas formas).</p>
<h3><code>use_mlflow</code></h3>
<p>Integra MLflow en el pipeline:</p>
<ul>
<li>Tracking automático de métricas por run</li>
<li>Registro de modelos en el Model Registry como <code>&lt;project_slug&gt;_&lt;NombreModelo&gt;</code></li>
<li>Artifacts: pesos <code>.joblib</code> / <code>.pt</code> + figuras de evaluación</li>
<li><code>make mlflow</code> lanza la UI en <code>localhost:5000</code></li>
</ul>
<hr>
<h2>Validaciones automáticas</h2>
<p>Copier valida antes de generar:</p>
<ul>
<li><strong><code>project_slug</code></strong>: solo caracteres <code>[a-z0-9_]</code>, debe empezar por letra minúscula. Espacios y guiones de <code>project_name</code> se convierten automáticamente.</li>
<li><strong><code>project_author_email</code></strong>: debe contener <code>@</code> y un dominio con punto.</li>
</ul>
<p>Si la validación falla, Copier muestra el mensaje de error y vuelve a pedir el valor.</p></body></html>