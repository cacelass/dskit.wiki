<html><head></head><body><h1>Estructura del proyecto generado</h1>
<p>Tras ejecutar <code>copier copy</code>, obtienes un proyecto con esta estructura. Los archivos marcados con <code>*</code> varían según las opciones elegidas en el wizard.</p>
<hr>
<h2>Árbol completo</h2>
<pre><code>nombre_proyecto/
│
├── main.py                        # Punto de entrada. Ejecutar: python main.py
├── pyproject.toml                 # Dependencias y metadata del paquete
├── Makefile                       # Targets del flujo de trabajo
├── .env.example                   # Variables de entorno de ejemplo
├── .copier-answers.yml            # Respuestas del wizard (permite copier update)
│
├── &lt;project_slug&gt;/                # Paquete Python principal
│   ├── __init__.py
│   ├── data/
│   │   ├── __init__.py
│   │   └── make_dataset.py        # Carga y limpieza del dataset
│   ├── features/
│   │   ├── __init__.py
│   │   └── build_features.py      # Escalado, codificación, PCA, preparación
│   ├── models/
│   │   ├── __init__.py
│   │   ├── train_model.py         # _build_models(), train_models()
│   │   └── predict_model.py       # evaluate_models(), explain_models()*
│   ├── visualization/
│   │   ├── __init__.py
│   │   └── visualize.py           # Todas las funciones de gráficas
│   └── utils/
│       ├── __init__.py
│       └── paths.py               # Rutas absolutas del proyecto
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py                # Fixtures adaptadas al task_type
│   ├── test_make_dataset.py
│   ├── test_build_features.py
│   ├── test_train_model.py        # Condicionado al modelo activo
│   ├── test_predict_model.py
│   ├── test_proba.py              # Solo clasificación
│   ├── test_paths.py
│   └── test_visualize.py
│
├── notebooks/
│   ├── 0-0-&lt;autor&gt;-DescargaDatos.ipynb
│   ├── 0-1-&lt;autor&gt;-ProcesamientoDatos.ipynb
│   └── 0-2-&lt;autor&gt;-Ejecucion.ipynb     # Celdas adaptadas al ml_type
│
├── data/
│   ├── raw/                       # Datos originales sin modificar
│   ├── interim/                   # Transformaciones intermedias
│   ├── processed/                 # Datos listos para modelar
│   └── external/                  # Fuentes externas
│
├── models/                        # Pesos exportados (.joblib, .pt*)
├── reports/
│   ├── figures/                   # Imágenes PNG generadas por el pipeline
│   └── resultados_*.csv           # Métricas comparativas
│
├── ayuda/
│   └── README.md                  # Referencia rápida de comandos y modelos
│
├── docs/                          # Documentación Sphinx
│   └── source/
│       ├── conf.py
│       └── index.rst
│
└── references/                    # Papers, notas metodológicas
</code></pre>
<p><code>*</code> Solo presente si la opción correspondiente está activada.</p>
<hr>
<h2>Archivos clave</h2>
<h3><code>main.py</code></h3>
<p>Punto de entrada del pipeline. Contiene:</p>
<ul>
<li>Constantes de configuración (<code>DATA_FILE</code>, <code>TARGET_COL</code>, <code>TEST_SIZE</code>, etc.)</li>
<li><code>run_full_pipeline()</code> — ejecuta todo el flujo en orden</li>
<li><code>main()</code> — modo interactivo: pipeline completo (0) o probar modelo entrenado (1)</li>
</ul>
<p>Edita las constantes de la sección de configuración para adaptarlo a tu dataset.</p>
<h3><code>&lt;project_slug&gt;/data/make_dataset.py</code></h3>
<p>Función <code>load_data(filepath)</code>. Carga el CSV y aplica limpieza básica. Adaptar para fuentes distintas (base de datos, API, Parquet...).</p>
<h3><code>&lt;project_slug&gt;/features/build_features.py</code></h3>
<p>Función <code>preprocess_data(...)</code>. Incluye:</p>
<ul>
<li>Escalado (<code>StandardScaler</code> o <code>MinMaxScaler</code>)</li>
<li>Codificación de variables categóricas</li>
<li>PCA opcional</li>
<li>Split train/test con <code>random_state</code> fijo</li>
<li><strong>Bloque de datos de usuario</strong>: sección dedicada para transformar inputs personalizados con las mismas transformaciones del entrenamiento</li>
</ul>
<p>Los artefactos de transformación se persisten en <code>models/</code> como <code>.joblib</code> (<code>scaler.joblib</code>, <code>encoders.joblib</code>, <code>pca.joblib</code>) para reproducibilidad.</p>
<h3><code>&lt;project_slug&gt;/models/train_model.py</code></h3>
<p>Función <code>_build_models()</code> — crea el diccionario de modelos activos.
Función <code>train_models(...)</code> — entrena con validación cruzada.</p>
<p>Cada modelo está condicionado: si elegiste <code>model_type != "todos"</code>, solo existe ese modelo en el código (import, docstring, instanciación y tests).</p>
<h3><code>&lt;project_slug&gt;/models/predict_model.py</code></h3>
<ul>
<li><code>evaluate_models(...)</code> — calcula métricas, genera figuras y CSV de resultados</li>
<li><code>test_model()</code> — carga el modelo entrenado y lo prueba con nuevos datos</li>
<li><code>explain_models(...)</code> — genera gráficos SHAP <em>(solo si <code>use_shap=true</code>)</em></li>
<li><code>find_best_threshold(...)</code> — bloque comentado para optimizar umbral en clasificación binaria</li>
</ul>
<h3><code>&lt;project_slug&gt;/utils/paths.py</code></h3>
<p>Define todas las rutas del proyecto usando <code>.here</code> para que sean absolutas independientemente del directorio de trabajo:</p>
<pre><code class="language-python">from proyecto.utils.paths import (
    DATA_DIR,
    RAW_DATA_DIR,
    PROCESSED_DATA_DIR,
    MODELS_DIR,
    REPORTS_DIR,
    FIGURES_DIR,
    ARTIFACTS_DIR,   # scaler, encoders, pca, threshold
    RUNS_DIR,        # TensorBoard logs (redes_neuronales)
)
</code></pre>
<hr>
<h2>Artefactos persistidos</h2>
<p>El pipeline guarda artefactos <code>.joblib</code> para reproducibilidad entre entornos:</p>

Archivo | Contenido
-- | --
models/scaler.joblib | Scaler ajustado en train
models/encoders.joblib | Encoders de variables categóricas
models/pca.joblib | PCA ajustado en train (si USE_PCA ≠ None)
models/threshold.joblib | Umbral de decisión óptimo
models/<modelo>.joblib | Modelo entrenado (supervisado/híbrido)
models/<nn_model>_final.pt | Pesos de la red neuronal
models/checkpoint-N.pt | Checkpoints cada N epochs


<hr>
<h2><code>.copier-answers.yml</code></h2>
<p>Generado automáticamente en la raíz del proyecto con las respuestas del wizard. Permite actualizar el proyecto en el futuro con:</p>
<pre><code class="language-bash">copier update --trust
</code></pre>
<p><strong>No borrar este archivo</strong> si quieres poder actualizar.</p></body></html>