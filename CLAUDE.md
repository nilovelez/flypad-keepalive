# Flypad Bridge

Puente que permite usar el mando **Parrot Flypad** (Bluetooth LE) en simuladores de dron de PC
(Liftoff, Uncrashed) presentándolo como un mando virtual de Xbox 360.

Código: `flypad_bridge.py` es el núcleo (búsqueda, conexión, mando virtual) y la versión de consola;
informa de estados con un objeto «reporter». `flypad_keepalive.py` es la ventana gráfica (Tkinter,
480×360, imágenes de `assets/` diseñadas por Nilo): ejecuta el bridge en un hilo con su propio bucle
asyncio y recibe los eventos por una cola. El `.exe` se genera a partir de la ventana gráfica.
Probado 10+ minutos seguidos en Uncrashed sin cortes.

## Idioma

Todo lo público va en **inglés**: README y demás páginas públicas, textos de la aplicación (mensajes,
logs, ayuda de la línea de comandos), docstrings, comentarios del código y mensajes de commit.
En español solo este `CLAUDE.md`. `guppy/` va en inglés.

## Project status (Guppy)

This project publishes its status to Guppy, Nilo's project manager (https://github.com/manuelstone/guppy). Everything Guppy-related lives in `guppy/`, written in English:

- `guppy/STATUS.md`: extended status and work log, for agents working on this project. It is never synced anywhere.
- `guppy/STATUS.json`: public summary, following the status contract (https://github.com/manuelstone/guppy/blob/main/docs/status-contract.md). `.github/workflows/guppy-sync.yml` copies it to Guppy every time it changes on the default branch, and from there it goes to a public website. Never put private information, credentials or secrets in it.

At the end of every work session on the project, even if `status` stays the same:

1. Update the Status section of `guppy/STATUS.md` and add a brief entry at the top of its Log.
2. Update `guppy/STATUS.json`: change `status` if it changed, rewrite `status_text` so it says where the project stands now, and always take new `last_update` and `last_update_unix`. They record when the status was last reported, not when `status` last changed: an `active` project gets new dates after every session. Take both dates from a single timestamp: `ts=$(date +%s); date -d "@$ts" '+%Y-%m-%d %H:%M:%S %z'; echo "$ts"` (GNU date; the contract has the macOS and PowerShell versions).
3. Commit both files with the rest of the session's changes and push to the default branch.

Statuses: `active` (being worked on), `blocked` (waiting for something outside the project), `inactive` (not being worked on: paused, or finished and working), `planned` (decided, not started), `archived` (put away by Nilo). Only Nilo archives a project: never set `archived`, nor suggest it, on your own. A finished, released or paused project is `inactive`.

`status_text`: one or two sentences, under 200 characters, plain text. Say where the project stands and what comes next; if blocked, start with what it is waiting for and from whom. Self-contained: no relative dates, name versions and third parties. Rewrite it in full each time; the history goes in the Log.

When Nilo asks to change this project's data in Guppy (its icon, title, description, type or status), edit `guppy/STATUS.json` following the contract, commit and push to the default branch: the sync publishes it. A change of only the icon, title, description or type does not touch the dates. `icon` is any public URL, ideally a square 128×128 PNG. If it is on the WordPress.org CDN (`ps.w.org`), it ends in `?t=<unix time>`: write a new timestamp every time the image changes there, because the CDN caches each URL for a very long time. Never edit the Guppy repo for this.

Do not use CHANGELOG.md for this: it is for users. Do not edit `guppy-sync.yml`. If the Guppy sync action fails, read its log in the Actions tab and tell Nilo.

## Protocolo BLE del Flypad

Extraído decompilando FreeFlight Mini 5.5.9 (`com.parrot.freeflight3.RemoteController` y
`FrameResolver`). Internamente Parrot llama al Flypad "Tinos". El chip es un CSR uEnergy.

| Qué | UUID |
|---|---|
| Servicio | `9e35fa00-4344-44d4-a2e2-0c7f6046878b` |
| Entradas, mando → PC (notify) | `9e35fa01-4344-44d4-a2e2-0c7f6046878b` |
| Comandos, PC → mando (write) | `9e35fa02-4344-44d4-a2e2-0c7f6046878b` |

- Se anuncia con un nombre que contiene `FLYPAD`. No requiere emparejamiento.
- **Frame de entrada**: 7 bytes `[batería, botones_lo, botones_hi, der_X, der_Y, izq_X, izq_Y]`.
  - Batería en %.
  - Ejes: centro 128. Valor = (b - 128). En los ejes Y hay que invertir el signo (arriba = positivo).
  - Botones (máscara de 16 bits `lo | hi<<8`):
    `TAKEOFF 0x001, B1 0x002, B2 0x004, B3 0x008, B4 0x010, R1 0x020, R2 0x040, L1 0x080, L2 0x100,
    JOY_LEFT (pulsar) 0x200, JOY_RIGHT (pulsar) 0x400`.
- **Comando LED** (2 bytes a `9e35fa02`): byte0 `0xA7` = verde, `0xC7` = rojo; byte1 `0xD1` = vibrar,
  `0x00` = no vibrar. La app oficial solo lo envía al conectar y cuando cambia la batería; no hay
  ningún heartbeat periódico. El bridge tuvo un keep-alive que reenviaba `A7 00`; se quitó
  (2026-10-08) porque se comprobó que la conexión GATT aguanta sin él.
- Existe además un servicio OTA de actualización de firmware (`9e35fb01-…`, bootloader CSR).
  No tocarlo.

## Lo que NO funciona (no repetir)

- **Emparejarlo en Windows o conectarlo por USB**: en los dos casos Windows lo ve como un mando HID
  nativo, pero se desconecta a los 60-120 s. Por eso se usa la conexión GATT directa.
- **Mantenerlo vivo por USB**: por USB es `VID 0x19CF / PID 0x5200` ("FLYPAD Controller"). Declara
  un output report de 5 bytes, pero escribir en él **cuelga el proceso**, que ni siquiera responde a
  Ctrl+C. Por USB no hay canal de escritura útil.
- **Firmware alternativo**: no existe. La app no trae ninguna imagen del firmware del Flypad (solo
  las de los drones Mambo y Swing). Descartado.

## Driver ViGEmBus

- `vgamepad` necesita el driver de sistema **ViGEmBus**. El `.exe` de PyInstaller NO lo instala: en un
  PC sin el driver, fallará al crear el mando virtual.
- **Versión de referencia: ViGEmBus v1.22.0**
  (https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0). Comprobado: se desinstaló el driver que
  instala `pip install vgamepad`, se instaló esta versión y el bridge sigue funcionando perfectamente.
  Copia guardada en `drivers/` (instalador, licencia BSD-3 y `drivers/README.md` con SHA-256 y firma).
- **Error cuando falta el driver** (reproducido en Marcianito, sin ViGEmBus): salta ya en
  `import vgamepad` (no al crear el mando), porque `vgamepad/win/virtual_gamepad.py` crea un bus
  global `VBUS = VBus()` al importarse. Es una `Exception` genérica con el texto
  `VIGEM_ERROR_BUS_NOT_FOUND` (código `0xE0000001`). El bridge la reconoce por ese texto y muestra
  un mensaje con el enlace a ViGEmBus v1.22.0.
- `pip install vgamepad` (al compilar el paquete desde fuente) lanza el instalador MSI de ViGEmBus
  que trae dentro, y no es la v1.22.0. Si aparece al preparar un entorno, cancelarlo: el paquete se
  instala igual.
- ViGEmBus está descontinuado por su autor (Nefarius, 2023), pero sigue funcionando en
  Windows 10 y 11. Por eso conviene guardar una copia del instalador en el repo.

## Build del .exe

- `.\build.ps1` → `dist\FlypadKeepalive.exe` (un solo archivo, ventana gráfica sin consola, ~15 MB). Crea `.venv` con
  `requirements-build.txt` (PyInstaller 6.22.3) si no existe. Se compila en Marcianito.
- `flypad_keepalive.spec` mete a mano `vgamepad/win/vigem/client/x64/ViGEmClient.dll` en esa misma
  ruta (vgamepad la carga relativa a su paquete). El spec localiza vgamepad con `find_spec` sin
  importarlo, porque importarlo falla si no está ViGEmBus (Marcianito no lo tiene).
- Incluye solo los `.png` de `assets/` (no los `.psd`/`.ai` de diseño) y `assets/app-icon/icon.ico`,
  que es a la vez el icono del `.exe` y el de la ventana (`iconbitmap`).
- No se incluyen los MSI viejos de ViGEmBus que trae vgamepad, ni `guppy/` ni `drivers/`
  (comprobado con `pyi-archive_viewer --list`).
- Los avisos de `winrt.windows.*` que salen en `build\...\warn-*.txt` son paquetes opcionales que
  tampoco están en el entorno normal; el escaneo BLE funciona desde el .exe.
- El `build.ps1` no usa `$ErrorActionPreference = "Stop"`: PyInstaller escribe en stderr y
  PowerShell lo cortaría. Los fallos se detectan con `$LASTEXITCODE`.

## Entorno

- Windows 11, Python 3. Dependencias: `bleak`, `vgamepad`.
- Para ahorrar batería, el Flypad puede ir enchufado por USB solo para cargar mientras los datos
  van por Bluetooth. Tiene que estar encendido en modo Bluetooth y sin conectar a ningún móvil.
