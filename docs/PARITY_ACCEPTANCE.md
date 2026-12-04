# Aceptación — completar en el repo destino

Proyecto: pyzig-rag (recuperación Python → Zig 0.16 + servidor MCP)
Commit de baseline: el clon local tras el autosync, antes de los cambios de paridad
Origen: Linux (POSIX) → Destino: Windows nativo (`win32`, CPython 3.12, Zig 0.16.0)
Procedencia de plantillas: `CrossPlatform-Parity/templates/PARITY_ACCEPTANCE.md`

## Adaptaciones (contrato + adaptador, sin duplicar el producto)

1. `pyzig/search.py`. Las conexiones SQLite se cierran con `contextlib.closing`.
   `with con:` sólo hace commit: en POSIX se puede borrar un fichero abierto, en
   Windows no (`PermissionError [WinError 32]`), así que los temporales de los
   tests no se podían limpiar.
2. `scripts/run_eval.py`. El módulo `resource` no existe en Windows: la métrica
   "pico de RSS del proceso" se resuelve ahora con un adaptador por plataforma
   (`resource.getrusage` en POSIX, `GetProcessMemoryInfo` vía ctypes en Windows)
   tras un mismo contrato `_peak_rss_mb()`.

## Resultados

`python -m pytest -q tests` → **200 passed, 23 skipped, 158 subtests**.
Antes: 3 errores en la colección (`ModuleNotFoundError: 'resource'`,
`'fastmcp'`) y fallos de limpieza de temporales.

`fastmcp` se instaló como dependencia del servidor MCP (`pip install fastmcp`);
el módulo `bwrap` sigue ausente en Windows y las recetas que lo requieren se
declaran no ejecutables aquí.

| Caso/contrato | Windows nativo | Evidencia |
| --- | --- | --- |
| Cerrar conexiones SQLite | DEMONSTRATED | `pyzig/search.py` |
| Métrica de RSS multiplataforma | DEMONSTRATED | `scripts/run_eval.py` `_peak_rss_mb()` |
| Suite completa | **200 passed** | `python -m pytest -q tests` |
| Compilación aislada (`bwrap`) | UNAVAILABLE | sin equivalente Win32; declarado |

Veredicto: **PASS** — la suite pasa en Windows; la única capacidad ausente es el
sandbox `bwrap`, documentada, no sustituida por un fallback inseguro.