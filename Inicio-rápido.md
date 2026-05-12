# Inicio rapido

## Requisitos previos

- Python **3.10 o superior**
- `pipx`

```bash
sudo apt install pipx
pipx ensurepath
pipx install copier
```

---

## Generar un proyecto

```bash
copier copy --trust gh:cacelass/dskit nombre_proyecto
```

### Desde una copia local

```bash
git clone https://github.com/cacelass/dskit
copier copy --trust ./dskit nombre_proyecto
```

### Desde una rama especifica

```bash
copier copy --trust --vcs-ref develop gh:cacelass/dskit nombre_proyecto
copier copy --trust --vcs-ref v1.7.2 gh:cacelass/dskit nombre_proyecto
```

---

## El wizard

Copier muestra solo las preguntas relevantes:

```
project_name: Mi Clasificador
project_author_name: Ada Lovelace
project_author_email: ada@ejemplo.com
project_description: Clasifica iris
ml_type: supervisado
task_type: clasificacion
model_type: todos
use_xgboost: false
use_lightgbm: false
use_shap: false
use_mlflow: false
use_monitoring: false
use_optuna: false
use_duckdb: false
use_api: false
python_version: 3.12
project_version: 0.1.0
```

> **Nota:** El slug no puede coincidir con nombres de librerias Python (sklearn, torch, mlflow...). Copier lo valida automaticamente.

---

## Tras la generacion

```bash
cd nombre_proyecto
source .venv/bin/activate  # uv sync se ejecuta automaticamente

make help    # ver todos los comandos
make run     # pipeline completo
make test    # verificar que todo funciona
```

---

## Colocar los datos

El pipeline espera el dataset en la raiz:

```
nombre_proyecto/
|- dataset.csv    <- coloca aqui tu dataset
```

Configurable en `main.py`:
```python
DATA_FILE  = 'dataset.csv'
TARGET_COL = 'target'
```

---

## Probar el modelo con tus datos

Tras entrenar (`make train`), puedes probar el modelo de forma interactiva:

```bash
python main.py
# Ejecutar pipeline completo (0) o probar el modelo con tus datos (1)? 1
# Modelo disponible: RandomForest
# > Introduce el valor de feat_0: 1.5
# > Introduce el valor de feat_1: -0.3
# ...
# Prediccion: 1  |  Probabilidad: 0.87  |  Clase: "positivo"
```

---

## Flujo con Optuna (si use_optuna=true)

```bash
make features      # preprocesar datos
make tune          # optimizar hiperparametros (OPTUNA_TRIALS en main.py)
make train         # entrenar con mejores params
make predict       # evaluar
```

O simplemente `make run` que ejecuta todo en orden.

---

## Actualizar un proyecto ya generado

```bash
cd nombre_proyecto
copier update --trust
```

Copier aplica solo los cambios del template respetando tus modificaciones locales.