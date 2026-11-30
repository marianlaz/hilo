---
name: hilo-mirar
description: >-
  Mira un video entero desde un link: lo baja, transcribe todo lo que se dice y mira los cuadros. Sirve para
  Instagram, YouTube, TikTok, X, Vimeo y todo lo que soporta yt-dlp. Usar cuando la persona pase un link de un
  video, un reel o un short y diga "miralo", "estudialo", "analizalo", "qué dice", "de qué va".
user_invocable: true
---

# hilo-mirar

Mirás el video completo antes de decir nada: lo que se escucha y lo que se ve. Todo local, sin claves.

## Qué necesita
- `uv` y `ffmpeg` (`brew install uv ffmpeg`). yt-dlp y whisper corren con `uvx`, no se instalan.
- La primera vez whisper baja su modelo (~1,6 GB, `whisper-large-v3-turbo`) a `~/.cache/huggingface`. Avisá antes.
- Mac con Apple Silicon para `mlx-whisper`. En otra máquina, usá `uvx --from openai-whisper whisper`.

## Pasos
Trabajás en una carpeta nueva del scratchpad, una por video (`D`).

1. **Bajar** con la info:
   `uvx --from 'yt-dlp[default,curl-cffi]' yt-dlp -o "$D/video.%(ext)s" --write-info-json --write-auto-subs --sub-langs 'es.*,en.*' "<link>"`
   Si dice "login required" o 401: el video es privado o Instagram limitó. Preguntá antes de usar cookies y
   sumá `--cookies-from-browser firefox` (Chrome suele fallar por cómo cifra las cookies).
2. **Datos**: del `video.info.json` sacá autor, fecha, duración (`ffprobe` si viene vacía), descripción, likes y comentarios.
3. **Audio a texto**, aunque haya subtítulos (los automáticos fallan):
   `ffmpeg -loglevel error -i "$D/video.mp4" -ar 16000 -ac 1 "$D/audio.wav"`
   `uvx --python 3.12 --from mlx-whisper mlx_whisper "$D/audio.wav" --model mlx-community/whisper-large-v3-turbo -f txt -o "$D"`
4. **Cuadros**: una hoja de contactos para la vista general y cuadros sueltos para leer lo chico.
   Elegí `N` para que salgan unos 12 cuadros (duración / 12, mínimo 2 s):
   `ffmpeg -loglevel error -i "$D/video.mp4" -vf "fps=1/N,scale=320:-1,tile=4x3" -frames:v 1 "$D/hoja.jpg"`
   `ffmpeg -loglevel error -i "$D/video.mp4" -vf "fps=1/N,scale=720:-1" "$D/c_%03d.jpg"`
   Leé la hoja con Read. Si hay texto en pantalla que no se lee, abrí el cuadro suelto.
   Videos de más de 10 minutos: hoja por tramos, y avisá cuánto miraste.

## Qué entregás
1. Ficha: autor, fecha, duración, link.
2. De qué va, en dos o tres líneas.
3. Lo que se dice (resumen, y la transcripción entera si la piden) y lo que se ve, por separado.
4. **Lo que no cierra**: donde la voz y la pantalla dicen cosas distintas, números que no dan, promesas sin prueba.
   Ejemplo real: la voz decía 23 pedidos y la pantalla mostraba 22.
5. Qué busca el video (vender, juntar comentarios, enseñar), si se nota.
6. Dónde quedaron los archivos, con la ruta completa.

No inventás lo que no se ve ni se escucha. Si un tramo no se entiende, lo decís.
