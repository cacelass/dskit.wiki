# Extender la plantilla
 
Esta página describe cómo añadir nuevos modelos, variables o preguntas a dskit. Todos los cambios van en el repositorio de la plantilla, no en los proyectos generados.
 
> **Importante:** Copier con `--vcs-ref` lee siempre del repositorio remoto. Cualquier cambio debe estar commiteado y pusheado antes de probar.
 
---
 
## Flujo de trabajo de desarrollo
 
```bash
# 1. Trabajar en develop
git checkout develop
 
# ... hacer cambios en el template ...
 
git add -A
git commit -m "feat: descripcion del cambio"
git push origin develop
 
# 2. Probar desde develop
copier copy --trust --vcs-ref develop gh:cacelass/dskit /tmp/test-proyecto
 
# 3. Si funciona, mergear a main con tag
git checkout main
git merge develop --no-ff -m "release: vX.X.X"
git tag -a vX.X.X -m "vX.X.X — descripcion"
git push origin main
git push origin vX.X.X
git push origin main:develop   # sincronizar develop con main
```
 
---
 
## Añadir un nuevo modelo supervisado
 
### 1. Añadir la opción en `copier.yml`
 
En la variable `model_type`, añadir el nuevo nombre a `choices`:
 
```yaml
model_type:
  type: str
  choices:
    - todos
    - RandomForest
    - KNN
    - LogisticRegression
    - DecisionTree
    - XGBoost
    - LightGBM
    - NuevoModelo    # ← añadir aquí
```
 
### 2. En `template/{{ project_slug }}/models/train_model.py`
 
Envolver en el bloque condicional correspondiente:
 
```jinja
{% if model_type == "todos" or model_type == "NuevoModelo" %}
from sklearn.nuevo import NuevoModelo
{% endif %}
 
def _build_models():
    """
    Construye el diccionario de modelos.
    ...
    {% if model_type == "todos" or model_type == "NuevoModelo" %}
    - NuevoModelo: descripcion breve
    {% endif %}
    """
    models = {}
    {% if model_type == "todos" or model_type == "NuevoModelo" %}
    models['NuevoModelo'] = NuevoModelo()
    {% endif %}
    return models
```
 
### 3. En `template/tests/test_train_model.py`
 
Condicionar cualquier assert que referencie el modelo:
 
```jinja
{% if model_type == "todos" or model_type == "NuevoModelo" %}
def test_nuevo_modelo_en_results(trained_models):
    assert 'NuevoModelo' in trained_models
{% endif %}
```
 
---
 
## Añadir una nueva variable al wizard
 
### 1. Definirla en `copier.yml`
 
```yaml
# --- Nueva seccion ---
use_nuevo_feature:
  type: bool
  help: "Activar nuevo feature?"
  default: false
  when: "{{ ml_type == 'supervisado' }}"
```
 
> **Regla crítica:** Los comentarios encima de cada variable deben usar **solo ASCII puro**. Los caracteres Unicode (`─`, `—`, `«`, etc.) rompen el parser de Copier silenciosamente, haciendo que la pregunta siguiente no aparezca en el wizard.
 
**Comprobar que no hay Unicode:**
 
```bash
cat -A copier.yml | grep -n "M-b"
```
 
Si aparece `M-b`, hay caracteres non-ASCII. Reemplazarlos por `---` o texto ASCII.
 
### 2. Usar la variable en el template
 
```jinja
{% if use_nuevo_feature %}
from sklearn.nuevo import NuevoTransformer
{% endif %}
```
 
### 3. Comprometer y probar
 
```bash
git add -A
git commit -m "feat: añadir use_nuevo_feature"
git push origin develop
 
copier copy --trust --vcs-ref develop gh:cacelass/dskit /tmp/test-nuevo
```
 
---
 
## Reglas del template
 
### Funciones sin código muerto
 
Cada función o clase del template solo se genera si es necesaria:
 
- `_find_best_k()` y `train_kmeans_pipeline()` → solo si KMeans está activo
- `explain_models()` → solo si `use_shap=true`
- `find_best_threshold()` → incluido como bloque comentado en clasificación
### Comentarios ASCII obligatorios
 
Los comentarios de sección en `copier.yml` deben ser ASCII puro:
 
```yaml
# CORRECTO
# --- Configuracion del modelo ---
 
# INCORRECTO (rompe el parser silenciosamente)
# ─── Configuración del modelo ───
```
 
### `_answers_file` en primera línea útil
 
La directiva `_answers_file: .copier-answers.yml` debe estar en las primeras líneas de `copier.yml`, antes de cualquier variable de usuario. Garantiza que el archivo `.copier-answers.yml` se genere correctamente en el proyecto destino.
 
### Tests condicionados
 
Cada test que referencie un modelo o feature opcional debe estar envuelto en un bloque Jinja:
 
```jinja
{% if use_shap %}
def test_explain_models_genera_png(tmp_path):
    ...
{% endif %}
```
 
---
 
## Probar sin publicar
 
Para iterar rápido sin hacer push en cada cambio, puedes probar desde una copia local:
 
```bash
copier copy --trust ./dskit /tmp/test-local
```
 
Esto lee los archivos locales directamente (sin `--vcs-ref`), por lo que los cambios no commiteados sí se aplican. Útil durante el desarrollo, pero recuerda que los usuarios finales siempre usan la versión del repo remoto.
 
