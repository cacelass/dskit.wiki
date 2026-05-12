# Extender la plantilla

Esta pagina describe como añadir nuevos modelos, variables o preguntas a dskit.

> **Importante:** Copier con `--vcs-ref` lee siempre del repositorio remoto. Cualquier cambio debe estar commiteado y pusheado antes de probar.

---

## Flujo de trabajo de desarrollo

```bash
# 1. Trabajar en develop
git checkout develop

# ... hacer cambios ...

git add -A
git commit -m "feat: descripcion del cambio"
git push origin develop

# 2. Probar desde develop
copier copy --trust --vcs-ref develop gh:cacelass/dskit /tmp/test-proyecto

# 3. Si va bien, mergear a main con tag
git checkout main
git merge develop --no-ff -m "release: vX.X.X"
git tag -a vX.X.X -m "vX.X.X - descripcion"
git push origin main
git push origin vX.X.X
git push origin main:develop   # sincronizar develop con main
```

---

## Anadir un nuevo modelo supervisado

### 1. Añadir la opcion en `copier.yml`

```yaml
model_type:
  choices:
    - todos
    - RandomForest
    - NuevoModelo   # añadir aqui
```

### 2. En `train_model.py`

Envolver en el bloque condicional correspondiente:

```jinja
{% if model_type == "todos" or model_type == "NuevoModelo" %}
from sklearn.nuevo import NuevoModelo
{% endif %}

def _build_models() -> dict:
    models = {}
    ...
    {% if model_type == "todos" or model_type == "NuevoModelo" %}
    models["NuevoModelo"] = NuevoModelo()
    {% endif %}
    return models
```

### 3. En `test_train_model.py`

```jinja
{% if model_type == "todos" or model_type == "NuevoModelo" %}
def test_nuevo_modelo_en_results(trained_models):
    assert 'NuevoModelo' in trained_models
{% endif %}
```

---

## Anadir una nueva variable al wizard

### 1. Definirla en `copier.yml`

```yaml
# --- Nueva seccion ---
use_nuevo_feature:
  type: bool
  help: "Activar nuevo feature?"
  default: false
  when: "{{ ml_type == 'supervisado' }}"
```

> **Regla critica:** Los comentarios en `copier.yml` deben usar **solo ASCII puro**. Los caracteres Unicode (guiones largos, tildes, etc.) rompen el parser de Copier silenciosamente haciendo que la pregunta siguiente no aparezca.

**Comprobar que no hay Unicode:**

```bash
cat -A copier.yml | grep -n "M-b"
```

Si aparece `M-b`, hay caracteres non-ASCII. Reemplazarlos por texto ASCII.

### 2. Usar la variable en el template

```jinja
{% if use_nuevo_feature %}
from sklearn.nuevo import NuevoTransformer
{% endif %}
```

### 3. Añadir cleanup en `_tasks` (si genera directorio)

Añadir `_exclude` en `copier.yml`:

```yaml
_exclude:
  - "{% if not use_nuevo_feature %}nuevo_modulo{% endif %}"
  - "{% if not use_nuevo_feature %}tests/test_nuevo.py{% endif %}"
```

> Copier 9.x soporta Jinja en items de `_exclude`. Es la forma correcta de evitar que se generen directorios vacios.

---

## Reglas del template

### Sin codigo muerto

Cada funcion o clase solo se genera si es necesaria. Si `model_type != "todos"`, solo existe ese modelo: import, docstring, instanciacion y tests.

### Comentarios ASCII obligatorios en `copier.yml`

```yaml
# CORRECTO
# --- Configuracion del modelo ---

# INCORRECTO (rompe Copier silenciosamente)
# --- Configuración del modelo ---
```

### `_answers_file` en las primeras lineas

La directiva `_answers_file: .copier-answers.yml` debe estar en las primeras lineas de `copier.yml` y el archivo debe existir como placeholder en `template/.copier-answers.yml`. Sin el placeholder, Copier 9.x no genera el archivo en el destino.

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

Para iterar rapido sin hacer push en cada cambio:

```bash
copier copy --trust ./dskit /tmp/test-local
```

Lee los archivos locales directamente (sin `--vcs-ref`). Los cambios no commiteados si se aplican. Util durante el desarrollo.