# Desafío 3: Procesamiento de Lenguaje Natural I

Este repositorio contiene la resolución del Desafío Nº 3 de la materia **Procesamiento de Lenguaje Natural I** (Especialidad en Inteligencia Artificial, FIUBA).

La resolución paso a paso se encuentra en `Desafio_3_Resolucion.ipynb`. Utiliza el corpus local `libro/El_Mundo_Perdido_Conan_Doyle.pdf` para entrenar un modelo de lenguaje a nivel de caracteres.

## Integrantes
* Cesar Orellana

## Requisitos Previos
Para la gestión de dependencias y entornos, utilizamos **uv**, una herramienta extremadamente rápida para la gestión de proyectos de Python.

### Configuración del entorno

1. **Instalar `uv`**:
   Si aún no lo tienes, puedes instalarlo siguiendo las instrucciones oficiales en [astral.sh/uv](https://astral.sh/uv).

2. **Sincronizar el proyecto**:
   Dentro de la carpeta raíz del proyecto, ejecuta el siguiente comando para instalar las dependencias definidas en `pyproject.toml` (o `uv.lock`):

   ```bash
   uv sync
   ```

   En macOS con procesador Intel se usa Python 3.11 y TensorFlow 2.16.2, configurados en `.python-version` y `pyproject.toml`. Si ya existía un entorno creado con otra versión de Python, eliminar únicamente el entorno local y recrearlo:

   ```bash
   rm -rf .venv
   uv lock
   uv sync
   uv run python -c "import tensorflow as tf; print(tf.__version__)"
   ```
