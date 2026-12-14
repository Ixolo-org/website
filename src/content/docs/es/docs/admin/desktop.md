---
title: "Escritorio Wayland (experimental)"
description: "KDE Plasma y LXQt sobre Qt 6 y el compositor wlcompd, con login gráfico: qué necesita, cómo conseguirlo, cómo arrancarlo y qué no funciona todavía."
sidebar:
  order: 6
---

:::caution[Experimental]
El escritorio es opcional y se compila fuera del árbol. No está en la imagen
de la CI ni en la compilación por defecto, y las pruebas automáticas no lo
cubren. Cuenta con algún tropiezo y ten a mano una consola de texto o una
consola serie.
:::

{{name}} tiene dos escritorios gráficos, **KDE Plasma** 6.3 y **LXQt** 2.4,
los dos dibujados por Qt 6 sobre un compositor Wayland propio, `wlcompd`, y
una pantalla de login gráfica. Todo se renderiza por software en el
framebuffer de UEFI. No hay X11 ni driver de GPU.

## Cómo encaja todo

```text
 plasmashell  o  lxqt-panel, qterminal ...     Qt 6 y KDE Frameworks 6
      \           |           /                 motor raster de Qt, sin OpenGL
       \          |          /
        protocolo Wayland por un socket Unix; píxeles en memoria compartida POSIX
                  |
              wlcompd                           compositor y gestor de ventanas
               /     \
        /dev/fb0    /dev/kbdmux, /dev/mousemux  pixman + FreeType
           |               |
       driver fb      servidor input <- teclado y ratón PS/2 (pckbd)
           |
     framebuffer GOP de UEFI
```

- **`/dev/fb0`**: el driver `fb` expone el framebuffer lineal que preparó al
  arrancar el Graphics Output Protocol (GOP) del firmware UEFI. Por eso el
  escritorio necesita UEFI: un arranque BIOS no le deja framebuffer.
- **`wlcompd`**: un compositor Wayland escrito para {{name}}. Está en el sistema
  base. Compone con pixman, dibuja las barras de título con FreeType e
  implementa `xdg-shell`, `wlr-layer-shell` (para el panel),
  `wlr-foreign-toplevel-management` (para la barra de tareas), `ext-workspace`
  (cuatro escritorios virtuales), `org_kde_plasma_shell` y
  `org_kde_plasma_window_management` de KDE, el portapapeles y decoraciones
  del lado del servidor. Las ventanas translúcidas se mezclan.
- **Qt 6** (6.12.1), con su motor de pintado raster. Los clientes dibujan en
  búferes `wl_shm`, que son ficheros de memoria compartida POSIX en el tmpfs de
  `/var/shm`.
- **KDE Plasma** 6.3.5 sobre KDE Frameworks 6.10: `plasmashell` de
  plasma-workspace, parte de plasma-desktop, y Breeze con sus iconos. No se
  usa KWin: `wlcompd` ocupa su lugar.
- **LXQt** 2.4: `lxqt-session`, `lxqt-panel`, `qterminal`, `lxqt-config`,
  `lxqt-about`.
- GLib 2.80 y D-Bus 1.16 por debajo de ambos.

La pila se compila como bibliotecas compartidas, que es lo que necesita
Plasma porque carga sus plugins en tiempo de ejecución.
`MINIX_DESKTOP_LINK=static` sigue compilando el escritorio LXQt anterior,
todo estático. Cómo nació el compositor está en
[Wayland en MINIX](/es/docs/design/wayland/).

## Requisitos

| | Necesario |
|---|---|
| Firmware | **UEFI** con GOP. En QEMU: OVMF. |
| Memoria | 2 GB es lo que usan los comandos de abajo; el mínimo aún no se ha medido. |
| Teclado y ratón | **PS/2** (los dispositivos por defecto de QEMU). Los teclados y ratones USB no están soportados. |
| Gráficos | Cualquier tarjeta que el firmware pueda manejar con GOP. No se usa aceleración por GPU. |
| Imagen | Una compilada con el escritorio (ver abajo). |

## Conseguir una imagen con el escritorio

La ISO de la CI y la compilación por defecto no traen ninguno de los dos
escritorios. Compruébalo con:

```sh
ls /usr/bin/plasmashell /usr/bin/lxqt-session
```

Para compilar una imagen con él, primero necesitas una compilación completa
del sistema, como en [compilar desde el código](/es/docs/develop/building/).
Después, `releasetools/build-desktop.sh` descarga las fuentes upstream fijadas,
las parchea, las compila de forma cruzada en orden de dependencias y las
instala en el `DESTDIR` de la compilación. `MKDESKTOP=yes` superpone el
resultado sobre la ISO:

```sh
DESTDIR=$PWD/obj.amd64/destdir.amd64 \
TOOLDIR=$PWD/obj.amd64/tooldir.Linux-x86_64 \
QT_HOST_PATH=/usr \
  sh releasetools/build-desktop.sh
MKDESKTOP=yes UEFI=yes OBJ=obj.amd64 CREATE_IMAGE_ONLY=1 IMG={{iso}} \
  bash releasetools/amd64_cdimage.sh
```

El host necesita `meson`, `ninja`, `cmake`, `curl`, `patch`, `pkg-config`,
`sha256sum` y un Qt del host de exactamente la misma versión (6.12.1),
indicado con `QT_HOST_PATH`. El manifiesto de fuentes fija una suma sha256
para cada fuente, y el script rechaza las descargas que no coinciden. Cuando
subas una versión, regenera las sumas con
`sh releasetools/build-desktop.sh checksums`. Todos los detalles,
incluido cómo meter el escritorio en los conjuntos de instalación en vez de
superponerlo a la ISO, están en
[compilar el escritorio](/es/docs/design/desktop-build/).

:::caution[Un escritorio estático hay que reenlazarlo]
Esto solo afecta a un escritorio compilado con `MINIX_DESKTOP_LINK=static`.
Los programas estáticos llevan su propia copia de libc y libpthread, y el
[PR #488]({{repo}}/pull/488) (puntos de cancelación) y el
[PR #530]({{repo}}/pull/530) (objetos compartidos entre procesos) cambiaron
cómo hablan con el sistema. Reenlaza ese escritorio con las bibliotecas
actuales, o recompílalo: `releasetools/devtools/relink_desktop.sh` reenlaza
los diez programas estáticos del escritorio a partir de un árbol de
compilación del escritorio ya existente.
:::

## Arrancarlo

Arranca con UEFI. En QEMU, con los ficheros de código y de variables de OVMF
(las rutas dependen de tu distribución):

```sh
cp /usr/share/OVMF/OVMF_VARS_4M.fd mis_vars.fd
qemu-system-x86_64 -enable-kvm -cpu host -m 2G -smp 2 -vga std \
  -drive if=pflash,unit=0,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
  -drive if=pflash,unit=1,format=raw,file=mis_vars.fd \
  -cdrom {{iso}}
```

Entra en la consola y ejecuta uno de estos:

```sh
startplasma      # KDE Plasma
startlxqt        # LXQt
```

Cada uno lo hace todo: arranca el driver `fb`, `wlcompd` y un bus de sesión
D-Bus, y después el escritorio. Guarda sus sockets y registros en
`$XDG_RUNTIME_DIR`, por defecto `/tmp/runtime-<uid>`, con modo 0700. La
sesión de Plasma termina cuando eliges **Cerrar sesión**; `startplasma` para
entonces lo que arrancó y vuelves al shell.

### Login gráfico

Para arrancar directamente en una pantalla de login, pon esto en
`/etc/rc.conf`:

```sh
wlgreetd=YES
```

`wlgreetd` arranca el compositor y muestra la pantalla de login, que se
ejecuta con la cuenta sin privilegios `_greeter`. Comprueba la contraseña
como lo hace `login` y arranca KDE Plasma o LXQt (los que estén instalados)
como el usuario, a través de su shell de login. Solo el usuario que ha
entrado puede conectarse al compositor. Al cerrar la sesión mata lo que el
usuario dejó en marcha, reinicia el compositor y vuelve a mostrar la
pantalla de login. **Reiniciar** y **Apagar** en el menú de Plasma pasan por
`wlgreetd`, que antes cierra la sesión del usuario. Ver `wlgreetd(8)`.

### Solo el compositor

Las ventanas llevan una barra de título que dibuja el compositor, con un botón
de cerrar a la derecha y un asa de redimensionado en la esquina inferior
derecha. Abre un terminal desde el menú del panel.

Para arrancar solo el compositor al iniciar el sistema, pon `wlcompd=YES` en
`/etc/rc.conf`. Eso no arranca ninguna sesión de escritorio. Se queda con el
framebuffer y el teclado, así que el framebuffer pasa a ser la consola
principal; la consola serie sigue funcionando. No actives a la vez `fbcompd`
ni `wlgreetd`.

## Qué funciona y qué no

Funciona:

- **Plasma:** el panel con su lanzador, el calendario y el gestor de tareas
  (listar, activar, minimizar y cerrar ventanas), la translucidez, la
  confirmación de cierre de sesión de KDE, y Reiniciar y Apagar con
  `wlgreetd`.
- **LXQt:** el panel, anclado arriba: menú, lanzador rápido, barra de tareas,
  el paginador con cuatro escritorios virtuales, "mostrar escritorio" y un
  reloj mundial. `qterminal`, con un shell sobre un pseudoterminal.
- Mover, redimensionar y cerrar ventanas; menús y ventanas emergentes;
  copiar y pegar; los tres botones del ratón.
- El login gráfico: rechaza una contraseña incorrecta, y al cerrar sesión
  vuelve a la pantalla de login con la sesión limpia.

`lxqt-config` y `lxqt-about` también se compilan, pero se han probado menos.
Solo se ha probado con `root`, porque el live CD no tiene otra cuenta.

No funciona, o no está:

- **En Plasma:** escritorios virtuales, el applet de volumen, suspender e
  hibernar. El bloqueo de pantalla, la cartera de KDE y las vistas de
  procesos del monitor del sistema están sustituidos por stubs o no se
  compilan: dependen de servicios de Linux o de bibliotecas que {{name}} aún
  no tiene. La [hoja de ruta](/es/docs/design/roadmap/) los enumera uno a uno.
- **Los inicios de sesión no se registran** en `utmpx` ni `wtmpx`, así que
  `who` no muestra a los usuarios del escritorio.
- **Arrastrar y soltar**, y las peticiones de maximizar, minimizar y pantalla
  completa que hacen los propios programas.
- **Plugins del panel de LXQt** fuera del conjunto integrado en una
  compilación estática, que no puede cargar plugins en tiempo de ejecución.
  Los de CPU, red, volumen, sensores, distribución de teclado y bandeja del
  sistema necesitan bibliotecas que {{name}} no tiene.
- **Atajos de teclado globales** (`lxqt-globalkeys`): Wayland no deja que un
  cliente capture las teclas de otros, y `wlcompd` no tiene ningún protocolo
  para ello.
- **Programas X11**: no hay servidor X ni XWayland.
- **OpenGL**, aceleración por hardware, reproducción de vídeo.
- **Teclados y ratones USB**, y distribuciones de teclado distintas de la de
  EE. UU.
- Un gestor de ficheros, un navegador web y otras aplicaciones: solo se
  compilan los componentes de arriba.

## Informar de fallos del escritorio

Reúne esto antes de informar:

- `$XDG_RUNTIME_DIR/wlcompd.log` y `$XDG_RUNTIME_DIR/plasmashell.log` o
  `$XDG_RUNTIME_DIR/lxqt-session.log` (por defecto en `/tmp/runtime-0` si
  trabajas como root);
- con el login gráfico: `/var/log/wlcompd.log`,
  `/var/run/user/<uid>/session.log` y `/var/run/user/32/wlgreeter.log`;
- cómo compilaste la imagen: el commit de `{{branch}}` y si superpusiste el
  escritorio con `MKDESKTOP=yes` o lo metiste en los conjuntos, y si es la
  compilación compartida o la estática;
- la línea de órdenes de QEMU o el hardware, y el firmware;
- qué hiciste, qué esperabas y qué pasó. Una captura de pantalla ayuda.

Después, infórmalo en {{issues}}. Si se cae un servicio del sistema (por
ejemplo `fb` o el servidor de entrada), dilo: esos fallos son de {{name}}, no de
KDE ni de LXQt.

## Para saber más

- [Wayland en MINIX: estado](/es/docs/design/wayland/)
- [Compilar el escritorio en una imagen](/es/docs/design/desktop-build/)
- En el árbol de código: `external/qt6/README.md`, `external/lxqt/README.md`,
  `external/kf6/README.md`
