# Troubleshooting

Problemas frecuentes al usar dskit y cómo resolverlos.

---

## El wizard no muestra algunas preguntas

**Síntoma:** Una pregunta de `copier.yml` no aparece en el wizard aunque debería.

**Causa más común:** El comentario encima de esa variable en `copier.yml` contiene caracteres Unicode (`─`, `—`, `«`, `»`, etc.). Copier falla silenciosamente al parsear la variable siguiente a un comentario con Unicode.

**Diagnóstico:**

```bash
cat -A copier.yml | grep -n "M-b"
```

Cualquier línea con `M-b` tiene caracteres non-ASCII.

**Solución:** Reemplazar los caracteres Unicode por ASCII puro:

```yaml
# ANTES (rompe Copier)
# ─── Tipo de tarea ───

# DESPUÉS (correcto)
# --- Tipo de tarea ---
```

---

## `.copier-answers.yml` no se genera

**Síntoma:** Tras `copier copy`, el archivo `.copier-answers.yml` no aparece en el proyecto generado.

**Causas posibles:**

1. `_answers_file` no está en las primeras líneas de `copier.yml`
2. Hay un carácter Unicode en un comentario encima de `_answers_file`

**Solución:**

Asegúrate de que `copier.yml` empieza así (sin Unicode antes de `_answers_file`):

```yaml
# copier.yml

_answers_file: .copier-answers.yml

project_name:
  ...
```

---

## `copier copy` ignora mis cambios locales

**Síntoma:** Edité archivos del template pero los cambios no aparecen en el proyecto generado.

**Causa:** Estás usando `--vcs-ref`. Copier lee del repositorio Git remoto, no del sistema de archivos local.

**Solución:** Commitear y pushear antes de probar:

```bash
git add -A
git commit -m "fix: descripcion"
git push origin develop
copier copy --trust --vcs-ref develop gh:cacelass/dskit /tmp/test
```

O probar sin `--vcs-ref` para leer localmente:

```bash
copier copy --trust ./dskit /tmp/test-local
```

---

## `uv sync` falla tras generar

**Síntoma:** Copier termina pero el paso de `uv sync` da error.

**Solución:** Ejecutarlo manualmente con el `ml_type` correcto:

```bash
cd nombre_proyecto
uv sync --extra dev --extra supervisado
# Sustituir "supervisado" por: no_supervisado | redes_neuronales | hibrido
```

Si también usas MLflow:

```bash
uv sync --extra dev --extra supervisado --extra mlflow_tracking
```

---

## `make run` falla con `FileNotFoundError: dataset.csv`

**Síntoma:** El pipeline arranca pero no encuentra el dataset.

**Causa:** El archivo CSV no está en la raíz del proyecto.

**Solución:** Copiar el dataset a la raíz, o cambiar la ruta en `main.py`:

```python
DATA_FILE = 'dataset.csv'         # relativo a la raíz
# o ruta absoluta:
DATA_FILE = '/ruta/absoluta/a/mi/datos.csv'
```

---

## `make smoke` falla pero `make test` pasa

**Síntoma:** Los tests de humo fallan, el resto no.

**Causa:** Los tests de humo (`@pytest.mark.smoke`) verifican que el pipeline arranca de extremo a extremo con datos reales. Necesitan que el dataset esté disponible.

**Solución:** Ejecutar primero `make data` para generar los datos procesados, o ajustar las fixtures en `tests/conftest.py` para apuntar a tus datos.

---

## Error de importación de XGBoost o LightGBM

**Síntoma:** `ModuleNotFoundError: No module named 'xgboost'`

**Causa:** El extra no se instaló correctamente.

**Solución:**

```bash
uv add xgboost    # o lightgbm
# o reinstalar todo
uv sync --extra dev --extra supervisado
```

---

## TensorBoard no muestra datos

**Síntoma:** `make tb` lanza TensorBoard pero no aparecen runs.

**Causa posible:** El directorio de logs está vacío porque el entrenamiento no ha corrido aún, o los logs están en una ruta distinta.

**Solución:**

1. Ejecutar primero `make train` o `make run`
2. Verificar que `RUNS_DIR` en `utils/paths.py` apunta a `runs/`
3. Asegurarse de que TensorBoard apunta al directorio correcto:

```bash
tensorboard --logdir runs/
```

---

## `copier update` genera conflictos

**Síntoma:** Al actualizar, Copier muestra diferencias entre la plantilla nueva y tu código modificado.

**Comportamiento esperado:** Es normal si has editado archivos generados. Copier presenta las diferencias y te pide confirmar cada cambio.

**Recomendación:** Para archivos que sabes que vas a modificar mucho (como `make_dataset.py`), edítalos libremente — Copier no los sobreescribe sin avisar. Los cambios del template que no afecten a tus ediciones se aplican limpiamente.

---

## Slug inválido

**Síntoma:** Copier rechaza el `project_slug` con un mensaje de validación.

**Causa:** El slug contiene caracteres no permitidos.

**Regla:** Solo `[a-z][a-z0-9_]*` — empieza por letra minúscula, solo letras minúsculas, números y guión bajo.

Los espacios y guiones de `project_name` se convierten automáticamente a `_`. Si el nombre empieza por número, el slug falla — prefija con una letra.

```
project_name: "2024 Proyecto"   → slug: "2024_proyecto"  ✗
project_name: "Proyecto 2024"   → slug: "proyecto_2024"  ✓
```