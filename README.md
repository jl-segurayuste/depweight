# depweight

> **Archivado (diciembre de 2026).** Este repositorio ya no se mantiene. La última versión sigue en PyPI y funciona (`pip install depweight`), pero no recibirá cambios ni correcciones.

[![PyPI](https://img.shields.io/pypi/v/depweight.svg)](https://pypi.org/project/depweight/)
[![CI](https://github.com/jl-segurayuste/depweight/actions/workflows/ci.yml/badge.svg)](https://github.com/jl-segurayuste/depweight/actions/workflows/ci.yml)
[![Python 3.11–3.15](https://img.shields.io/badge/python-3.11%20%E2%80%93%203.15-blue.svg)](https://github.com/jl-segurayuste/depweight/blob/main/pyproject.toml)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-green.svg)](https://github.com/jl-segurayuste/depweight/blob/main/LICENSE)

No solo el grafo de dependencias — cuánto se usa *realmente* cada una, para
saber si de verdad la necesitas entera o solo hace falta una función suelta.

```
$ depweight analyze .

[NARROW] requests -- 1 uso(s) en 1 fichero(s)
         Revisa si de verdad necesitas requests entera: scripts/ping.py
[NARROW] pandas -- 0 uso(s) en 0 fichero(s)
         Declarada pero no se encontró ningún uso real.

Total: 2 dependencia(s) de uso estrecho de 8 analizada(s).
```

## Así se ve

![Salida de depweight sobre un proyecto de ejemplo](https://raw.githubusercontent.com/jl-segurayuste/depweight/main/docs/img/demo.svg)

<sub>Ejecución real sobre una pequeña API con dependencias que apenas se usan (todos los datos son ficticios).</sub>

## Por qué existe

Un grafo de dependencias te dice *qué* depende de *qué*, pero no *cuánto* de
verdad se usa. Es habitual arrastrar una librería entera (con su propio árbol
de subdependencias) para una sola llamada — `depweight` cuenta los usos
reales de cada dependencia declarada (vía AST, no regex) y señala las que
tienen un uso tan estrecho que merece la pena preguntarse si compensa.

## Instalación

Todavía no está en PyPI:

```bash
pipx install depweight    # recomendado para herramientas de línea de comandos
# o bien
pip install depweight
```

## Uso

```bash
depweight analyze .                       # solo las de uso estrecho
depweight analyze . --all                 # todas, incluidas las normales
depweight analyze . --threshold 5         # umbral de "estrecho" (por defecto 3)
depweight analyze . --json
depweight analyze . --fail-on-narrow      # código de salida 1 si hay alguna
                                          # código 2 si la ruta no existe o no es un directorio
```

Lee `requirements.txt`/`pyproject.toml` para las dependencias declaradas, y
recorre los ficheros `.py` rastreados por git (vía `git ls-files`, respeta
`.gitignore`) contando referencias reales a cada una vía `ast` — nunca
ejecuta el código analizado.

## Desarrollo

```bash
pip install -e ".[dev]"
ruff check .
pytest
```
