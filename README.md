# Escaneo de licencias y SBOM de Flarum

## Proyecto analizado
- Repositorio: https://github.com/flarum/flarum (esqueleto de instalación)
- Versión / etiqueta: **v2.0.0** (última etiqueta estable a 2026-12-09; las posteriores son 2.0.0-rc.x anteriores en el tiempo)
- Commit: `62ff2a73052da182f87cf86a2b887ea377e95fb4`
- Fecha del commit: 2026-10-09T19:15:02+01:00
- Clonado con: `git clone --depth 1 --branch v2.0.0 https://github.com/flarum/flarum.git flarum`
- Núcleo resuelto por Composer: **flarum/core 2.0.2** (restricción `^2.0.0` del composer.json)
- Fecha del análisis: 2026-12-09

## Entorno
- Sistema operativo: macOS 27.0.1 (build 26A434), Apple M5 Pro (arm64)
- RAM: 24 GB (25 769 803 776 bytes)
- Núcleos: 18
- PHP 8.4.28 (Homebrew `php@8.4`), Composer 2.11.3
- Python 3.12.16 (entorno virtual creado con uv)

## Instalación de dependencias
```bash
brew install php composer php@8.4 libmagic
cd flarum
export PATH=/opt/homebrew/opt/php@8.4/bin:$PATH
composer install --no-interaction --no-progress
```
- Resultado: exit 0, 12,6 s. El repositorio no incluye `composer.lock`, así que Composer resolvió las versiones más recientes compatibles y generó el `composer.lock` adjunto.
- Paquetes instalados: 168 (168 de producción, 0 de desarrollo; el composer.json no define `require-dev`). `vendor/` ocupa 87 MB.

## ScanCode
```bash
uv venv -p 3.12 sc-venv
uv pip install -p sc-venv/bin/python "scancode-toolkit[full]==33.0.0"
export TYPECODE_LIBMAGIC_PATH=/opt/homebrew/lib/libmagic.dylib
export TYPECODE_LIBMAGIC_DB_PATH=/opt/homebrew/share/misc/magic.mgc
```
- ScanCode Toolkit **33.0.0** (Output Format 4.1.0, SPDX License List 3.28)

## Escaneo
Ejecutado desde la raíz del proyecto (incluye `vendor/`); los resultados se escribieron en `../resultados`, fuera del directorio escaneado:
```bash
scancode --license --copyright --package --info -n 4 \
  --json-pp ../resultados/scan.json \
  --spdx-tv ../resultados/sbom.spdx \
  --cyclonedx ../resultados/sbom.cdx.json .
```
- Inicio: 2026-12-09T13:04:09Z — Fin: 2026-12-09T14:25:42Z
- Duración: **4892,7 s (≈ 81 min 33 s)** (ScanCode reporta total 4891,41 s; scan:packages 589,50 s)
- Recursos: 13 549 (11 409 archivos y 2 140 directorios, 57,32 MB). Velocidad: 2,34 archivos/s
- Exit code 0. "Errors count: 0"; ningún archivo con `scan_errors` en scan.json.
- Resultados: 502 paquetes y 4 648 dependencias detectados en scan.json; 490 componentes en sbom.cdx.json.

## Incidencias, exclusiones y dependencias no instaladas
1. **PHP 8.6 incompatible**: `composer install` con el PHP por defecto de Homebrew (8.6.0) falló porque `laminas/laminas-stratigility` (requerido por flarum/core) solo admite hasta PHP 8.5. Se instaló `php@8.4` y se repitió la instalación con éxito.
2. **libmagic ausente**: ScanCode no arrancaba (`NoMagicLibError`). Se instaló `libmagic` con Homebrew y se indicó su ruta mediante `TYPECODE_LIBMAGIC_PATH` y `TYPECODE_LIBMAGIC_DB_PATH`.
3. **Python**: el Python del sistema es 3.15; ScanCode se instaló en un entorno virtual con Python 3.12.
4. **Primer intento de instalar ScanCode** falló por un error DNS transitorio al acceder a PyPI; el reintento funcionó.
5. **Caché de paquetes de ScanCode**: el log muestra 6 veces `ERROR: Failed to load package cache` (`re.error: bad escape \z at position 27`) y 3 veces `Inconsistent Package cache: rebuilding index`. El escaneo continuó y terminó sin errores contabilizados y con paquetes detectados, pero esta incidencia puede explicar la baja velocidad y no se ha verificado si afecta a la detección de paquetes.
6. Avisos no bloqueantes: `UserWarning` por usar la libarchive del sistema en vez del plugin `extractcode-libarchive`, y 4 avisos "Some characters could not be decoded, and were replaced with REPLACEMENT CHARACTER".
7. **Exclusiones**: ninguna. Se escaneó todo el directorio, incluida la carpeta `.git` del clon superficial.
8. **Dependencias no instaladas**: ninguna de `require`. No se instalaron los 40 paquetes sugeridos (`suggest`) ni dependencias JavaScript/npm (el esqueleto no tiene package.json; los assets ya vienen compilados en los paquetes de Composer).
