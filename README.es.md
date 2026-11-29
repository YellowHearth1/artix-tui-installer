<p align="center">
  <a href="https://standforukraine.com/"><img src="docs/img/support-ukraine.jpeg" alt="Apoya a Ucrania" width="520"></a>
</p>

<p align="center">
  <b>Ucrania se defiende de la invasión a gran escala de Rusia.</b><br>
  Apoya a las Fuerzas Armadas de Ucrania y la ayuda humanitaria a través de fondos verificados:<br>
  <a href="https://standforukraine.com/"><b>standforukraine.com</b></a>
</p>

---

<div align="center">

# Artix TUI Installer

[Українська](README.md) · [English](README.en.md) · **Español**

**Un instalador en modo texto para Artix Linux con dinit: cifrado LUKS, reversión de btrfs, Wayland, sin systemd.**

<img alt="Rust, edition 2021" src="https://img.shields.io/badge/Rust-edition%202021-B7410E?style=for-the-badge&logo=rust&logoColor=white">
<img alt="TUI: ratatui" src="https://img.shields.io/badge/TUI-ratatui-1D9BF0?style=for-the-badge">
<img alt="Artix Linux" src="https://img.shields.io/badge/Artix-Linux-10A0CC?style=for-the-badge&logo=artixlinux&logoColor=white">

<img alt="init: dinit" src="https://img.shields.io/badge/init-dinit-4E9A06?style=for-the-badge">
<img alt="systemd: no hace falta" src="https://img.shields.io/badge/systemd-no%20hace%20falta-CC0000?style=for-the-badge">
<img alt="arranque: UEFI y BIOS" src="https://img.shields.io/badge/arranque-UEFI%20%C2%B7%20BIOS-6E40C9?style=for-the-badge">

<a href="LICENSE"><img alt="Licencia: Apache-2.0" src="https://img.shields.io/badge/licencia-Apache--2.0-1E5AA8?style=for-the-badge"></a>
<a href="installer/i18n"><img alt="Interfaz: Українська, English, Español" src="https://img.shields.io/badge/interfaz-%D0%A3%D0%BA%D1%80%D0%B0%D1%97%D0%BD%D1%81%D1%8C%D0%BA%D0%B0%20%C2%B7%20English%20%C2%B7%20Espa%C3%B1ol-0057B7?style=for-the-badge"></a>
<img alt="Escrito por Claude (IA)" src="https://img.shields.io/badge/escrito%20por-Claude%20%28IA%29-D97757?style=for-the-badge&logo=claude&logoColor=white">
<img alt="Vibecoded from scratch" src="https://img.shields.io/badge/vibecoded-from%20scratch-8A2BE2?style=for-the-badge">
<a href="https://github.com/YellowHearth1/artix-tui-installer/pulls"><img alt="PRs bienvenidos" src="https://img.shields.io/badge/PRs-bienvenidos-2EA44F?style=for-the-badge"></a>

<a href="https://github.com/YellowHearth1/artix-tui-installer/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/YellowHearth1/artix-tui-installer/ci.yml?branch=main&style=flat-square&logo=github"></a>
<a href="https://github.com/YellowHearth1/artix-tui-installer/releases/latest"><img alt="versión" src="https://img.shields.io/github/v/release/YellowHearth1/artix-tui-installer?style=flat-square&label=versi%C3%B3n"></a>
<img alt="descargas" src="https://img.shields.io/github/downloads/YellowHearth1/artix-tui-installer/total?style=flat-square&label=descargas">
<img alt="último commit" src="https://img.shields.io/github/last-commit/YellowHearth1/artix-tui-installer?style=flat-square&label=%C3%BAltimo%20commit">
<img alt="estrellas" src="https://img.shields.io/github/stars/YellowHearth1/artix-tui-installer?style=flat-square&label=estrellas">
<img alt="Issues" src="https://img.shields.io/github/issues/YellowHearth1/artix-tui-installer?style=flat-square">
<img alt="tamaño" src="https://img.shields.io/github/repo-size/YellowHearth1/artix-tui-installer?style=flat-square&label=tama%C3%B1o">

<br>

<img src="screenshots/es/14-summary.png" alt="El instalador en acción — pantalla de revisión e instalación" width="900">

</div>

> [!WARNING]
> **Este software fue escrito por completo por inteligencia artificial.**
> Todo su código y su documentación los escribió [Claude](https://claude.com/product/claude-code),
> un modelo de lenguaje grande creado por [Anthropic](https://www.anthropic.com), a pedido del
> propietario del repositorio. Modelos usados: **Claude Opus 5, Claude Opus 5.5 (claude-opus-5-5)**.
> Nadie revisó el código de forma independiente ni auditó su seguridad. Úsalo bajo tu propio
> riesgo y cuenta con que habrá errores.

> [!NOTE]
> **Quién hizo qué.** El código es obra de Claude: el propietario no lo escribió y no se lo
> atribuye. La idea, las decisiones sobre cómo debe verse y comportarse todo, y las pruebas son del
> propietario, [YellowHearth1](https://github.com/YellowHearth1).
> La idea también se apoya en el trabajo de otras personas: [Artix Linux](https://artixlinux.org)
> y sus herramientas de compilación artools, el sistema de inicio
> [dinit](https://davmac.org/projects/dinit/) y la biblioteca [ratatui](https://ratatui.rs); la
> traducción al español es de [ich0x](https://github.com/ich0x). ¡Gracias!

> [!CAUTION]
> **Este es un proyecto experimental en fase alfa.** Lo mantiene una persona que no es
> programadora y que no puede revisar el código leyéndolo, solo probando el programa. El proyecto
> seguirá en fase alfa o beta hasta que el propietario aprenda los lenguajes en los que está
> escrito el código o hasta que una comunidad de desarrolladores lo revise y lo mejore. Entre
> versiones, algo puede romperse, cambiar o desaparecer (la versión actual es la 0.0.3). No hay
> ninguna garantía; consulta [LICENSE](LICENSE).

---

## Qué es

Un instalador de terminal para una versión personalizada de [Artix Linux](https://artixlinux.org)
con el sistema de inicio [dinit](https://davmac.org/projects/dinit/). Está escrito en Rust con
[ratatui](https://ratatui.rs) y tiene el estilo de un instalador gráfico moderno: una barra de
pasos a la izquierda, paneles con bordes redondeados, un acento azul de Artix, interruptores
segmentados y un registro de instalación en vivo con desplazamiento.

La [documentación para desarrolladores](ARCHITECTURE.es.md) explica el mapa del código, los
cambios comunes, la compilación y las pruebas. El [registro de cambios](CHANGELOG.md) dice qué
cambió en cada versión.

## Qué se probó y qué no

Cada versión pasa las pruebas, `clippy` y una compilación en modo release. Sin embargo, la variedad del
hardware real no se puede reproducir: el firmware UEFI cambia de un fabricante a otro, y existen
RAID, gráficos híbridos, controladores poco comunes y laptops con sus propias particularidades. Las
pruebas llegan hasta aquí:

- todo se prueba **solo en máquinas virtuales** (QEMU, UEFI y BIOS, distintos tipos de discos). El
  instalador todavía no se ejecutó en hardware físico;
- el arranque dual se probó **solo con Artix junto a Artix**. Es el caso más difícil: `os-prober`
  no ve un Linux cuyos kernels están en la ESP, así que el instalador tiene su propio generador de
  entradas de menú. El mecanismo busca el cargador de arranque en la partición EFI y no depende de
  la distribución, así que con otro Linux debería funcionar igual o más fácilmente;
- **nunca se instaló junto a Windows.** La detección de Windows, la reutilización de su partición
  EFI, la conservación de sus particiones y su entrada de menú están escritas y cubiertas por
  pruebas, pero no se confirmaron con un Windows real. Si tienes Windows, serás la primera persona
  en comprobarlo.

## Antes de ejecutarlo

**Este instalador formatea discos.** Un error aquí cuesta datos.

- Pruébalo primero en una **máquina virtual** y comprueba que tu escenario funciona como esperas.
- **Haz una copia de seguridad** de todo lo que no quieras perder y comprueba que se puede
  restaurar.
- En una computadora con otro sistema operativo, lee la pantalla de confirmación **con atención**:
  ahí aparece cada partición que se va a borrar.
- ¿Algo salió mal? [Abre un issue](https://github.com/YellowHearth1/artix-tui-installer/issues). Indica la versión (en la esquina inferior derecha
  de la primera pantalla) y qué pasó: sin un reporte, una falla en hardware ajeno pasa
  desapercibida. Puedes escribir en ucraniano o en inglés sencillo.

## Primero la TTY

El instalador está **optimizado para una consola de texto (TTY)**, y ahí es donde se prueba: en una
imagen personalizada de Artix creada a partir de `base`. Para instalar no se necesitan
controladores gráficos, ni X, ni Wayland.

**Por qué.** En las imágenes oficiales de Artix que traen un entorno de escritorio, el instalador
gráfico no arranca en algunas computadoras por problemas con los gráficos, y no se puede instalar
el sistema. Una consola no tiene esas dependencias: si la computadora muestra texto, el instalador
funciona.

**Puedes** ejecutarlo en una terminal gráfica (en un sistema ya instalado con escritorio), y ahí
normalmente se ve mejor. Pero no es el entorno principal, así que **puede haber fallos gráficos**:
las esquinas de los paneles, algunos caracteres o colores pueden no verse como se esperaba. Los
errores que solo aparecen en una terminal gráfica tienen menor prioridad que cualquier cosa rota en
la TTY.

La fuente de la consola no es un adorno: de ella depende que la interfaz se vea. Por eso elegirla
es una opción propia del menú.

---

## Funciones

- **Interfaz multilingüe** — ucraniano, inglés y español; el idioma se elige en la
  primera pantalla.
- **dinit-native** — configura una instancia de dinit por usuario al estilo de dinit,
  sin asumir systemd en ningún lugar:
  - **turnstile** para `seatd` (su propio módulo PAM, no se necesita elogind);
  - **userspawn** para `elogind` (la opción estándar de Artix);
  - el administrador de asientos `seatd`/`elogind` y servicios de audio PipeWire por usuario.
- **Instalación interactiva de paquetes** — los paquetes se instalan mediante `pacman`
  ejecutándose bajo un PTY, así que tú eliges proveedores (controladores GPU/Vulkan, backends
  multimedia, …) en lugar de que se elija el primero silenciosamente. En el mismo paquete
  entre repos, se prefiere automáticamente Artix; los prompts `[Y/n]` se confirman automáticamente.
- **Cifrado de disco LUKS** — solo para root, disco completo con un `/boot` cifrado
  en UEFI, o una **llave USB** (una keyfile significa que ingresas la contraseña una sola vez).
- **Elección del cargador de arranque** — GRUB, rEFInd, Limine o EFISTUB; con GRUB, `os-prober` para
  detectar otros sistemas operativos. Configurado antes del paso del disco extra.
  - **Arranque dual Artix-junto-a-Artix.** Cada sistema agrega su(s) vecino(s) al menú
  de GRUB (el generador `/etc/grub.d/35_artix_neighbours`, porque `os-prober` no detecta
  un Linux cuyos kernels viven en el ESP). Pero un sistema instalado más **tarde**
  solo se vuelve visible para el anterior después de que ese anterior regenera
  su `grub.cfg` — lo cual ocurre automáticamente en la primera actualización de
  kernel o de GRUB (el hook `zz-artix-grub` de pacman), o inmediatamente
  manualmente: `doas grub-mkconfig -o /boot/grub/grub.cfg`. El arranque en sí no depende de
  esto: el instalador también escribe un cargador compartido de respaldo, `EFI/BOOT/BOOTX64.EFI` (del sistema
  más nuevo, que los enumera a todos), así que la máquina
  siempre llega a un menú funcional.
- **EFISTUB (arranque sin cargador de arranque)** — el firmware UEFI carga el kernel
  **directamente**, sin un cargador intermedio (los kernels de Artix ya se construyen
  como stubs EFI, `CONFIG_EFI_STUB=y`). El initramfs y el cmdline se pasan vía
  una entrada `efibootmgr`. No necesita paquetes extra ni systemd — a diferencia de UKI,
  que requiere `systemd-stub`. Solo UEFI; incompatible con un `/boot` cifrado.
  **Compatible con reversión** — kernel, initramfs y cmdline se mantienen como archivos
  separados, así que el instalador registra entradas UEFI adicionales para reversión y
  rescate (seleccionado desde el menú de arranque del firmware). Esto es la base para Secure Boot (abajo).
- **Preparación para Secure Boot (solo EFISTUB)** — el instalador **prepara** pero deliberadamente
  **no habilita** Secure Boot: instala `sbctl`, genera claves de firma y escribe una guía
  detallada bilingüe a `~/SECURE-BOOT.txt`. Los pasos finales — registrar claves (`sbctl enroll-keys`),
  firmar el kernel y poner el firmware en **Setup Mode** — se dejan al usuario en el sistema
  instalado, porque no pueden automatizarse de forma segura. **Nota: esto necesita pasos de
  BIOS/UEFI y en algunos equipos un mal registro de claves puede dejar el dispositivo “irrecuperable”.
  El instalador muestra advertencias explícitas. `sbctl` incluye un hook de pacman
  que vuelve a firmar el kernel
  en cada actualización.
- **Discos adicionales** — monta otros discos o particiones (debajo de home, `/mnt`,
  o una ruta personalizada), opcionalmente formateando o cifrando cada uno.
  Los discos extra cifrados se desbloquean automáticamente al arrancar (clave en la
  raíz cifrada, vía un servicio dinit), independientemente de cómo se desbloquee la raíz en sí.
- **Elección de filesystem** — ext4, btrfs, xfs, f2fs, jfs, ext3, ext2.
- **Btrfs con snapshots y reversión** — @/@home/@snapshots/@log/@cache subvolúmenes, auto-snapshots alrededor de cada acción de pacman (snapper + snap-pac), y `artix-rollback` en cualquier cargador de arranque (una entrada de menú gráfica bajo GRUB/rEFInd/Limine; una entrada separada del menú de arranque del firmware bajo EFISTUB).
- **Elección de escritorio** — KDE Plasma, LXQt, Pinnacle (un compositor Wayland
  tipo AwesomeWM), XFCE, Cinnamon, MATE, LXDE, o ninguno.
- **Controladores de GPU** — NVIDIA (open-dkms), NVIDIA 580xx (legacy), nouveau, AMD,
  Intel; nouveau se bloquea automáticamente cuando se elige un driver propietario.
- **Modo de recuperación del sistema** — para cuando el sistema ya no
  arranca. Tú dices **qué es cada partición** (raíz, `/boot`, `/boot/efi`, swap,
  `/home`, datos); la sugerencia ya viene puesta, así que normalmente solo la
  confirmas. Luego «Diagnosticar» revisa el sistema y te dice **en tu idioma**
  qué está roto de verdad: falta el kernel, falta el initramfs, el fstab nombra
  un disco que ya no existe. Las reparaciones son botones aparte: reinstalar el
  cargador de arranque, reconstruir el initramfs, regenerar fstab, arreglar
  permisos tras un `chmod 777 /`. El chroot sigue ahí, como último recurso y no
  como el único.
- **Soporte AUR** — `paru` se construye desde el código fuente (así siempre coincide con
  el `libalpm` del sistema), y luego se usa para instalar los paquetes que seleccionaste.
- **Habilitación automática del servicio dinit** — cualquier paquete `*-dinit` instalado tiene
  su servicio habilitado automáticamente, tanto si proviene de los repos como del AUR.
- **Salida de sistema lista para usar** — `syslog-ng` recopila todos los logs a
  `/var/log`, y `logrotate` (vía `cronie`) mantiene **una semana**, elimina lo anterior,
  y rota inmediatamente si un archivo supera **5 GB**. Los logs de servicios del usuario
  se guardan en un buffer, así que `dinitctl catlog` funciona para ellos desde el inicio.
- **Firewall prebakeado** — una config embebida de nftables abre los puertos para KDE
  Connect, LocalSend, Sunshine, RustDesk, Steam Remote Play, Syncthing y SSH.
- **Configs embebidas** — kitty (Catppuccin Mocha), un prompt starship,
  fastfetch, plus waybar y wofi para Pinnacle; no se requieren assets externos.
- **Listo para gaming** — aumenta el límite de archivos abiertos (`nofile`) para Wine/Proton
  fsync, y opcionalmente configura `auto-cpufreq` automáticamente.
- **Autocontenido** — las herramientas del host que necesita (artools, gptfdisk, cryptsetup,
  …) se instalan automáticamente, así que el instalador funciona incluso desde el **Artix ISO oficial**,
  no solo desde su propia imagen.
- **Configurable** Hostname y etiqueta de entrada UEFI configurables.
- **Inicio cuidadoso** — el disco solo se toca tras tu confirmación explícita
  en la pantalla “Revisar e instalar”, y las herramientas del host requeridas (git, gptfdisk,
  dosfstools, parted, …) se obtienen en segundo plano en cuanto la red está activa.
- **Avisos previos de disco** — en la pantalla de selección de disco el instalador te aconseja
  (sin bloquear la elección) cuando: el disco seleccionado es el **medio de arranque** desde el que
  el instalador se está ejecutando (detectado por el sistema de archivos de la imagen live iso9660);
  el disco es **más pequeño que 20 GiB** (un sistema base encaja, pero un escritorio completo
  puede quedarse sin espacio); o el modo elegido **UEFI/BIOS no coincide** con el firmware
  en el que realmente arrancaste (lo cual produciría un sistema que no puede arrancar).
  Cada aviso es una frase completa, en lenguaje sencillo, en un modal desplazable (presiona `w` en
  la lista de discos); siempre puedes continuar si de verdad quieres.
- **Confirmación de borrado** — el último paso antes del formateo: un modal dedicado muestra con exactitud
  qué disco (ruta, modelo, tamaño) y qué **particiones existentes** serán destruidas,
  y requiere un Enter explícito. El formateo nunca comienza sin
  esta segunda confirmación, lo que hace mucho más difícil borrar por accidente
  el disco equivocado.
- **La lista de mirrors sigue siendo legible y editable a mano.** El archivo
  reconstruido está **agrupado por país** — cada bloque lleva su encabezado de
  país, los países van ordenados por su mirror más rápido, y dentro de cada
  bloque los mirrors van por tiempo de respuesta. ¿Te mudaste a otro país?
  Comenta un bloque, descomenta otro. Eso es todo.
- **Los mirrors que no pasan la comprobación se COMENTAN, no se eliminan** —
  junto con sus países, al final del archivo. El que hoy está caído puede ser el
  más cercano mañana, o después de una mudanza, así que se queda donde puedas
  encontrarlo.
- **Mirrors rápidos y resilientes** — justo antes de que se instalen los paquetes,
  el instalador hace un health-check **de cada** mirror en cada lista (Artix, Arch y
  Chaotic-AUR), activos y comentados por igual: 12 probes en paralelo,
  límite de 6 s para cada una. Los que están vivos se reescriben **primero los de respuesta más rápida**,
  y los que están muertos o avanzan lento se comentan con un motivo. No hay conjeturas geográficas
  ni de zona horaria — el ordenamiento proviene de una medición real. Un mirror que muere
  a mitad de una descarga ya no puede matar toda la transacción al 95 %: simplemente
  no está en la lista activa. La lista original se conserva a su lado como `*.bak-installer`,
  y si la red está caída y nadie responde, la lista se deja intacta.
  Además, hay un repositorio opcional de Chaotic-AUR con binarios AUR precompilados.
- **Progreso en vivo** — un log de instalación en streaming con desplazamiento (PgUp/PgDn,
  Home/End); después de un fallo, vuelve a intentar sin perder ninguna de tus elecciones.
- **Tres formas de terminar** — reiniciar, apagar, o hacer chroot directamente dentro del nuevo
  sistema; las particiones se desmontan de forma segura en cada caso.
- Construido como un ISO live con **artools** (`buildiso`).

---

## Vista

![La pantalla de disco y particiones, en vivo](screenshots/es/09-disk.png)

*Capturada en un terminal gráfico; en un TTY limpio los colores son más simples (ver la nota en la sección de Screenshots).*

De forma esquemática, cada pantalla se organiza así:

```
┌───────────┬──────────────────────────────────────────────┐
│  ◆  01    │  09 · Disco y particiones                    │
│  ●  02    │  ┌──────────────────────────────────────┐    │
│  ●  …     │  │  Modo        ● UEFI   ○ BIOS         │    │
│  ◆  09    │  │  Disco: /dev/sda  256G               │    │
│  ○  10    │  │  ¿Agregar SWAP?  [sí]  [ 4 GiB ]     │    │
│  ○  …     │  │  Sistema de archivos ‹ ext4 › btrfs  │    │
│           │  │            ◂ Atrás    Siguiente ▸    │    │
│           │  │                                      │    │
│           │  └──────────────────────────────────────┘    │
│           ├──────────────────────────────────────────────┤
│           │  ↑/↓ mover · ←/→ cambiar · Enter sigue       │
└───────────┴──────────────────────────────────────────────┘
```

El carril izquierdo muestra solo los números de paso (un pequeño diamante gira en el paso activo);
el nombre completo del paso está en el encabezado del panel.

---

## slayfetch — fastfetch con tu propio logo

En el paso **“Paquetes adicionales”**, junto a `fastfetch`, hay una
entrada **`slayfetch`**. Es el mismo fastfetch, solo con un logo diferente:
el **logo de Artix sobre una de las banderas de la comunidad LGBTQIA+**. Elige `slayfetch`
en lugar de `fastfetch` (son mutuamente excluyentes: mantén solo uno), presiona **Space**,
y aparece una lista de logos; el elegido se muestra en la fila. Durante la instalación
se instala el paquete normal `fastfetch`, y el logo elegido
se deja en `~/.config/fastfetch/`.

> **Cómo habilitar:** Paso de Paquetes adicionales → desmarca `fastfetch` → marca
> `slayfetch` (Space) → en el selector que se abre, elige un logo (↑/↓, Enter).
> Listo.

> Los logos con banderas están ahí como señal de apoyo y solidaridad con la comunidad LGBTQIA+.

<img src="screenshots/slayfetch-logos.png" alt="Todas las variantes de logos de slayfetch: el logo de Artix sobre banderas de la comunidad LGBTQIA+" width="900">

---

## Controles

| Teclas     | Acción          |
|----------------------------------|-----------------------------------------------------------|
| ↑ / ↓     | moverte entre listas y campos      |
| Intro     | seleccionar / siguiente       |
| Esc o Mayús+Tab   | volver; Esc también cierra diálogos modales   |
| ↑ en el elemento superior | salir a la pantalla anterior      |
| Espaciador     | marcar un elemento / alternar un toggle    |
| ← / →     | cambiar un valor: filesystem, tamaño de SWAP,  |
|       | modo de cuenta               |
| Escribiendo    | filtrar listas, buscar paquetes, editar campos  |
| Tab      | siguiente campo en la pantalla Accounts    |
| o      | opciones de filesystem (pantalla Disk & partitions) |
| w / s     | desplazarte en la descripción dentro del diálogo de |
|       | opciones de FS         |
| AvPág / RePág · Inicio / Fin  | desplazamiento rápido en listas largas y   |
|       | el log de instalación       |
| q      | salir del instalador (bloqueado mientras instala)  |
| Ctrl+C     | salida de emergencia       |

La línea del pie de página siempre muestra las sugerencias de teclas contextuales para la pantalla activa.

<details>
<summary><b>Atajos del gestor de ventanas de Pinnacle</b></summary>

> Fuente: la config que el instalador coloca en `~/.config/pinnacle`.
> **Mod** = la tecla **Super** (⊞ Win); la terminal por defecto es **kitty**.

**Aplicaciones**

|    Teclas  | Acción       |
|----------------------------------|--------------------------------------------|
| Mod + Intro · Mod + Q  | terminal (kitty)     |
| Mod + R     | lanzador de apps (wofi)    |
| Mod + E     | gestor de archivos (Caja)   |
| Mod + B     | navegador (Firefox — si está instalado) |
| Mod + O     | captura (Flameshot)     |
| Mod + V     | historial del portapapeles (cliphist) |
| Mod + N     | panel de notificaciones (SwayNC)  |

**Ventanas**

| Teclas     | Acción       |
|----------------------------------|--------------------------------------------|
| Mod + C     | cerrar ventana      |
| Mod + F     | pantalla completa     |
| Mod + M     | maximizar       |
| Mod + S · Mod + Ctrl + Espaciador | alternar ventanas flotantes   |
| Mod + LMB (arrastrar)  | mover ventana      |
| Mod + RMB (arrastrar)  | cambiar tamaño      |

**Etiquetas (workspaces 1–9)**

| Teclas     | Acción       |
|----------------------------------|--------------------------------------------|
| Mod + 1…9     | cambiar a la etiqueta    |
| Mod + Mayús + 1…9   | mover ventana a etiqueta    |
| Mod + Ctrl + 1…9   | alternar visibilidad de la etiqueta |
| Mod + Ctrl + Mayús + 1…9  | fijar ventana a varias etiquetas  |

**Distribuciones**

| Teclas    | Acción        |
|-----------------------------|-------------------------------------------------|
| Mod + Espaciador   | siguiente layout (master-stack, dwindle…) |
| Mod + Mayús + Espaciador  | layout anterior      |

**Compositor**

| Teclas      | Acción      |
|---------------------------------------|---------------------------------------|
| Mod + Mayús + R · Mod + Ctrl + R | recargar la config    |
| Mod + Mayús + Q    | salir (con confirmación)   |
| Mod + Ctrl + Mayús + Q   | salir sin confirmación   |

**Medios y brillo** — las teclas XF86 del hardware funcionan incluso en
la pantalla de bloqueo: volumen ±2 % y silenciar (wpctl), silenciar el micrófono,
reproducir/pausar/detener/siguiente/anterior (playerctl), brillo ±10 % (brightnessctl).

</details>

---

## Cómo ejecutarlo

No tienes que ejecutar el instalador desde una imagen personalizada: puedes ejecutarlo
directamente desde cualquier **Artix oficial**: tanto las ISOs “base” de consola como las ISOs comunitarias
que traen un escritorio y un instalador gráfico (Calamares) — ahí solo abres
un terminal y ejecutas este TUI en lugar de Calamares. Cada herramienta del host que necesita (artools,
gptfdisk, cryptsetup, …) se trae automáticamente mientras se ejecuta.

### ISO precompilada (lo más fácil)

Una imagen live de Artix con el instalador incluido — grábala en un USB y arranca:

```sh
curl -LO https://github.com/YellowHearth1/artix-tui-installer/releases/latest/download/artix-tui-dinit-x86_64.iso
```

### Binario precompilado

Si ya estás arrancado (por ejemplo, desde el ISO oficial de Artix), solo ejecuta el
instalador como root:

```sh
curl -LO https://github.com/YellowHearth1/artix-tui-installer/releases/latest/download/artix-installer
chmod +x artix-installer
sudo ./artix-installer
```

Ambos links siempre apuntan a la **compilación más reciente** — GitHub maneja “latest”
por sí mismo. Cada build aparece listada en la [página de releases](https://github.com/YellowHearth1/artix-tui-installer/releases).

### Compilar desde el código fuente

`base-devel` proporciona el compilador y el linker que necesita `cargo`:

```sh
sudo pacman -S --needed git rust base-devel
git clone https://github.com/YellowHearth1/artix-tui-installer.git
cd artix-tui-installer/installer
cargo build --release
sudo ./target/release/artix-installer
```

Algunas notas:

- El instalador **debe ejecutarse como root** — particiona discos y
  ejecuta `basestrap` y `chroot`.
- Es un TUI en pantalla completa: ejecútalo en una consola real (`Ctrl`+`Alt`+`F2`)
  o en una terminal dentro del escritorio live, con al menos **80×24** de tamaño.
- En una ISO live, compilar desde el código fuente ocurre en la RAM; si la RAM está
  justa, toma el binario precompilado de arriba o créalo en otra máquina Artix y copia
  el único archivo sobre el destino.
- El instalador **formatea discos** — prueba primero en una máquina virtual.

---

## Pasos del asistente

Después del idioma, el instalador pide un modo: **Instalar** o **Recuperación del sistema**.
Instalar tiene 16 pasos:

1. **Idioma** — ucraniano, inglés o español; define el idioma de la interfaz y el locale del sistema.
2. **Distribución del teclado** — varias distribuciones con filtro; la primera marcada es la
   principal. Va en segundo lugar para que la contraseña del Wi-Fi y las búsquedas ya se escriban
   con la distribución correcta.
3. **Zona horaria** — la lista completa de IANA con búsqueda.
4. **Red** — omitir (conexión por cable) o buscar redes Wi-Fi: adaptador, red y contraseña.
5. **Kernel** — linux, linux-zen, linux-hardened o linux-lts.
6. **Entorno de escritorio** — uno o varios entornos (o ninguno) y la pantalla de inicio de sesión.
7. **Paquetes adicionales** — el controlador de la tarjeta gráfica, más búsqueda y selección
   múltiple en los repositorios.
8. **Paquetes de AUR** — una lista recomendada y una búsqueda en vivo en AUR (los compila `paru`).
9. **Método de particionado** — automático (todo el disco), junto a un sistema existente, en un
   espacio libre que ya tengas o manual.
10. **Disco y particiones** — modo de arranque (UEFI o BIOS), disco de destino, SWAP y sistema de
    archivos raíz.
11. **Cargador de arranque y cifrado** — GRUB, rEFInd, Limine o EFISTUB, detección de otros
    sistemas (`os-prober`, solo con GRUB), el nombre de la entrada UEFI y el cifrado LUKS: solo la
    raíz, completo (con `/boot` cifrado) o una llave USB. Va **antes** de los discos adicionales
    para que una llave en un disco adicional tenga sentido.
12. **Discos adicionales** — para cada disco o partición detectados: formatear o conservar los
    datos, dónde montarlo (home, `/mnt` o una ruta propia) y una casilla de cifrado aparte. Nada
    cambia hasta que elijas.
13. **Cuentas** — nombre del equipo, modo de cuentas, nombre de usuario y contraseñas (solo se
    guardan en memoria; el instalador nunca las escribe en el disco).
14. **Opciones de instalación** — sudo sin contraseña, el repositorio Chaotic-AUR y la optimización
    de mirrors.
15. **Revisión e instalación** — un resumen de todas las elecciones; luego un registro en vivo
    ejecuta el plan paso a paso, se detiene si hay un error y te deja volver **Atrás**.
16. **Finalizar** — un resumen, un código QR para donar a la defensa de Ucrania y una opción:
    reiniciar, apagar o entrar al sistema instalado.

La navegación es igual en todas partes: `↑`/`↓` mueve el foco (y Arriba en el elemento superior regresa
al paso anterior), `←`/`→` cambia un valor, `Enter` avanza, `Esc` cierra un popup o regresa.

---

## Cómo está organizado el instalador

`installer/src/system/install/` construye una lista única y ordenada de acciones;
la pantalla de instalación ejecuta cada una, transmitiendo la salida en vivo. Más o menos:

herramientas del host → particionado → formateo (LUKS si se pide) → montar → **fase 1**
`basestrap` una base mínima arrancable (kernel, firmware, dinit + servicios, audio,
logging) → configurar repos + claves → **fase 2** interactivo `pacman` para el escritorio,
drivers, y tus paquetes extra → cuentas → locale / zona horaria / keymap /
hostname + hosts → cableado de usuario dinit (turnstile o userspawn) → initramfs (con
el hook `encrypt` al cifrar) → cargador de arranque → nftables embebido → rotación de logs →
habilitar todos los servicios dinit → **fase 3** AUR vía `paru`.

---

## Btrfs: subvolúmenes, auto-snapshots y retroceso del sistema

Al elegir **btrfs** en el paso de "Disk & partitions" se revelan opciones extra bajo el selector de filesystem (cada una explicada directamente en la UI con su ganancia/pérdida):

- **Subvolúmenes** — `@` (root), `@home`, `@snapshots` → `/.snapshots`, `@log` → `/var/log`, `@cache` → `/var/cache` distribución. Los snapshots del sistema dejan `/home` solo y no se hinchan con logs o cache.
- **Auto-snapshots (snapper + snap-pac)** — un snapshot **antes y después de cada transacción pacman/paru**; habilita subvolúmenes automáticamente (necesita `@snapshots`).
- **Compresión (zstd)** — `compress=zstd` transparente al escribir.
- **SSD TRIM** — `discard=async` en segundo plano.
- **noatime** está disponible por separado para cualquier filesystem.

El root siempre se monta con `rootflags=subvol=@` — por nombre, no a través del subvolumen predeterminado.

Lo que el instalador configura para los snapshots:

- **snapper** se configura escribiendo `/etc/snapper/configs/root` directamente (`create-config` falla dentro de un chroot): `TIMELINE_CREATE=no` — los snapshots se ligan a eventos de pacman, no al reloj; `NUMBER_LIMIT=10` — se conservan los ~10 más recientes.
- **Limpieza programada** — `/etc/cron.d/snapper` (diario a las 5:30) vía cronie, porque dinit no tiene timers de systemd.
- **Un baseline de snapshot en el primer arranque** — un trabajo en segundo plano de una sola vez espera a que D-Bus y snapper estén listos, toma un snapshot de "sistema limpio (baseline post-instalación)", y se elimina a sí mismo.

El retroceso funciona **con cualquier bootloader** (GRUB, rEFInd, Limine):

- **`sudo artix-rollback [N]`** — lista los snapshots; el elegido pasa a ser el nuevo `@`, el root anterior se conserva como `@.rollback-<stamp>`, el subvolumen predeterminado se vuelve a apuntar, y el lock obsoleto de pacman se elimina del snapshot (snap-pac toma su PRE snapshot mientras `db.lck` todavía está retenido). También hay un launcher en el menú de apps.
- **Retroceso antes del arranque** — el parámetro de kernel `artix.rollback` abre un selector de snapshots directamente desde el initramfs; el hook de mkinitcpio se ejecuta **después** de `encrypt`, así que también funciona con LUKS. En **GRUB** hay una entrada de menú dedicada **System Rollback** para ello.
- `snapper rollback` plano también funciona.

El retroceso es **independiente del kernel live**: `/boot` mantiene un par congelado — `vmlinuz-artix-rescue` + `initramfs-artix-rescue.img` — que pacman nunca toca. Las entradas *System Rollback* en GRUB, rEFInd y Limine inician exactamente este par, así que el selector de snapshots sigue iniciando incluso cuando una actualización rompió el kernel o el initramfs (y una entrada de *kernel rescue* normal se encuentra al lado, para un arranque normal en el kernel de repuesto sin involucrar ningún retroceso). El par se actualiza solo después de un arranque normal exitoso: el servicio `artix-rescue-sync` se dispara después de 30 s de tiempo de funcionamiento y primero verifica que el kernel en ejecución sea el live (comparación byte a byte contra `/usr/lib/modules/$(uname -r)/vmlinuz`), así que un kernel roto nunca puede envenenar la copia. Justo después de un retroceso, el one-shot `artix-rollback-fixup` reconcilia `/boot` con el sistema restaurado: reinstala el kernel desde los `/usr/lib/modules` del snapshot, reconstruye el initramfs, refresca el menú de GRUB y vuelve a congelar el par rescue.

> **Porque no grub-btrfs:** su submenú de snapshots inicia snapshots en modo solo-lectura vía un hook de overlayfs que está roto en kernels ≥ 6.8 (Antynea/grub-btrfs #328) — las entradas simplemente fallan al arrancar. `artix-rollback` en cambio intercambia `@` y arranca el root restaurado **en modo lectura-escritura**, sin overlay, en cualquier kernel y bootloader.

---

## Perfil de ISO (`iso-profile/`, para artools `buildiso`)

**Aquí está todo para construir tu propia imagen live**, en cualquier máquina
con `artools`. La imagen se basa en la imagen **base** de Artix: una consola de
texto, sin escritorio ni controladores gráficos.

```sh
sh scripts/build-iso.sh
```

Un solo comando: compila el instalador, ejecuta las pruebas y `clippy`, copia
este perfil al espacio de trabajo de artools y ejecuta `buildiso`. No hace falta
crear el perfil a mano — el script lo despliega en cada ejecución, así que este
repositorio sigue siendo la fuente de verdad y no puede desviarse del código.

**La imagen se construye en cualquier Linux**: basta con Docker o Podman:

```sh
sh scripts/build-iso.sh --docker      # su daemon ya es root
sh scripts/build-iso.sh --podman      # pide sudo: buildiso monta un devtmpfs y
                                      # el EFI por loop, cosas que un espacio de
                                      # nombres de usuario no permite
```

Sin Artix, sin `artools` y sin toolchain de Rust en el equipo: las herramientas
de construcción están en `vendor/artools/` (tomadas de los paquetes de Artix, no
de la máquina de nadie — su README explica por qué importa) y el instalador se
compila dentro del contenedor. En Artix, el mismo comando sin bandera
construye directamente.

- `profile.yaml` — paquetes de la imagen y ajustes de la sesión live (autologin
  como `artix`, sin gestor de pantalla).
- `root-overlay/home/artix/.bash_profile` — esto es lo que arranca el instalador
  en tty1. Ese es todo el mecanismo de autoarranque: ningún servicio de dinit.
- `root-overlay/usr/bin/installer-start` — fija la fuente de consola y lanza el
  instalador.
- `root-overlay/usr/share/kbd/consolefonts/` — las fuentes que **ningún paquete
  proporciona**; el origen y la licencia de cada una están junto a ellas en
  `root-overlay/usr/share/licenses/artix-tui-consolefonts/`.
- `grub-overrides/loopback.cfg` — arranca directamente en el instalador.

**El binario va en `root-overlay`.** Qué capa copia artools en la imagen lo decide
`profile.yaml`: la capa en vivo (`live-overlay`) solo existe cuando tiene la clave `livefs:`, y
este perfil no la tiene. Los scripts de compilación lo detectan solos y colocan el binario donde
corresponde.

Detalles en [`iso-profile/README.md`](iso-profile/README.md).

---

## Estructura del proyecto

```
installer/        Rust sources (ratatui TUI + install logic)
  src/app.rs      state model + config
  src/event.rs    global key handling / navigation
  src/main.rs     entry point + la "graphical installer" chrome
  src/screens/    un módulo por paso del wizard
  src/system/     disk, runner (PTY), install plan, packages, recovery
  src/assets/     configuraciones embebidas (kitty, fastfetch, waybar, wofi, pinnacle)
  i18n/           UI strings en.toml / uk.toml
iso-profile/      perfil de artools buildiso + overlay de la imagen live
iso/              imágenes construidas (nunca se suben — solo su README)
screenshots/      screenshots para el README (15 wizard steps)
```

---

## Capturas de pantalla

> **Nota.** Todas las capturas de pantalla se tomaron en un emulador de terminal gráfico en una máquina con un entorno de escritorio instalado. En un TTY básico (p. ej. justo después de arrancar la imagen base de Artix) la interfaz se ve mucho más modesta: la consola del kernel ofrece solo 16 colores y su propia fuente fija, así que algunos de los efectos de ratatui — sombras suaves, tonos atenuados, bordes redondeados — no están disponibles o se simplifican allí. Funcionalmente todo funciona igual.
>
> **Las capturas se tomaron antes de reordenar los pasos**, así que dentro de la imagen todavía
> se ve la numeración antigua (`/15`): el teclado era el cuarto paso, no el segundo. Los textos de
> abajo describen el asistente tal como es ahora.

Un recorrido completo del asistente — todos los **16 pasos**. La interfaz está disponible en ucraniano, inglés y español; las capturas de abajo están en español.

<details>
<summary>Todos los pasos del asistente en capturas</summary>

**Paso 1/16 — Idioma.** El idioma del instalador y del sistema.

![Paso 1 — Idioma](screenshots/es/01-language.png)

**Paso 2/16 — Teclado.** Disposiciones multi-selección con un filtro; la primera con marca se vuelve la principal.

![Paso 2 — Teclado](screenshots/es/04-keyboard.png)

**Paso 3/16 — Zona horaria.** Busca y elige tu zona horaria.

![Paso 3 — Zona horaria](screenshots/es/02-timezone.png)

**Paso 4/16 — Red.** Omitir (cableado) o escanear Wi-Fi: elige un adaptador, una red y escribe la contraseña.

![Paso 4 — Red](screenshots/es/03-wifi.png)

**Paso 5/16 — Kernel.** Linux, Linux Zen, Linux Hardened o Linux LTS.

![Paso 5 — Kernel](screenshots/es/05-kernel.png)

**Paso 6/16 — Escritorio.** Escritorios multi-selección y elección de la pantalla de inicio de sesión. Los escritorios que traen ambas sesiones (Plasma, LXQt) instalan X11 y Wayland — la sesión se elige al iniciar sesión.

![Paso 6 — Escritorio](screenshots/es/06-desktop.png)

**Paso 7/16 — Paquetes.** Controladores de GPU + búsqueda y selección de paquetes populares.

![Paso 7 — Paquetes](screenshots/es/07-packages.png)

**Paso 8/16 — AUR.** Busca el AUR y paquetes recomendados (construidos vía paru).

![Paso 8 — AUR](screenshots/es/08-aur.png)

**Paso 9/16 — Modo de particionado.** Automático (disco entero), junto a un SO existente, en espacio libre que ya tengas, o manual — con un selector «Solo Artix» / «Arranque dual».

**Paso 10/16 — Disco y particiones.** UEFI/BIOS, selección de disco, partición SWAP, sistema de archivos del root.

![Paso 10 — Disco](screenshots/es/09-disk.png)

**Paso 11/16 — Bootloader y cifrado.** GRUB / rEFInd / Limine / EFISTUB, os-prober, nombre de entrada UEFI, cifrado LUKS.

![Paso 11 — Bootloader](screenshots/es/10-bootloader.png)

**Paso 12/16 — Discos extra.** Monta otros discos y particiones existentes (p. ej. una de Windows NTFS — manteniendo sus datos).

![Paso 12 — Almacenamiento](screenshots/es/11-storage.png)

**Paso 13/16 — Cuentas.** Nombre de host, usuario y contraseñas; modo de cuenta.

![Paso 13 — Cuentas](screenshots/es/12-accounts.png)

**Paso 14/16 — Opciones de instalación.** Contraseña sudo, repo Chaotic-AUR, optimización de mirrors.

![Paso 14 — Opciones](screenshots/es/13-options.png)

**Paso 15/16 — Revisar e instalar.** Un resumen de cada elección antes de que comience.

![Paso 15 — Resumen](screenshots/es/14-summary.png)

**Paso 16/16 — Finalizar.** Un código QR de donación para la defensa de Ucrania, además de una elección: reiniciar, apagar o ingresar al sistema instalado para pasos manuales.

![Paso 16 — Finalizar](screenshots/es/15-finish.png)

</details>

---

## Cómo añadir tu idioma

Las traducciones son bienvenidas y son la forma más fácil de contribuir: no
hace falta saber Rust. El español ([ich0x](https://github.com/ich0x)) llegó
exactamente así.

**1. Copia el archivo de referencia.** El ucraniano es la referencia de la que
parten todas las cadenas:

```sh
cp installer/i18n/uk.toml installer/i18n/XX.toml   # XX = código de idioma, p. ej. de, pl, fr
```

**2. Traduce los valores, nunca las claves.** La clave de la izquierda
(`disk.warn`) es un identificador y debe ser idéntica en todos los archivos;
solo se traduce el texto entre comillas. Los marcadores como `{}` y
`@@NAME@@ ` deben conservarse.

**3. Añade el nombre del idioma a TODOS los archivos de idioma.** Cada
`*.toml` — incluido el tuyo — necesita una línea en `[lang]`:

```toml
[lang]
en = "English"
uk = "Ukrainian (Українська)"
de = "German (Deutsch) — traducción de tu-usuario"
```

**4. Conéctalo en el código**: cuatro lugares pequeños — `Lang`
(`installer/src/i18n.rs`), un cargador junto a `uk()`/`es()`, una rama en
`t()`, y `OPTIONS` en `installer/src/screens/language.rs`, donde también se
definen la locale y la distribución de teclado.

**5. Compruébalo.** Las pruebas detectan una clave faltante, una cadena vacía,
un idioma que nadie puede seleccionar y texto que desborda una pantalla de
80x24:

```sh
cd installer && cargo test
```

Traducir el README (`README.XX.md`) es opcional y muy bienvenido. **Solo
espacios, sin tabulaciones**: dentro de los bloques de código un tabulador se
expande a ocho columnas y destroza los diagramas ASCII de las pantallas.

---

## Créditos

- Traducción al español (es-419, latinoamericano) — **[ich0x](https://github.com/ich0x)**: el
  archivo de locale completo y la documentación.
- [Artix Linux](https://artixlinux.org) — la distribución para la que está hecho todo esto, y sus
  herramientas de compilación artools (copiadas en `vendor/artools/`).
- [dinit](https://davmac.org/projects/dinit/), [ratatui](https://ratatui.rs) y
  [crossterm](https://github.com/crossterm-rs/crossterm) — la base del instalador.
- Los autores de las fuentes de consola que ningún paquete incluye — detalles en
  `iso-profile/root-overlay/usr/share/licenses/artix-tui-consolefonts/`.

## Licencia

Liberado bajo la licencia **Apache 2.0** — texto completo en [`LICENSE`](LICENSE).
