# Cambios

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/); versiones según
[SemVer](https://semver.org/lang/es/). Cada versión publicada tiene su etiqueta `vX.Y.Z` y su
release en GitHub; desde la 0.1.8, también su paquete en PyPI. Las versiones anteriores a la
0.1.6 no tienen etiqueta: se publicaron solo en la rama principal.

## [Sin publicar]

## [0.1.9] — 2026-12-24

### Seguridad
- Analizar un repositorio ajeno cuyo `.git/config` definiera `core.fsmonitor` ejecutaba ese programa.
  Ahora se anula en las llamadas a git. Un repositorio clonado no trae esa configuración; sí puede
  traerla uno recibido como carpeta o ZIP.

### Interno
- CI: comprobación de tipos con mypy y cobertura mínima en todos los jobs de tests.

## [0.1.8] — 2026-12-02

### Añadido
- Publicado en PyPI: `pipx install checkforge` o `pip install checkforge`.
- Política de seguridad (`SECURITY.md`) con aviso privado de vulnerabilidades.

### Interno
- Licencia declarada en formato SPDX y CI con Python 3.15.
- El CI mide la cobertura de tests (ramas incluidas) y exige un mínimo; permisos mínimos del token.

## [0.1.7] — 2026-11-30

### Añadido
- Opción `--version`.

## [0.1.6] — 2026-11-30

### Añadido
- Captura de la salida en el README.

### Corregido
- `git_hotspots`: la rama actual y la rama por defecto del remoto ya no salen como obsoletas.

## 0.1.5 — 2026-11-04

### Cambiado
- Si un check no se puede ejecutar, la salida es 2 (análisis incompleto) en vez de pasar por
  verde. Un check que no aplica (por ejemplo, `git_hotspots` fuera de un repositorio git) no
  cuenta como fallo.

## 0.1.4 — 2026-11-04

### Corregido
- `dead_files`: los proyectos con estructura `src/` ya no dan falsos huérfanos.
- `--only` y `--skip` rechazan los nombres de check desconocidos (salida 2).

## 0.1.3 — 2026-11-04

### Corregido
- Los ficheros con nombres no ASCII (tildes, eñes) se saltaban en silencio: git escapaba la ruta.
  Ahora se usa `core.quotePath=false`.
- `readme_drift`: `~=` y `==` también fijan la versión mínima de Python.
- `git_hotspots` ya no lista ficheros borrados.
- `secrets` sin git: un repositorio dentro de una carpeta `venv/` o `build/` no se analizaba.

## 0.1.2 — 2026-11-04

### Añadido
- `secrets`: claves de OpenAI (`sk-`, `sk-proj-`) y Anthropic (`sk-ant-`), `github_pat_`, `xoxe-`
  de Slack, `rk_` de Stripe y claves privadas cifradas y PGP.

### Corregido
- `secrets`: el patrón «OpenAI/Stripe» solo detectaba las claves de Stripe.
- `stale_deps` marcaba `conftest` y los paquetes de `src/` como dependencias sin declarar; los
  módulos locales se toman de los `.py` versionados.

## 0.1.1 — 2026-10-21

### Añadido
- Check `readme_drift`: versión de Python y órdenes de la CLI del README frente a `pyproject.toml`.
- Plugin de ejemplo para JavaScript (`js_stale_deps`).

### Cambiado
- El proyecto pasa a llamarse checkforge: el nombre inicial ya lo usaba otra herramienta en PyPI.

### Corregido
- `secrets` no detectaba variables con prefijo (`smtp_password`, `DATABASE_PASSWORD`), anotaciones
  de tipo (`clave: str = "..."`) ni asignaciones por subíndice.
- `stale_deps` confundía un fichero de dependencias vacío con uno inexistente.
- Menos falsos positivos en `dead_files` (imports relativos, puntos de entrada de
  `[project.scripts]`, `python -m`, directorios de Ansible y scripts), `readme_drift` (ignora los
  bloques de código y solo cuenta versiones dadas como requisito) y `stale_deps` (herramientas
  que no se importan, como ruff o pytest, y dependencias que carga otra, como `python-multipart`).

## 0.1.0 — 2026-07-25

### Añadido
- Primera versión: núcleo con arquitectura de plugins (entry points) y cuatro checks: `secrets`,
  `dead_files`, `git_hotspots` y `stale_deps`.

[Sin publicar]: https://github.com/jl-segurayuste/checkforge/compare/v0.1.9...HEAD
[0.1.9]: https://github.com/jl-segurayuste/checkforge/releases/tag/v0.1.9
[0.1.8]: https://github.com/jl-segurayuste/checkforge/releases/tag/v0.1.8
[0.1.7]: https://github.com/jl-segurayuste/checkforge/releases/tag/v0.1.7
[0.1.6]: https://github.com/jl-segurayuste/checkforge/releases/tag/v0.1.6
