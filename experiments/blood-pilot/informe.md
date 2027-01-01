# Piloto Blood para xyz-scrcpy — informe

Fecha: 2027-01-01. Solo en la VM de Muse; sin tocar el PC ni los repos de Cloud.

## Qué se hizo
- Inspeccionado el instalador oficial (798 líneas, SHA-256 fail-closed, HTTPS) e instalado Blood **0.0.30** en `~/workspace/blood-pilot/.blood` (246 MB). Clang del sistema: 23.1.8 (pide 16+).
- Leída la guía para agentes incluida (SKILL.md, 239 líneas).
- Escrito un mini-monitor tipo xyz-scrcpy (`monitor/main.blood`, ~45 líneas): ejecuta `adb devices`, parsea dispositivos en estado `device`, construye el comando scrcpy. Sin adb usa salida simulada (`--sim`). 2 tests incluidos.

## Números medidos
| Métrica | Blood | Python equivalente |
|---|---|---|
| `blood check` (frío / caliente) | 0,38 s / ~0,01 s | — |
| Tests | 1,0 s (2/2) | — |
| Compilación a binario | 2,5 s | — |
| Tamaño | 237 KB ELF stripped | script 584 B + intérprete |
| Arranque (20 ejecuciones) | 0,031 s total (~1,5 ms/vez) | 0,84 s total (~42 ms/vez) |

Arranque ~27× más rápido que Python; binario único sin venv ni intérprete.

## Qué funcionó
- Instalación limpia y verificada; `blood new/check/test/run/build` sin fricción.
- La stdlib cubre procesos (`std.sys.Process.run`), args y strings sin dependencias.
- Errores del compilador claros: el único fallo (try con 2 errores) se resolvió con el mensaje exacto que dio.
- Efectos en la firma (`needs { Process, Stdio, Env }`): se ve qué toca cada función.

## Qué dolió / riesgos
- Pre-alfa 0.0.30: sin compatibilidad antes de 1.0; la sintaxis de la guía ya cambió entre versiones (tabla "write this, not that").
- Windows experimental en toda la 0.x (Clang + lld-link + MSVC + SDK); xyz-scrcpy soporta Windows con Task Scheduler y vendor/adb.exe.
- Sin ecosistema: psutil, TUI, systemd/Task Scheduler y empaquetado habría que reimplementarlos a mano.
- Toolchain pesado para lo que es (246 MB) y binario dinámico (glibc), no estático.

## Veredicto para xyz-scrcpy
**Esperar, con piloto guardado.** El encaje técnico es real (monitor/servicio = binario nativo, arranque instantáneo, Linux primero), pero migrar hoy sería apostar el proyecto a un lenguaje que rompe compatibilidad cada pocas semanas y con Windows experimental. Recomendación: mantener Python, reevaluar cuando Blood llegue a 0.1/1.0 o estabilice Windows; si Cloud quiere, el siguiente paso sería portar solo el monitor como experimento en rama, sin tocar el principal.
