# YT Music para Kodi

<p align="center">
  ![Icono del complemento YT Music](/img/icon.png)
</p>

  <img src="img/qt-dlp.png" alt="qt-dlp" width="500">

Addon de música para [Kodi](https://kodi.tv) que muestra tu **biblioteca de YouTube Music** (artistas, álbumes y listas de reproducción), permite **buscar** y reproduce siempre la **versión de estudio** de cada canción, no la edición del vídeo musical.

> Proyecto no oficial. No está afiliado, patrocinado ni respaldado por Google ni por YouTube.

## Características

- **Tu biblioteca, no todo el catálogo:** al entrar en un artista solo ves lo que tienes guardado; hay un acceso aparte a su discografía completa.
- **Funciona sin iniciar sesión:** buscar álbumes, artistas y canciones y reproducirlos no requiere cuenta.
- **Versión de estudio:** para los álbumes se usan las pistas de la lista `OLAK5uy…` tal como las ve `www.youtube.com`, igual que hace `mpv`.
- **Sin esperas entre canciones:** un servicio en segundo plano descarga las siguientes pistas de la cola mientras suena la actual.
- **Cola nativa de Kodi:** menú contextual con *Añadir a la cola* y *Reproducir a continuación* para pistas, álbumes y listas.
- **Inicio de sesión cómodo:** lee las cookies de tu navegador y, si hay varias cuentas de Google, te deja elegir cuál usar.
- Portada del álbum como fondo mientras suena.

## Requisitos

- Kodi 20 o superior (Python 3.10+).
- [`yt-dlp`](https://github.com/yt-dlp/yt-dlp) instalado en el sistema (en Arch: `yt-dlp` en los repositorios o AUR). Para que YouTube funcione bien, yt-dlp necesita además un entorno de JavaScript como `deno`.
- Dependencia de Kodi: `script.module.requests` (se instala sola).

## Instalación

1. Descarga `plugin.audio.ytmlibrary-<versión>.zip`.
2. En Kodi: *Complementos → Instalar desde un archivo zip* (activa antes «Orígenes desconocidos» si te lo pide).
3. Si no precarga las canciones, reinicia Kodi una vez (el servicio arranca con Kodi).

## Iniciar sesión (opcional)

Solo hace falta para ver *tu* biblioteca.

1. Inicia sesión en `music.youtube.com` en tu navegador.
2. En Kodi: *YT Music → Ajustes → Iniciar sesión desde el navegador (automático)*, o la entrada del menú principal.
3. Elige el navegador. Si tienes varias cuentas de Google abiertas, elige con cuál entrar.

Alternativas: pegar la cabecera `Cookie`, o importar un `cookies.txt`. *Elegir otra cuenta de Google* permite cambiar de cuenta sin repetir el proceso. Las credenciales se guardan solo en la carpeta de datos del addon, en tu equipo.

## Uso

| Menú | Qué hace |
|---|---|
| Artistas / Álbumes / Listas | Tu biblioteca (requiere sesión) |
| Buscar | Álbumes, artistas o canciones de todo YouTube Music |
| Ajustes | Cuenta, yt-dlp, precarga y **Diagnóstico** |

Menú contextual (tecla `C` o pulsación larga): *Añadir a la cola* / *Reproducir a continuación*.

## Solución de problemas

- **Pulsa «Diagnóstico»** en los ajustes: muestra la versión de yt-dlp, la cuenta activa, cuántos elementos tiene tu biblioteca y una prueba de audio.
- **Mi biblioteca sale vacía:** probablemente has entrado con otra cuenta de Google. Usa *Elegir otra cuenta de Google*.
- **Suena la edición del vídeo:** activa el registro de depuración de Kodi y busca líneas con `ytmlibrary` en `kodi.log`: dicen qué lista de YouTube se usó y qué ID se reprodujo.
- **Error al reproducir:** actualiza yt-dlp; YouTube cambia a menudo.

## Cómo funciona

- La biblioteca y la búsqueda usan [ytmusicapi](https://github.com/sigma67/ytmusicapi) (incluida en `resources/lib`).
- El audio se descarga con yt-dlp a una caché local (se conservan las 40 pistas más recientes) y Kodi lo reproduce desde ahí.
- El servicio `service.py` vigila la cola de música de Kodi y precarga las pistas siguientes.

## Aviso

Este addon es una herramienta de uso personal. Eres responsable de usarla conforme a los términos de servicio de YouTube y a la ley de tu país. El addon no elude ningún DRM.

## Créditos y licencias

- Código del addon: [MIT](LICENSE.txt).
- [ytmusicapi](https://github.com/sigma67/ytmusicapi) (MIT, © sigma67), incluida en `resources/lib/ytmusicapi`.
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), usado como programa externo; no se distribuye con el addon.
- Icono y fanart: diseño original, bajo la misma licencia que el código.
