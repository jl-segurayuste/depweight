# Cambios

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/); versiones según
[SemVer](https://semver.org/lang/es/). Cada versión publicada tiene su etiqueta `vX.Y.Z` y su
release en GitHub; desde la 0.1.5, también su paquete en PyPI. Las versiones anteriores a la
0.1.3 no tienen etiqueta: se publicaron solo en la rama principal.

## [Sin publicar]

## [0.1.7] — 2026-12-24

### Seguridad
- Analizar un repositorio ajeno cuyo `.git/config` definiera `core.fsmonitor` ejecutaba ese programa.
  Ahora se anula en las llamadas a git. Un repositorio clonado no trae esa configuración; sí puede
  traerla uno recibido como carpeta o ZIP.

### Interno
- Descripción del paquete en PyPI igual que la del repositorio (faltaba la tilde de «cuánto»).

## [0.1.6] — 2026-12-10

### Corregido
- `analyze` sale con código 2 y un mensaje claro por stderr si la ruta no existe o no es un
  directorio. Antes terminaba con código 0 y «No aplica», así que un error al escribir la ruta
  pasaba en verde en un CI.

### Interno
- CI: comprobación de tipos con mypy y cobertura mínima en todos los jobs de tests.

## [0.1.5] — 2026-12-02

### Añadido
- Publicado en PyPI: `pipx install depweight` o `pip install depweight`.
- Política de seguridad (`SECURITY.md`) con aviso privado de vulnerabilidades.

### Interno
- Licencia declarada en formato SPDX y CI con Python 3.15.
- El CI mide la cobertura de tests (ramas incluidas) y exige un mínimo; permisos mínimos del token.

## [0.1.4] — 2026-11-30

### Añadido
- Opción `--version`.

## [0.1.3] — 2026-11-30

### Añadido
- Captura de la salida en el README.
- Más paquetes cuyo import se llama distinto (`psycopg2-binary`, `opencv-python-headless`,
  `pyzmq`, `dnspython`…).

### Corregido
- Los nombres de paquete se normalizan como en PyPI (PEP 503).

## 0.1.2 — 2026-11-04

### Corregido
- Los ficheros con nombres no ASCII (tildes, eñes) se saltaban en silencio: git escapaba la ruta.
  Ahora se usa `core.quotePath=false`.

## 0.1.1 — 2026-11-04

### Añadido
- Tabla de dependencias implícitas (Starlette/FastAPI, Flask, SQLAlchemy, Django, pydantic):
  `itsdangerous` o `python-multipart` nunca se importan, pero quitarlas rompe la aplicación. Solo
  cuentan si la dependencia que las carga está declarada y se usa, y el informe lo explica.

### Corregido
- Los nombres de paquete se comparaban distinguiendo mayúsculas: `Django` o `Pillow` salían con
  0 usos.

## 0.1.0 — 2026-07-28

### Añadido
- Primera versión: cuenta los usos reales (por AST, sin ejecutar nada) de cada dependencia
  declarada en `requirements.txt` o `pyproject.toml` y marca las de uso estrecho como candidatas
  a revisar.

[Sin publicar]: https://github.com/jl-segurayuste/depweight/compare/v0.1.7...HEAD
[0.1.7]: https://github.com/jl-segurayuste/depweight/releases/tag/v0.1.7
[0.1.6]: https://github.com/jl-segurayuste/depweight/releases/tag/v0.1.6
[0.1.5]: https://github.com/jl-segurayuste/depweight/releases/tag/v0.1.5
[0.1.4]: https://github.com/jl-segurayuste/depweight/releases/tag/v0.1.4
[0.1.3]: https://github.com/jl-segurayuste/depweight/releases/tag/v0.1.3
