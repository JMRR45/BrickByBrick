# Brick by Brick

**Tus listas, ladrillo a ladrillo.** Una app para Android y Windows que escucha la música que ya tienes, te recomienda
canciones nuevas que encajan con ella y, de paso, es un reproductor completo: listas, cola, widget y resúmenes de lo que
escuchas.

Todo se calcula en tu móvil o en tu PC. No hay cuentas, ni servidor propio, ni se sube tu música a ninguna parte.

[![Última versión](https://img.shields.io/github/v/release/JMRR45/BrickByBrick?label=versi%C3%B3n)](https://github.com/JMRR45/BrickByBrick/releases/latest)
![Android 7+](https://img.shields.io/badge/Android-7%2B%20%C2%B7%20arm64-3ddc84)
![Windows 10+](https://img.shields.io/badge/Windows-10%2B%20%C2%B7%20x64-0078d4)

**Gratuita y de código cerrado.** Este repositorio solo reparte la app: aquí están las descargas y las actualizaciones, no el código.

---

## Instalar y actualizar

### En el móvil (Android)

1. Descarga el APK: **[BrickByBrick.apk](https://github.com/JMRR45/BrickByBrick/releases/latest/download/BrickByBrick.apk)**
   (o desde la [última versión](https://github.com/JMRR45/BrickByBrick/releases/latest)).
2. Ábrelo en el móvil y acepta instalar desde esa fuente. Hace falta **Android 7 o superior** con procesador **arm64** (casi
   cualquier móvil de los últimos años).
3. La primera vez la app baja el modelo de audio (unos 75 MB, una sola vez) y analiza tu música en segundo plano: sigue aunque
   apagues la pantalla, con su avance en una notificación.

**Actualizar:** la app mira una vez al día si hay versión nueva (o en *Ajustes → Buscar actualizaciones*), la baja, comprueba
su huella SHA-256 y abre el instalador. Si solo cambió la parte web, baja unos cientos de KB en lugar del APK entero.

### Si tenías una versión anterior a la 0.9.0

En la 0.9.0 la app cambió de identificador (`com.jm.brickbybrick`). Android la trata como una app nueva: **se instala al lado
de la anterior, no encima**, y no hereda sus datos ni sus permisos. Para pasar todo:

1. En la versión anterior, *Ajustes → Guardar copia de seguridad* (queda en Descargas).
2. Instala la 0.9.0 (la versión anterior también la ofrece al buscar actualizaciones).
3. Al abrir la nueva, en la bienvenida, **Restaurar una copia** y elige ese archivo: vuelven el análisis de tu música, el
   historial, tus listas, tus valoraciones y tus ajustes.
4. Vuelve a dar los permisos (música y notificaciones) y vuelve a
   poner el widget en la pantalla de inicio.
5. Cuando compruebes que está todo, desinstala la versión anterior.

Las copias de seguridad de cualquier versión se pueden restaurar en las posteriores.

### En el PC (Windows)

1. Descarga el instalador: **[BrickByBrick-Setup.exe](https://github.com/JMRR45/BrickByBrick/releases/latest/download/BrickByBrick-Setup.exe)**
   (o desde la [última versión](https://github.com/JMRR45/BrickByBrick/releases/latest)). Hace falta **Windows 10 o
   superior** de 64 bits.
2. Ábrelo. Se instala para tu usuario, sin pedir permisos de administrador, y deja un acceso en el escritorio y en el menú
   Inicio. El instalador no está firmado, así que la primera vez Windows avisa: *Más información → Ejecutar de todas formas*.
3. Elige las carpetas donde guardas tu música (con todas sus subcarpetas; se pueden añadir más en *Ajustes*). La primera
   vez la app baja el modelo de audio (unos 75 MB, una sola vez) y analiza tu música mientras está abierta, también
   minimizada o en la bandeja.

**¿Ya la usas en el móvil?** Guarda allí una copia de seguridad y restáurala en el PC (en la bienvenida o en *Ajustes*): te
traes el historial, las valoraciones, las listas y las recomendaciones. La música se analiza aparte en cada aparato.

**Actualizar:** igual que en el móvil, la app lo mira sola una vez al día (o en *Ajustes → Buscar actualizaciones*). Si solo
cambió la parte web, baja unos cientos de KB; si no, baja el instalador nuevo y lo ejecuta.

---

## Qué hace

### Descubrir
- **Recomendaciones por dos criterios**, ponderados con un deslizador:
  - **afinidad de oyentes** — artistas relacionados en Deezer y artistas con oyentes en común en ListenBrainz;
  - **similitud acústica** — el fragmento de 30 s de cada candidata se compara con tu música mediante un modelo de audio.
- Cada recomendación indica **su motivo** («oyentes afines», «similitud acústica con…»), se escucha ahí mismo y se valora
  con **♥** o **✕**. Lo que marcas mueve las siguientes; lo descartado se puede recuperar.
- Enlaces a Deezer y YouTube. La app **no descarga música**.

### Tu música
- Todas tus canciones con buscador, orden alfabético o por **más escuchadas** y portada de cada archivo.
- **Listas propias**: créalas, renómbralas, reordénalas arrastrando, quita canciones y **expórtalas a M3U8** (en Descargas, para
  AIMP u otro reproductor).
- **Listas importadas** de AIMP y otros reproductores (XSPF, M3U, M3U8, PLS, WPL, AIMPPL4): deciden qué música se analiza y se
  pueden guardar como lista propia, en su orden.
- **Valoración con estrellas** (1 a 5, como en AIMP) en cada canción y en el reproductor: las de 3 o más salen en
  *Te gustan* y pesan más en Descubrir; las de 1 o 2, menos.
- Menú **⋮** en cada canción: *Reproducir a continuación*, *Añadir a la cola*, *Añadir a una lista…* — también para todo lo que
  se ve con un filtro (busca un artista y añádelo entero).

### Reproductor
- Basado en Media3/ExoPlayer: notificación, pantalla de bloqueo, auriculares y Bluetooth.
- **Cola editable**: arrastra para reordenar, quita canciones, salta a cualquiera, guárdala como lista. *A continuación* suena
  a continuación **también en aleatorio**.
- Aleatorio, repetir (todo o una), barra de posición, **ecualizador** con preajustes y **refuerzo de graves**.

### Widget
- Un solo widget que se **redimensiona** y cambia de diseño según el tamaño: 1×1 (solo reproducir), 2×1–3×1, 4×1, 4×2 (con
  aleatorio, repetir y puesto en la cola) y 3×3 o mayor (portada grande).
- Sigue el modo claro u oscuro del sistema. Si la app estaba cerrada, ▶ retoma la última cola donde la dejaste.

### En el PC
- La misma app que en el móvil: Descubrir, Tu música, el reproductor con su cola y su ecualizador, el mapa, el historial y
  los resúmenes. El resumen compartido se guarda como imagen en Descargas.
- **Icono en la bandeja** junto al reloj: cerrar la ventana la deja ahí con la música sonando, y su menú tiene reproducir,
  anterior, siguiente y salir. Se puede hacer que cerrar la ventana la cierre del todo.
- **Botones en la barra de tareas** (anterior, pausa y siguiente en la miniatura) y el avance de la canción en el icono.
- **Mini reproductor** flotante, siempre encima, con portada, controles y estrellas para valorar lo que suena.
- Funcionan las **teclas multimedia** del teclado y los controles de sonido de Windows.

### Historial y resúmenes
- Apunta lo que suena en el reproductor propio: qué, cuántas veces, a qué hora y si la saltas. Lo que más escuchas pesa más
  al recomendar.
- Hasta la 0.10.0 también apuntaba lo que sonaba en AIMP, Spotify o YouTube Music, con el permiso «Acceso a notificaciones».
  Se quitó porque, con ese permiso, Play Protect bloquea la instalación del APK sin opción de saltárselo. Lo que ya se apuntó
  así sigue en el historial y sigue contando.
- **Resúmenes de la semana, el mes y el año**, en tarjetas a pantalla completa: tiempo escuchado (comparado con el periodo
  anterior), tu artista y tus canciones, tu hora y tu día, artistas nuevos y los que llegaron por Descubrir, y tu perfil sonoro.
  La tarjeta final se **comparte como imagen**. La app avisa cuando hay un resumen nuevo.

### Mapa
- **Similitud acústica**: tus canciones en un plano donde las que suenan parecido quedan cerca (t-SNE), agrupadas y con nombre.
  - **Rodear una zona** con el dedo (botón del lazo): sus canciones, ordenadas para que cada una suene parecida a la
    anterior, se reproducen, van a la cola o se guardan como lista.
  - **Puente** entre dos canciones: tocas una, *Puente hacia otra canción…* y tocas la de llegada; sale una lista de 8 a 24
    canciones tuyas que va pasando de un sonido al otro, dibujada en el mapa.
- **Red de artistas**: tus artistas unidos por oyentes en común, en plano o en **3D** (con dos dedos se acerca y
  se lleva a un lado para girar alrededor de un extremo de la nube); cada artista abre su ficha con sus
  canciones, sus artistas afines y los que Descubrir recomienda a partir de él.

### Ajustes
- Qué **carpetas** son tu música (sin elegir nada, todas salvo WhatsApp, grabaciones y sonidos del sistema).
- **Modo claro, oscuro o el del sistema**.
- **Copia de seguridad** completa en Descargas y restauración.
- **Actualizaciones** desde este repositorio (ver arriba).

---

## Permisos y privacidad

| Permiso | Para qué |
|---|---|
| Música y audio (`READ_MEDIA_AUDIO`) | Leer tus canciones para analizarlas y reproducirlas. |
| Notificaciones | Avance del análisis y controles del reproductor. |
| Internet | Deezer, MusicBrainz y ListenBrainz (recomendaciones y fragmentos), bajar el modelo y buscar actualizaciones. |
| Instalar aplicaciones | Instalar las actualizaciones que la propia app descarga. |
| Servicio en primer plano | Analizar y reproducir con la pantalla apagada. |

Tu biblioteca, los vectores de sonido, el historial y tus listas se guardan **solo en el móvil** (en el PC, solo en tu
carpeta de usuario, `%APPDATA%\BrickByBrick`). La versión de Windows solo lee las carpetas que eliges. Lo único que sale son las
consultas a las APIs públicas de arriba (nombres de artistas y canciones) y las descargas de este repositorio. No hay
analítica ni anuncios.

---

## Licencia

Brick by Brick es gratuita para uso personal. Su código no es público y no se permite copiarla, modificarla ni redistribuirla: ver [LICENSE](LICENSE).

---

## Datos y piezas de terceros

- Modelo de audio: [laion/larger_clap_music](https://huggingface.co/laion/larger_clap_music) (Apache 2.0), ejecutado con
  [ONNX Runtime](https://onnxruntime.ai).
- Recomendaciones y fragmentos: [API pública de Deezer](https://developers.deezer.com/api),
  [ListenBrainz](https://listenbrainz.org) y [MusicBrainz](https://musicbrainz.org).
- Reproductor: [AndroidX Media3](https://developer.android.com/media/media3).
- App híbrida: [Capacitor](https://capacitorjs.com) en Android y [Electron](https://www.electronjs.org) en Windows.
