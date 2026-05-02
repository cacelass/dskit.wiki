<html><head></head><body><h1>Bienvenido a la wiki de dskit</h1>
<p><strong>dskit</strong> es una plantilla <a href="https://copier.readthedocs.io">Copier</a> para proyectos de Machine Learning en Python. Genera proyectos estructurados, reproducibles y listos para producción en segundos, con código adaptado al tipo de ML que necesitas.</p>
<blockquote>
<p><strong>Versión actual:</strong> <code>1.1.3</code> · Python 3.10–3.13 · Gestor de entornos: <code>uv</code></p>
</blockquote>
<hr>
<h2>¿Qué hace dskit?</h2>
<p>En lugar de empezar desde cero cada proyecto, dskit genera una arquitectura completa de código real — no vacía — adaptada a tu caso de uso. Responde un breve wizard y obtienes:</p>
<ul>
<li>Código funcional desde el primer <code>make run</code></li>
<li>Tests pytest condicionados al tipo de ML elegido</li>
<li>Makefile con todos los targets del flujo de trabajo</li>
<li>Notebooks numerados por fase</li>
<li>Documentación Sphinx lista para construir</li>
</ul>
<hr>
<h2>Páginas de esta wiki</h2>

Página | Qué cubre
-- | --
Inicio rápido | Instalación, generación del primer proyecto, primeros pasos
Variables del wizard | Todas las opciones de configuración y su efecto
Tipos de ML | Supervisado, no supervisado, redes neuronales, híbrido
Estructura del proyecto | Qué archivos se generan y para qué sirve cada uno
Comandos y Makefile | Referencia completa de make y comandos uv
Extender la plantilla | Cómo añadir modelos, variables y preguntas nuevas
Troubleshooting | Problemas frecuentes y cómo resolverlos
Changelog | Historial de versiones


<hr>
<h2>Inicio rápido (TL;DR)</h2>
<pre><code class="language-bash"># 1. Instalar copier (una sola vez)
pipx install copier

# 2. Generar tu proyecto
copier copy --trust gh:cacelass/dskit mi_proyecto

# 3. Arrancar
cd mi_proyecto
make run
</code></pre>
<p>Para la documentación completa de instalación y primeros pasos, ve a <a>Inicio rápido</a>.</p></body></html># Bienvenido a la wiki de dskit

**dskit** es una plantilla [[Copier](https://copier.readthedocs.io/)](https://copier.readthedocs.io) para proyectos de Machine Learning en Python. Genera proyectos estructurados, reproducibles y listos para producción en segundos, con código adaptado al tipo de ML que necesitas.

> **Versión actual:** `1.1.3` · Python 3.10–3.13 · Gestor de entornos: `uv`

---

## ¿Qué hace dskit?

En lugar de empezar desde cero cada proyecto, dskit genera una arquitectura completa de código real — no vacía — adaptada a tu caso de uso. Responde un breve wizard y obtienes:

- Código funcional desde el primer `make run`
- Tests pytest condicionados al tipo de ML elegido
- Makefile con todos los targets del flujo de trabajo
- Notebooks numerados por fase
- Documentación Sphinx lista para construir

---

## Páginas de esta wiki

| Página | Qué cubre |
|---|---|
| [Inicio rápido](Inicio-rápido) | Instalación, generación del primer proyecto, primeros pasos |
| [Variables del wizard](Variables-del-wizard) | Todas las opciones de configuración y su efecto |
| [Tipos de ML](Tipos-de-ML) | Supervisado, no supervisado, redes neuronales, híbrido |
| [Estructura del proyecto](Estructura-del-proyecto) | Qué archivos se generan y para qué sirve cada uno |
| [Comandos y Makefile](Comandos-y-Makefile) | Referencia completa de `make` y comandos `uv` |
| [Extender la plantilla](Extender-la-plantilla) | Cómo añadir modelos, variables y preguntas nuevas |
| [Troubleshooting](Troubleshooting) | Problemas frecuentes y cómo resolverlos |
| [Changelog](Changelog) | Historial de versiones |

---

## Inicio rápido (TL;DR)

```bash
# 1. Instalar copier (una sola vez)
pipx install copier

# 2. Generar tu proyecto
copier copy --trust gh:cacelass/dskit mi_proyecto

# 3. Arrancar
cd mi_proyecto
make run
```

Para la documentación completa de instalación y primeros pasos, ve a [Inicio rápido](Inicio-rápido).