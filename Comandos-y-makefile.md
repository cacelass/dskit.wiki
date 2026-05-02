<html><head></head><body><h1>Comandos y Makefile</h1>
<p>Todos los comandos del proyecto están disponibles con <code>make</code>. Ejecuta <code>make help</code> dentro del proyecto generado para ver la referencia rápida.</p>
<hr>
<h2>Referencia completa</h2>
<h3>Entorno</h3>

Comando | Descripción
-- | --
make setup | Instala dependencias core + dev + extras del tipo ML
make install-deps | Solo dependencias del tipo ML (sin dev)
make info | Muestra versiones de Python y paquetes instalados


<hr>
<h2>Flujo de trabajo típico</h2>
<pre><code class="language-bash"># 1. Activar entorno
source .venv/bin/activate

# 2. Colocar dataset
cp /ruta/a/mi/dataset.csv .

# 3. Ajustar configuración en main.py
#    DATA_FILE, TARGET_COL, SCALER_TYPE, TEST_SIZE, USE_PCA

# 4. Explorar datos
make lab
# Abrir notebooks/0-0-...-DescargaDatos.ipynb

# 5. Ejecutar pipeline completo
make run

# 6. Revisar resultados
#    reports/resultados_*.csv      → métricas comparativas
#    reports/figures/              → gráficas generadas

# 7. Iterar
make clean-models   # limpiar modelos anteriores
make run            # re-entrenar con cambios
</code></pre></body></html>