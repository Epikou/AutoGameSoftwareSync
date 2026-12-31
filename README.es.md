<p align="center">
  <img src="media/banner-es.svg" alt="AutoGameSoftwareSync: no vuelvas a perder nada. Una partida guardada viaja de un PC de escritorio a tu cofre y después a un portátil y a una consola portátil. Protegido, sincronizado, en todas partes." width="100%">
</p>

[English](README.md) | [Français](README.fr.md) | [Русский](README.ru.md) | **Español** | [中文](README.zh.md)

<p align="center">
  <img src="media/stair-en.gif" alt="Tu programa y sus datos, luego vigilamos, luego sincronizamos, luego ¡a salvo!" width="720">
</p>

Tus partidas guardadas y ajustes de juegos y programas, protegidos y sincronizados entre todos tus dispositivos: PC de sobremesa, portátil, consola portátil (Legion Go S, Steam Deck...). Retoma tu partida justo donde la dejaste y recupera la configuración de tus programas estés donde estés. Todo pasa por **tu cofre**: cualquier carpeta compartida que vean todos tus dispositivos (Google Drive, OneDrive, Dropbox, Nextcloud, Syncthing, un NAS, una memoria USB...). Gratis y de código abierto (GPL-3.0), Windows y Linux.

[**Descargar la última versión**](https://github.com/Epikou/AutoGameSoftwareSync/releases/latest) · [**Únete al Discord**](https://discord.gg/W8YXUJAK4e) · [Apoya el proyecto en Ko-fi](https://ko-fi.com/catconsult)

## Cómo funciona

<p align="center">
  <img src="media/how-it-works-en.svg" alt="Esquema: el PC de escritorio y la consola portátil copian cada uno en tu cofre y recuperan de él la última versión. El cofre guarda todas las versiones de todos los dispositivos y nunca se sobrescribe nada. Volver atrás en el tiempo permite recuperar cualquiera." width="100%">
</p>

1. La aplicación funciona en cada uno de tus dispositivos y vigila los juegos y programas que proteges.
2. Cuando dejas de jugar, se envía una copia a **tu cofre**. Cada copia es una **versión nueva**: nunca se sobrescribe nada.
3. En tus otros dispositivos, la versión más reciente se recupera sola: sigues justo donde lo dejaste.
4. Todas las versiones se quedan en el cofre: **vuelve atrás en el tiempo** cuando quieras.

## Funciones clave

### Todo de un vistazo

Una ficha por juego, programa o carpeta, con su estado («A salvo · hace 2 min», «Copiando… 64 %», «Nueva versión de Handheld») y en qué dispositivos está al día.

<p align="center">
  <img src="media/sync-en.gif" alt="Inicio: la ficha de Hades muestra «Nueva versión de Handheld», se recupera la copia y la ficha pasa a «Al día en 2 dispositivos»." width="100%">
</p>

### Volver atrás en el tiempo

Una línea de tiempo día a día con todas las versiones de todos tus dispositivos. Recupera la versión de ayer con un clic y **deshazlo** si cambias de idea: siempre se hace antes una copia de seguridad.

<p align="center">
  <img src="media/time-travel-en.gif" alt="Volver atrás en el tiempo: elegir en la línea de tiempo la versión de ayer de la consola portátil, recuperarla y aparece el botón Deshacer." width="100%">
</p>

### Detecta tus juegos mientras juegas

Abre un juego: la aplicación lo reconoce y te propone protegerlo. Un clic en **¡Sincronízalo!** y aparece en tu inicio. Tus herramientas de línea de comandos nunca se proponen.

<p align="center">
  <img src="media/detect-en.gif" alt="Aparece una tarjeta que ha detectado Stardew Valley. Un clic en ¡Sincronízalo! añade su ficha al inicio." width="100%">
</p>

### Un primer inicio que de verdad lo configura todo

6 pasos cortos (idioma, cofre, este dispositivo, análisis, algo más, primera copia), y luego todo funciona solo.

<p align="center">
  <img src="media/first-launch-en.gif" alt="Primer inicio acelerado: idioma, cofre, nombre y color del dispositivo, análisis, algo más, primera copia: todo está a salvo." width="100%">
</p>

### PC nuevo: recupéralo todo

Elige tu dispositivo anterior, comprueba, recupera. Funciona con otro nombre de usuario y de Windows a Linux; un juego aún no instalado se recupera en cuanto aparece.

<p align="center">
  <img src="media/new-pc-en.gif" alt="PC nuevo acelerado: elegir el dispositivo anterior, comprobar la lista, recuperar y ver el resumen de lo que queda por instalar." width="100%">
</p>

### Y además

- **Tu cofre se encuentra solo**: Google Drive, OneDrive, Dropbox, iCloud, MEGA, pCloud, Nextcloud, Syncthing, unidades de red y USB. Un cofre que ya usas (en otro dispositivo o con una versión anterior) se propone primero.
- **Análisis del PC**: tus juegos (Steam, Epic, GOG, Xbox, Ubisoft, EA, itch, emuladores), tus programas, tus carpetas personales y tus accesos directos de Windows. Lo seguro se marca, el resto se propone; las herramientas de desarrollo y los programas del sistema nunca se proponen.
- **Actualizaciones automáticas y verificadas**: firmadas por el autor, instaladas en un momento tranquilo, y la versión anterior vuelve sola si algo sale mal.
- **Sencillo por defecto, experto si quieres**: palabras sencillas y 6 tarjetas de ajustes; el modo experto conserva todas las opciones técnicas.
- Nunca pierde datos: cada copia es una carpeta nueva, las versiones anteriores se conservan y nada se sobrescribe en tu cofre.
- Navegación completa con mando, modo de pantalla grande para consolas portátiles, temas oscuro y claro. Idiomas: English, Français, Русский, Español, 中文.

## Capturas de pantalla

| | |
|---|---|
| ![Inicio](screenshots/en/home.png) | ![Tema claro](screenshots/en/home-light.png) |
| ![Volver atrás en el tiempo](screenshots/en/time-travel.png) | ![Ficha de un elemento](screenshots/en/item.png) |
| ![Tu cofre](screenshots/en/vault.png) | ![Primer inicio](screenshots/en/first-launch.png) |
| ![PC nuevo](screenshots/en/new-pc.png) | ![Ajustes](screenshots/en/settings.png) |
| ![Pantalla grande](screenshots/en/big-screen.png) | |

## Uso

En Windows también puedes instalarlo con winget y luego ejecutarlo escribiendo `agss` en una terminal nueva:

```powershell
winget install Epikou.AutoGameSoftwareSync
```

O instalarlo a mano:

1. Descarga el archivo desde la página de [Releases](https://github.com/Epikou/AutoGameSoftwareSync/releases/latest), descomprímelo y coloca `AutoGameSoftwareSync.exe` en una carpeta permanente (por ejemplo `C:\Tools\AutoGameSoftwareSync`).
2. Ejecútalo. El primer inicio te guía en 6 pasos: idioma, tu cofre, este dispositivo, el análisis de tu PC, algo más y la primera copia.
3. En tus otros dispositivos, instálalo igual y elige el **mismo cofre**: tus elementos se encuentran y se recuperan.

Si tu cofre está en Google Drive, pon Drive en *Reflejar archivos* (o haz la carpeta *disponible sin conexión*); si no, las lecturas pueden ser muy lentas. La aplicación te avisa cuando detecta el modo «bajo demanda».

## Actualizar desde la 1.3.x

La 2.0.0 es la primera versión con actualización automática: **instálala a mano una vez**. Cierra la versión anterior y sustituye `AutoGameSoftwareSync.exe` por el nuevo, en la misma carpeta. Tus ajustes, tus elementos y tu cofre se conservan tal cual; el primer inicio muestra «Novedades de la 2.0» y solo te pregunta lo nuevo. Hacer una copia manual de tu cofre antes de actualizar siempre es buena idea. A partir de ahí, las actualizaciones se instalan solas (Ajustes > Actualizaciones: Automático / Preguntarme / Nunca).

## Extensión de Playnite

¿Usas Playnite? La extensión gratuita muestra en la ficha de cada juego su estado de protección, la fecha de la última sincronización y el dispositivo del que viene, con su color. Funciona en pantalla completa con los temas más usados (Solaris, ReskinPS5, PS5ish...). Lee el estado de tus partidas guardadas y, con AutoGameSoftwareSync 2.0.3 o posterior, le envía la lista de tus juegos de Playnite instalados para que la aplicación te proponga los que aún no están protegidos. Nunca toca tus partidas guardadas.

<p align="center"><img src="https://raw.githubusercontent.com/Epikou/AutoGameSoftwareSync-Playnite/main/screenshots/solaris-badge.png" width="720" alt="Insignia de AutoGameSoftwareSync en el tema Solaris"></p>

**[Descargar la extensión de Playnite](https://github.com/Epikou/AutoGameSoftwareSync-Playnite/releases/latest)** · [Más información](https://github.com/Epikou/AutoGameSoftwareSync-Playnite)

## Consolas portátiles Android (versión preliminar)

Versión preliminar 0.1.0 para consolas portátiles Android (Retroid, AYN Odin, Ayaneo...), Android 11 o posterior, táctil y con el mando integrado: las partidas guardadas de tus emuladores (RetroArch, PPSSPP, DuckStation, NetherSX2...) y tus carpetas personales, compartidas con tu PC a través del mismo cofre. El cofre es una carpeta sincronizada por otra aplicación (se recomienda Syncthing). Se sincroniza al abrir la aplicación o con el botón Sincronizar; nada funciona en segundo plano, y una versión de otro dispositivo solo se restaura tras tu confirmación. Aún no probada en una consola real: tus comentarios son bienvenidos.

**[Descargar la versión preliminar para Android (APK)](https://github.com/Epikou/AutoGameSoftwareSync/releases/tag/android-v0.1.0)** · [Guía](docs/ANDROID.md) (en francés)

## Linux / SteamOS

También hay una versión para Linux (x86_64): SteamOS (Steam Deck, Legion Go S...), Bazzite y Ubuntu. Descarga `AutoGameSoftwareSync-vX.Y.Z-linux-x86_64.tar.gz` desde la página de [Releases](https://github.com/Epikou/AutoGameSoftwareSync/releases/latest), extráelo y ejecuta `install-linux.sh` (no requiere permisos de administrador). Las copias son totalmente compatibles con la versión de Windows a través del mismo cofre, incluidos los juegos de Windows ejecutados con Proton. Guía de instalación (en francés): [docs/LINUX.md](docs/LINUX.md).

![Linux](screenshots/en/linux.png)

## Aviso de Windows SmartScreen

El programa aún no está firmado digitalmente. En el primer inicio, Windows puede mostrar «Windows protegió su PC». Haz clic en **Más información** y luego en **Ejecutar de todas formas**. Este aviso desaparece a medida que más personas usan el programa.

## Privacidad

- Tus partidas guardadas y ajustes van solo al cofre que elijas.
- **Estadísticas de uso opcionales**, solo si haces clic en «Sí, ayudo» (se pregunta en el primer inicio y tras una actualización): como máximo una vez al día, versión, sistema, idioma, funciones usadas, errores por categoría, rangos y los nombres de los títulos conocidos que proteges (de la base integrada y los perfiles), con un identificador aleatorio renovado cada 13 meses. Nunca: los nombres que escribes, archivos, rutas, nombre del dispositivo; la dirección IP no se conserva. Se guardan 90 días, alojadas en Cloudflare. Desactivarlas, ver lo que se envía o borrar tus datos en **Ajustes > Datos de uso**.
- Para un programa desconocido, la aplicación puede hacer una búsqueda web anónima con su nombre. También consulta a GitHub si hay una actualización y, por defecto, la instala automáticamente tras comprobar la firma del autor (Ajustes > Actualizaciones: Automático / Preguntarme / Nunca).
- Detalles (en inglés y francés): [PRIVACY.md](PRIVACY.md).

## Seguridad

Haz una copia manual de tus partidas guardadas antes del primer uso. El programa se ofrece tal cual, sin garantía (ver [TERMS.md](TERMS.md)).

## Limitación conocida

El programa no puede recuperar una partida *antes* de que se inicie un juego lanzado fuera de un lanzador integrado.

## Sobre este proyecto

AutoGameSoftwareSync está hecho con **vibe coding**: vibro, luego programo. Trabajo como ingeniero de infraestructura de redes y me apasionan los juegos y la informática desde hace más de 40 años ❤️

Está hecho con pasión y no por un gran equipo, así que espera alguna arista (y algún que otro bug que me hará llevarme las manos a la cabeza). Cualquier ayuda, sugerencia, informe de errores o idea es muy bienvenida: abre una [issue](https://github.com/Epikou/AutoGameSoftwareSync/issues). ¡Gracias por estar aquí!

## Soporte

Preguntas, ayuda y novedades: únete al [Discord](https://discord.gg/W8YXUJAK4e). Errores e ideas: abre una [issue](https://github.com/Epikou/AutoGameSoftwareSync/issues). Si te gusta el proyecto, puedes [invitarnos a un café](https://ko-fi.com/catconsult).

*La traducción es automática y puede contener errores.*
