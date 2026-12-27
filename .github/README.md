# vtmux

> **Este es un fork de [martintrojer/vtmux](https://github.com/martintrojer/vtmux)**, creado por Martin Trojer y publicado con licencia ISC. Lo mantiene [victalejo](https://github.com/victalejo) para adaptarlo cuando haga falta. Esta página es la traducción al español del [README original](../README.md), que se conserva sin cambios; si algo no coincide, vale el original. Las instrucciones de instalación y las cifras son las del proyecto original.

**Reemplazo directo de tmux. Base moderna. Mejor dibujado. Actualizaciones en vivo.**

Es tmux 3.8a reescrito en Rust sobre [libghostty-vt](https://github.com/ghostty-org/ghostty). Tiene los mismos comandos, configuración, formatos, hooks y modo de control, así que tu `.tmux.conf`, tus plugins y tus scripts funcionan sin cambios.

## Compatibilidad

Para todo lo que habla con él, vtmux es tmux 3.8a: los mismos comandos, opciones, formatos, hooks, tablas de teclas, modo de control y mensajes de error, byte por byte allí donde los scripts pueden verlos.

- **Las pruebas del propio tmux:** pasan 179 de sus 182 pruebas de regresión; 2 pruebas inestables se cuentan aparte y 1 es un fallo esperado (y registrado).
- **Un oráculo de comportamiento:** 467 escenarios grabados del tmux 3.8a real (pantallas, salida, formatos y flujos del modo de control) se comparan con vtmux, y las diferencias explícitas se registran en [compat/DIVERGENCES.md](../compat/DIVERGENCES.md). 452 de ellos tienen un punto de actualización con `--upgrade-every 3` (6 tienen desactivadas las actualizaciones automáticas, con el motivo por escrito, y 9 tienen solo tres pasos, así que ninguna actualización cae entre ellos).
- **Tu terminal:** Ghostty, WezTerm, foot, kitty, Alacritty, rio, xterm y unas 2.600 terminales más de la base de datos de ncurses funcionan sin configurar nada, con las mismas funciones y colores que les da tmux, incluso en un equipo que no tenga la entrada de terminfo de la tuya.
- **Tu configuración:** un `.tmux.conf` real con plugins de TPM da las mismas opciones, atajos, hooks y pantallas que tmux 3.8a en macOS y Linux.
- **Restaura después de reiniciar el equipo:** tmux-resurrect y tmux-continuum funcionan igual que con tmux, y lo que se guarda con uno se restaura con el otro.
- **Dónde es distinto a propósito:** los errores reales de tmux (pérdida de datos, bloqueos) están corregidos y listados en [compat/DIVERGENCES.md](../compat/DIVERGENCES.md); todo lo demás que añade vtmux es opcional.

## Comparado con tmux 3.8

Medido, no supuesto: compilaciones de release contra tmux 3.8 en el mismo equipo ([cifras](../docs/PERFORMANCE.md)).

| | vtmux frente a tmux 3.8 |
|---|---|
| **Historial grande** | 1 millón de líneas se estabiliza en 103 MB, frente a 622 MB. 20 paneles escribiendo sin parar con un límite de 100.000 líneas: 217 MB, frente a 1,25 GB. Buscar o capturar todo un historial de 1 millón de líneas tarda entre 0,2 y 0,55 veces lo que tarda tmux; abrir vim o less sobre él toma 3 ms, igual que en tmux. |
| **CPU** | La salida de los paneles cuesta entre 0,43 y 0,54 veces la CPU del servidor de tmux; entre 0,48 y 0,58 con un cliente conectado, y entre 0,06 y 0,19 con 8 clientes. Un servidor en reposo con una configuración real (TPM y un sondeo de estado): 0,28 veces. Interfaces de agentes: entre 0,76 y 0,92 veces con 5 a 20 paneles, y 0,7 con 100. |
| **Dibujado** | Un cuadro por cliente, solo con lo que cambió, dentro de salida sincronizada y colocando el cursor una sola vez: el cursor no salta cuando hay mucha salida. Una prueba con muchos redibujados envía 0,07 MB donde tmux envía 10,1 MB, con 0,3 veces la CPU. |
| **Lo que cuesta** | Un servidor en reposo usa 8,5 MB frente a 4,2 MB; cada panel en reposo, 20 KB frente a 5,3 KB; y el binario pesa 10,4 MB frente a 1,3 MB. El eco de una tecla tarda 0,30 ms frente a 0,21 ms. Muchos clientes en una misma ventana gastan más CPU que en tmux (1,4 veces con 5). |

## Lo que tmux no puede hacer

### Actualizaciones en vivo

Cambia el binario de un servidor en marcha. Los shells, editores y compilaciones siguen corriendo, los clientes siguen conectados y el historial se conserva. Entre compilaciones con los mismos parches de Ghostty, 10 paneles con 100.000 líneas cada uno pasan en menos de un segundo; una actualización que cambia la versión de Ghostty usa el formato por filas y tarda unos 10 s con 10 paneles de 100.000 líneas.

```sh
mise upgrade github:martintrojer/vtmux
ln -sf "$(mise which vtmux)" ~/.local/bin/tmux   # si lo enlazaste como tmux
tmux vtmux-upgrade -b "$(mise which vtmux)"    # instalado como tmux (enlace simbólico)
vtmux vtmux-upgrade -b "$(mise which vtmux)"   # instalación independiente
```

Sin `-b` toma la ruta desde la que arrancó el servidor o, si el protocolo del cliente es distinto al del servidor, el binario del propio cliente. Código de salida: 0, actualizado; 1, no actualizado (el servidor sigue como estaba); 2, actualizado sin alguna parte que no se pudo leer (stderr dice cuál). El binario nuevo tiene que demostrar que leyó el estado del servidor antes de tomar el control, así que si `-b` apunta a otra cosa (un `/bin/echo` escrito por error, un script) se rechaza con 1. Esa verificación comprueba la compatibilidad antes del cambio; no autentica ni aísla el ejecutable: el ensayo previo ejecuta el binario de `-b` con tu usuario, así que indica solo binarios en los que confíes. También se puede volver a una versión anterior.

### Recuperación tras un reinicio (solo en este fork)

Si el servidor se apaga o vtmux se cae, al volver a arrancar recuperas las sesiones, ventanas, carpetas, pantallas e historial. Los programas que corrían no vuelven. Es la función que vtmux tuvo hasta 3.8-beta3 y que el proyecto original quitó.

```tmux
set -s vtmux-persist full            # layout: sesiones y carpetas, sin el texto
set -s vtmux-persist-respawn auto    # vuelve a abrir los shells; lo demás espera a que pulses Enter
```

- Guarda al apagarse y cada 60 segundos si algo cambió, así que un corte brusco puede perder el último minuto.
- Cada shell vuelve en la carpeta donde se abrió el panel, no en la última a la que entraste con `cd`.
- Con `full`, el texto de pantalla queda en `~/.local/state/vtmux/`, legible solo para tu usuario y sin cifrar. Si un programa imprimió una clave, también queda ahí. Con `off` deja de guardar, pero los archivos siguen hasta que los borres.

tmux-resurrect y tmux-continuum también funcionan, igual que en tmux, y lo que guardan sirve en los dos.

### Funciones de terminal que tmux descarta

Son protocolos que tmux 3.8a ignora. Cada uno se activa con una opción `vtmux-*` y, si está apagada, vtmux se comporta como tmux:

- **Protocolo de teclado de Kitty (`vtmux-kitty-keys`):** Shift+Enter, C-i distinto de Tab y Esc distinto de Alt llegan a neovim, helix y las interfaces de agentes que lo piden. Las tablas de teclas y el prefijo funcionan como en tmux.
- **Notificaciones de escritorio (`vtmux-notifications`):** las notificaciones OSC 9 y 777 de ventanas en segundo plano o emergentes llegan a Ghostty sin `allow-passthrough`.
- **Cambio de tamaño en banda (`vtmux-inband-resize`):** el modo 2048 informa a neovim de cada nuevo tamaño del panel dentro del propio flujo, sin la condición de carrera de `SIGWINCH`.
- **Gráficos de Kitty (`vtmux-graphics`):** las imágenes de `kitten icat` se dibujan en clientes Ghostty, recortadas al panel como el texto, sin `allow-passthrough`.
- **Estado del programa (`vtmux-program-status`):** el estado OSC 7501 (`idle`, `working`, `done`, `blocked`, `error`) aparece en los formatos `#{pane_program_*}` y en el hook `vtmux-pane-program-status`; nada llega a la terminal exterior. `#{pane_program_title}` y `#{pane_program_message}` son texto no confiable: no los pongas tal cual en formatos de estado donde `#[` se interpreta como estilo.
- **Reanudación del programa (`vtmux-program-resume`):** OSC 7577 permite que los programas de paneles nuevos no vacíos (creados o relanzados) informen cómo volver a lanzarlos, usando un `OSC7577_TOKEN` propio de cada panel. Se expone en `#{pane_resume_command}`, `#{pane_resume_cwd}`, `#{pane_resume_pid}` y `vtmux-pane-program-resume`. vtmux nunca relanza nada, y siempre quita de los paneles y ventanas emergentes un `OSC7577_TOKEN` heredado. Consulta [docs/PROGRAM-RESUME.md](../docs/PROGRAM-RESUME.md).

```tmux
%if "#{vtmux_version}"
set -s vtmux-kitty-keys on
set -s vtmux-notifications on
set -s vtmux-inband-resize on
set -s vtmux-graphics on
set -s vtmux-program-status on
set -s vtmux-program-resume on

# Opcional: mostrar el estado OSC 7501 en la barra de estado
set -g status-right '#{pane_program_app} #{pane_program_state}'
set-hook -g vtmux-pane-program-status 'refresh-client -S'
%endif
```

### Atenuado de paneles

Los paneles inactivos se atenúan, celda por celda, como las divisiones sin foco de Ghostty. Siempre sabes dónde estás escribiendo y no ocupa espacio en pantalla.

```tmux
%if "#{vtmux_version}"
set -g vtmux-pane-inactive-blend 'fg=bg/25,bg=bg/25'
%endif
```

`vtmux-pane-active-blend` hace lo mismo con el panel activo. Todas las opciones están en [docs/PAPERCUTS.md](../docs/PAPERCUTS.md).

## Instalación

> Estos comandos instalan el proyecto original, no este fork.

Con [mise](https://mise.jdx.dev) (macOS 15 o posterior en Apple silicon, Linux x86_64 y aarch64):

```sh
mise use -g github:martintrojer/vtmux
ln -sf "$(mise which vtmux)" ~/.local/bin/tmux   # opcional: que sea tmux (repítelo tras cada actualización)
```

En un Linux con glibc anterior a 2.35 (EL9, Debian 11), usa la compilación estática: `mise use -g "github:martintrojer/vtmux[matching=musl]"`. Los archivos están en la [página de versiones](https://github.com/martintrojer/vtmux/releases).

Con cargo (necesita Zig 0.17): `cargo install --locked vtmux`. Más detalles en [RELEASING.md](../docs/RELEASING.md).

Con Nix (Linux y macOS):

```sh
nix profile install github:martintrojer/vtmux                # solo vtmux
nix profile install github:martintrojer/vtmux#vtmux-as-tmux  # vtmux + enlace tmux
```

`flake.nix` también ofrece `overlays.default` y `devShells.default`; usa `packages.<system>.vtmux-as-tmux` para `programs.tmux.package` de Home Manager.

vtmux se comporta según el nombre con el que se inicia. Como `vtmux`, convive con tu tmux y usa sus propios sockets. Como `tmux` (el enlace de arriba), es tmux: `tmux -V` imprime `tmux 3.8a` y usa los sockets de tmux. Un alias simple (`alias tmux=vtmux`) lo ejecuta como `vtmux`, que probablemente no es lo que quieres: usa un enlace simbólico (como arriba) o una función de shell que fije el nombre, `tmux() { (exec -a tmux vtmux "$@"); }` (bash, zsh). Dentro de un panel de vtmux, `tmux` llega a su servidor en cualquier caso.

## Además

- **Con todo su equipaje.** Se conservan, byte por byte, las rarezas de las que dependen los plugins y los scripts. No es una reinvención: si quieres un modelo nuevo de multiplexor, usa Zellij. vtmux es para conservar tu configuración de tmux con un núcleo mejor debajo.
- **Opcional, sin sorpresas.** Los arreglos de pequeñas molestias y las funciones nuevas de terminal son opcionales (una opción `vtmux-*`) o invisibles para los scripts. Los errores reales de tmux (pérdida de datos, bloqueos) vienen corregidos y están listados en [compat/DIVERGENCES.md](../compat/DIVERGENCES.md).
- **Solo el núcleo.** Sin integración con agentes, sin otra interfaz de terminal y sin un sistema propio para guardar y restaurar sesiones: solo lo que tmux y sus plugins no pueden hacer.

**Estado:** estable ([3.8a](../CHANGELOG.md)); su autor lo usa como su tmux todos los días. [Cómo funciona](../docs/ARCHITECTURE.md). [Problemas conocidos](../docs/KNOWN-ISSUES.md).

[Cómo se construyó](../docs/HOW-IT-WAS-BUILT.md): agentes, tmux 3.8a como especificación y las comprobaciones.

[Seguridad](../SECURITY.md): cómo reportar fallos y modelo de amenazas.

Licencia [ISC](../LICENSE).
