# Inicio rápido

## Requisitos previos

- Python **3.10 o superior**
- `pipx` (recomendado para instalar herramientas de línea de comandos)
- `uv` (se instala automáticamente si no está disponible)

```bash
# Instalar pipx si no lo tienes
sudo apt install pipx
pipx ensurepath

# Instalar copier
pipx install copier
```

---

## Generar un proyecto

```bash
copier copy --trust gh:cacelass/dskit nombre_proyecto
```

Copier mostrará un wizard interactivo. Solo aparecen las preguntas relevantes según tus respuestas anteriores.

### Desde una copia local del repositorio

```bash
git clone https://github.com/cacelass/dskit
copier copy --trust ./dskit nombre_proyecto
```

### Desde una rama o tag específico

```bash
# Desde develop
copier copy --trust --vcs-ref develop gh:cacelass/dskit nombre_proyecto

# Desde un tag concreto
copier copy --trust --vcs-ref v1.1.3 gh:cacelass/dskit nombre_proyecto
```

---

## El wizard paso a paso

Al ejecutar `copier copy`, verás preguntas como estas (solo las relevantes según tu elección de `ml_type`):

```
project_name [Proyecto]: Mi Clasificador
project_author_name [Nombre del autor]: Ada Lovelace
project_author_email [email@ejemplo.com]: ada@ejemplo.com
project_description [Descripcion breve]: Clasifica imágenes de flores
ml_type (supervisado/no_supervisado/redes_neuronales/hibrido): supervisado
task_type (clasificacion/regresion): clasificacion
use_mlflow [false]: false
model_type (todos/RandomForest/...): todos
use_xgboost [false]: true
use_lightgbm [false]: false
use_shap [false]: true
python_version [3.12]: 3.12
project_version [0.1.0]: 0.1.0
```

> Los iconos de micrófono (🎤) en los prompts son parte de la UI de copier y no son configurables.

---

## Tras la generación

Copier ejecuta `uv sync` automáticamente para instalar las dependencias. Si falla, hazlo manualmente:

```bash
cd nombre_proyecto
uv sync --extra dev --extra supervisado
source .venv/bin/activate
```

Sustituye `supervisado` por el `ml_type` que hayas elegido: `no_supervisado`, `redes_neuronales` o `hibrido`.

Si usas MLflow, añade el extra:

```bash
uv sync --extra dev --extra supervisado --extra mlflow_tracking
```

---

## Primeros pasos tras generar

```bash
cd nombre_proyecto

# Ver todos los comandos disponibles
make help

# Ejecutar el pipeline completo
make run

# Verificar que todo arranca correctamente
make smoke

# Lanzar JupyterLab para exploración
make lab
```

---

## Colocar los datos

El pipeline espera un archivo CSV en la raíz del proyecto:

```
nombre_proyecto/
└── dataset.csv    ← coloca aquí tu dataset
```

El nombre del archivo y la columna target se configuran en `main.py`:

```python
DATA_FILE  = 'dataset.csv'
TARGET_COL = 'target'
```

---

## Actualizar un proyecto ya generado

Si dskit publica una nueva versión, puedes actualizar tu proyecto sin perder los cambios que hayas hecho:

```bash
cd nombre_proyecto
copier update --trust
```

Copier aplica solo los cambios del template, respetando tus modificaciones locales.

---

## Siguiente paso

- Consulta [Variables del wizard](Variables-del-wizard) para entender todas las opciones
- Consulta [Tipos de ML](Tipos-de-ML) para ver qué código se genera según el `ml_type`
- Consulta [Comandos y Makefile](Comandos-y-Makefile) para la referencia completa de comandos