# Troubleshooting

---

## El wizard no muestra algunas preguntas

**Causa:** El comentario encima de esa variable en `copier.yml` contiene caracteres Unicode.

**Diagnostico:**
```bash
cat -A copier.yml | grep -n "M-b"
```

**Solucion:** Reemplazar guiones largos y caracteres especiales por ASCII puro:
```yaml
# ANTES (rompe Copier)
# --- Configuración ---

# DESPUES (correcto)
# --- Configuracion ---
```

---

## `.copier-answers.yml` no se genera

**Causas posibles:**
1. El archivo placeholder no existe en `template/.copier-answers.yml`
2. Hay Unicode en un comentario cerca de `_answers_file`

**Solucion:** Verificar que existe `template/.copier-answers.yml` y que `_answers_file: .copier-answers.yml` esta en las primeras lineas de `copier.yml` sin Unicode cerca.

---

## `copier copy` ignora mis cambios locales

**Causa:** Estas usando `--vcs-ref`. Copier lee del repositorio Git remoto.

**Solucion:**
```bash
git add -A && git commit -m "..." && git push origin develop
copier copy --trust --vcs-ref develop gh:cacelass/dskit /tmp/test
```

O probar localmente sin `--vcs-ref`:
```bash
copier copy --trust ./dskit /tmp/test-local
```

---

## `uv sync` falla tras generar

```bash
cd nombre_proyecto
uv sync --extra dev --extra supervisado
# Sustituir "supervisado" por: no_supervisado | redes_neuronales | hibrido
```

Con features opcionales:
```bash
uv sync --extra dev --extra supervisado --extra api --extra optuna --extra duckdb
```

---

## `make run` falla con `FileNotFoundError: dataset.csv`

El pipeline espera el CSV en la raiz del proyecto. Copiar el dataset o cambiar la ruta en `main.py`:

```python
DATA_FILE = '/ruta/absoluta/a/mi/datos.csv'
```

---

## El slug colisiona con una libreria Python

Si el nombre del proyecto coincide con una libreria instalada (mlflow, sklearn, torch...) el import fallara porque Python carga el paquete del proyecto en vez de la libreria.

**Solucion:** Elegir un nombre distinto. Copier validara automaticamente a partir de v1.7.1 y avisara si el slug esta en la lista de nombres reservados.

---

## `make tune` tarda demasiado

Reducir `OPTUNA_TRIALS` en `main.py`:
```python
OPTUNA_TRIALS = 10  # default: 30
```

O pasar un timeout en segundos al llamar `tune_models()` directamente:
```python
tune_models(X_train, y_train, n_trials=50, timeout=120)
```

---

## La API devuelve 503 en `/predict`

El modelo no esta cargado. Ejecutar el pipeline de entrenamiento primero:
```bash
make train
# o
make run
```

Verificar que existen archivos `.joblib` en `models/` y `feature_names.joblib` en `models/artifacts/`.

---

## `make monitor` dice "X_train.csv no encontrado"

El monitoring carga `data/processed/X_train.csv` como referencia. Ejecutar primero:
```bash
make features
```

---

## TensorBoard no muestra datos

1. Ejecutar `make train` o `make run` primero
2. Verificar que existe el directorio `runs/`
3. Lanzar manualmente:
```bash
tensorboard --logdir runs/
```

---

## `copier update` genera conflictos

Es normal si has editado archivos generados. Copier muestra las diferencias y pide confirmar cada cambio. Para archivos que editas mucho (como `make_dataset.py`), Copier no los sobreescribe sin avisar.

---

## Conflictos de ramas al sincronizar develop y main

Si `git push origin main:develop` falla con "non-fast-forward":

```bash
git checkout develop
git pull origin develop --rebase
git push origin develop
```

---

## Tests fallan por falta de `pyarrow`

`pyarrow` es requerido por polars en el extra `redes_neuronales`. Instalarlo:
```bash
uv add pyarrow
```

O asegurarse de hacer `uv sync --extra redes_neuronales` (incluye pyarrow desde v1.4.0).