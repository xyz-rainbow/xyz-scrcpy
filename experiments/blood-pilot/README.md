# Piloto Blood — mini-monitor

Experimento aislado para probar [Blood](https://blood-lang.org), un lenguaje de
sistemas nuevo (pre-alfa, pensado para agentes de IA), reescribiendo en miniatura
el monitor de xyz-scrcpy: ejecuta `adb devices`, parsea los dispositivos en
estado `device` y construye el comando `scrcpy` que se lanzaría para cada uno.

**No forma parte del producto.** No toca el código Python, la CI ni el
empaquetado. Veredicto del piloto: el encaje técnico es real, pero conviene
esperar a que Blood estabilice (0.1/1.0 y Windows) antes de plantear migración.
Detalle y números en [`informe.md`](informe.md).

## Archivos

- `main.blood` — el mini-monitor (~45 líneas, con 2 tests incluidos).
- `package.blood` — manifiesto del paquete Blood.
- `informe.md` — informe del piloto: mediciones, riesgos y veredicto.

## Cómo probarlo

Blood es pre-alfa (piloto hecho con 0.0.30) y **Windows es experimental en
toda la serie 0.x**. Requisitos en Windows: LLVM/Clang, lld-link, herramientas
C++ de Visual Studio y el SDK de Windows. En Linux/macOS basta Clang 16+.

1. Instala Blood desde https://blood-lang.org (en Windows, descarga de las
   releases del proyecto; en Linux/macOS, el instalador oficial).
2. Entra en esta carpeta y comprueba la sintaxis y los tests:

   ```sh
   blood check
   blood test
   ```

3. Ejecútalo. Con `adb` en el PATH lista tus dispositivos reales; con `--sim`
   usa una salida simulada:

   ```sh
   blood run -- --sim
   blood run
   ```

4. Compila el binario nativo:

   ```sh
   blood build
   ```

## Resultados del piloto (Linux, Blood 0.0.30)

| Métrica | Blood | Python equivalente |
|---|---|---|
| `blood check` frío / caliente | 0,38 s / ~0,01 s | — |
| Compilación a binario | 2,5 s | — |
| Tamaño | 237 KB, binario único | script + intérprete |
| Arranque (20 ejecuciones) | 0,031 s (~1,5 ms/vez) | 0,84 s (~42 ms/vez) |

Arranque unas 27 veces más rápido que Python y sin venv. A cambio: sin
compatibilidad antes de la 1.0, Windows experimental y sin ecosistema
(psutil, TUI y empaquetado habría que reimplementarlos a mano).
