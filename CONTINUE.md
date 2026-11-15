# CONTINUE.md — pequen-usb

Última ejecución: 2026-11-15 ~01:55 (-03, athena)

## Estado del sistema
- Último commit estable: `80d45cf`
  `fix(gnome-extension): [Wave 2026-10-13_1] add GNOME Shell 51 support (metadata v6)`
- Árbol de trabajo: limpio (solo docs de esta wave).
- Backend verificado sano (2026-11-15): `usbguard.service` +
  `usbguard-dbus.service` activos, `pequen-usb-daemon.service` activo,
  DBus `org.pequen.USBGuard` responde `GetDevices` y `GetHistory(15)` con
  datos reales. Paquete Python editable en 1.0.2.
- Extensión: repo v6 instalada en
  `~/.local/share/gnome-shell/extensions/pequen-usb@esfingex.github.io`
  (schemas recompilados, `metadata.json` 644).

## Última wave
`docs/planning/wave_2026-11-15_2.md` — migración de memoria/workflow a
Giskard-Sys (`localhost:3500`); retirado Alicanto/CaveMem/BCF del proyecto.
Anterior: `docs/planning/wave_2026-11-15_1.md` — reinstalación de la extensión
tras detectar que un update de extensions.gnome.org la había degradado a v5
(incompatible con GNOME 51 → `OUT OF DATE`).

## Punto exacto de reanudación
1. Usuario cierra y reabre sesión (Wayland; no hay recarga en caliente).
2. Verificar: `gnome-extensions info pequen-usb@esfingex.github.io`
   → `Versión: 6`, `Estado: ACTIVE`.
3. Verificar indicador 🦉 en la barra superior: lista de extraíbles, badges
   🟢/🟡/🔴 y acciones montar/desmontar/remontar RW.
4. Si sigue `OUT OF DATE` tras login: `gnome-extensions disable` + `enable`,
   y si persiste, revisar `journalctl -f -o cat /usr/bin/gnome-shell`.

## Contexto/bloqueos
- Ninguno bloqueante.
- Memoria del proyecto: **Giskard-Sys** (`giskard-sys.service` activo en
  `localhost:3500`, DB `~/.giskard/dbs/pequen-usb.db`). El stack Alicanto/CaveMem
  quedó retirado; no usar sus comandos.
- Conocido: `gnome-extensions info` reporta el estado cacheado al login, no el
  del disco; no confundirlo con fallo de instalación.
- Deuda (detalle en la wave): `install.sh` no valida `version`/`shell-version`
  tras copiar, copia el `.zip` al directorio de la extensión y calcula
  `BIN_PATH` después del `pip install -e .`.
- `/etc/sudoers.d/pequen-usb` existe; su contenido no fue auditado (requiere
  password).
- ADR: el bump de `version` en metadata es requisito para que GNOME recargue
  la extensión tras `OUT OF DATE`; no eliminarlo.
