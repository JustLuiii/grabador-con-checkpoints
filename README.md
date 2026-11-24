<img src="capturas/icono.png" alt="Icono de Checkpoint: una bandera clavada en una barra de progreso" width="96" align="right">

# Checkpoint

[English](README.en.md) · **Español**

Graba tu pantalla, tu camara o ambas en Windows, y **marca los momentos
importantes mientras grabas** con un atajo de teclado, sin detener la
grabacion. Despues, el reproductor te lleva directo a cada momento, convierte
lo que se dijo en texto (en tu propio equipo) y te deja exportar resumenes,
transcripciones y clips.

Pensado para reuniones, clases, demostraciones y soporte: en vez de volver a
ver una hora de video para encontrar "la parte donde explicaron X", saltas
directo ahi.

| Reproductor con subtitulos y marcas | Transcripcion y checkpoints |
|---|---|
| ![Reproductor con subtitulos y la marca de un checkpoint en la barra](capturas/reproductor.png) | ![Lista de checkpoints con miniatura y transcripcion sincronizada con el video](capturas/transcripcion.png) |
| **Grabar** | **Buscar por lo que se dijo** |
| ![Opciones de grabacion: pantalla, camara, microfono y calidad](capturas/grabar.png) | ![Busqueda en Mis grabaciones que encuentra frases dichas en los videos](capturas/biblioteca.png) |

## Descargar

**[⬇ Descargar la ultima version](../../releases/latest)** (archivo
`Checkpoint-Setup-<version>.exe`, ~105 MB).

Requisitos: **Windows 10 o 11 de 64 bits**.

## Instalar

1. Abre el archivo descargado y elige el idioma: **Español** o English. La
   app arranca en ese idioma, y despues puedes cambiarlo en ⚙.
2. Como la app todavia no esta firmada digitalmente, Windows puede mostrar
   **"Windows protegio su PC"**. Pulsa **"Mas informacion"** y despues
   **"Ejecutar de todas formas"**.
3. Elige la carpeta de instalacion (o deja la que propone) y termina.
   Si ya tenias una version anterior (antes se llamaba **"Grabador con
   Checkpoints"**), la nueva la reemplaza y tus grabaciones, checkpoints y
   ajustes se conservan. Si despues ves las dos en **Configuracion de Windows →
   Aplicaciones**, desinstala la de nombre viejo: no borra tus grabaciones.
4. Abrela desde el acceso directo del **escritorio** o del **menu Inicio**.

Algunos antivirus revisan con mas cuidado las apps sin firma digital. Si el
tuyo muestra un aviso, avisa a quien te compartio la app.

## Como se usa

### 1. Grabar

En la pestana **Grabar** eliges que grabar (pantalla, camara o ambas), si
quieres grabar tu microfono y la calidad. Al pulsar **"Iniciar grabacion"**
eliges que pantalla o que ventana grabar (por ejemplo, solo la ventana de
Teams). La app **no aparece en el video**, y un **panel flotante** pequeno te
deja pausar, detener y marcar momentos.

Si te equivocaste de pantalla o quieres mostrar otra cosa, pulsa **"⇄ Cambiar
pantalla o ventana"** (o **⇄** en el panel flotante): la grabacion sigue sin
cortarse.

### Mostrar la app al compartir pantalla

Para que no salga en tus grabaciones, la app tampoco se ve cuando compartes
pantalla en Discord, Teams u OBS. Si quieres mostrarsela a alguien, pulsa
**📺** (arriba a la derecha) para activar el **modo presentacion**. Mientras
esta activo veras un aviso: si grabas tu pantalla completa, la app tambien
saldra en el video. Al cerrar y volver a abrir la app, vuelve a estar oculta.

### 2. Marcar momentos (checkpoints)

Mientras grabas, aunque la app este minimizada:

| Atajo | Que hace |
|---|---|
| `Ctrl+Shift+M` | Abre un formulario para ponerle titulo, descripcion y etiquetas al momento |
| `Ctrl+Alt+M` | Marca el momento al instante, sin abrir nada (le pones el titulo despues) |

El momento queda guardado cuando apretas el atajo, no cuando terminas de
escribir. Los atajos se pueden cambiar en ⚙.

### 3. Reproducir

En la pestana **Reproducir** estan todas tus grabaciones, con un buscador por
nombre, etiquetas, checkpoints y **lo que se dijo**. Con **📌** fijas las que
mas usas arriba, y puedes ordenarlas **arrastrandolas**. Al abrir un video:

- Los checkpoints aparecen como **marcas en la barra de progreso** (como en
  YouTube), con su titulo y una miniatura.
- Saltas de un checkpoint al siguiente con `Ctrl+→` / `Ctrl+←`.
- Tienes **subtitulos**, **pantalla completa**, **volumen** y **velocidad**.

| Atajo | Que hace |
|---|---|
| `Espacio` | Reproducir / pausar |
| `←` / `→` | Retroceder / avanzar 5 segundos |
| `Ctrl+←` / `Ctrl+→` | Checkpoint anterior / siguiente |
| `↑` / `↓` | Volumen |
| `M` | Silenciar |
| `C` | Subtitulos |
| `F` | Pantalla completa (`Esc` para salir) |
| `<` / `>` | Velocidad |

### 4. Transcribir lo que se dijo

En el reproductor, **"📝 Transcribir"** convierte el audio del video en
texto con sus tiempos. Funciona con espanol, ingles y muchos otros idiomas
(detecta solo en cual se habla):

- **Alta precision** (recomendada): calidad parecida a la de las
  grabaciones de Teams, incluso con ruido de fondo. Tarda mas.
- **Rapida**: buena con audio claro.

La app te dice cuanto va a tardar antes de empezar. Despues puedes **leer la
transcripcion** sincronizada con el video (clic en una frase para saltar ahi),
**buscar** palabras, ver **subtitulos** y **exportarla**.

La primera vez descarga el motor de transcripcion (~560 MB con la calidad
Alta precision; hace falta internet solo esa vez).

### 5. Compartir y exportar

- **Transcripcion** a Word o texto (con tus checkpoints como titulos de
  seccion) o como subtitulos (.srt para VLC/PowerPoint, .vtt para YouTube).
- **Checkpoints** a Word o Markdown, con miniaturas.
- **Recortar un clip** entre dos momentos, en .mp4, listo para WhatsApp,
  correo o Teams.
- **Compartir con checkpoints**: una copia del video con los checkpoints
  adentro; quien la abra con esta app los ve automaticamente.

## Privacidad

- **Todo queda en tu equipo.** Las grabaciones se guardan donde tu elijas y
  la transcripcion se hace en tu computadora: el audio y el video no se suben
  a ningun servidor.
- La app solo se conecta a internet para descargar el motor de transcripcion
  la primera vez que lo usas.

## Si algo sale mal

- **La app se cerro mientras grababa**: al volver a abrirla te ofrece
  **"Recuperar"** la grabacion (se pierde como mucho el ultimo segundo).
- **El disco se esta llenando**: la app avisa y, si hace falta, detiene y
  guarda sola la grabacion.
- **No se escucha mi voz en la grabacion**: revisa que "Grabar mi microfono"
  este activado y que el medidor se mueva al hablar. Si no hay ningun
  microfono conectado, la app graba igual y te avisa.

## Desinstalar

Desde **Configuracion de Windows → Aplicaciones**, o con el desinstalador del
menu Inicio. Desinstalar **no borra tus grabaciones** ni tu biblioteca; si
quieres borrar tambien la configuracion de la app, elimina la carpeta
`%APPDATA%\grabador-checkpoints`.
