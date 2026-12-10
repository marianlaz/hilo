---
name: hilo-mirar
description: >-
  Mira un video entero desde un link: lo baja, transcribe todo lo que se dice y mira los cuadros. Sirve para
  Instagram, YouTube, TikTok, X, Vimeo y todo lo que soporta yt-dlp. Usar cuando la persona pase un link de un
  video, un reel o un short y diga "miralo", "estudialo", "analizalo", "qué dice", "de qué va", "transcribilo".
  Conecta con hilo-comunicacion (qué te quiere hacer sentir) y hilo-escribir (si de lo visto sale una pieza).
user_invocable: true
---

# hilo-mirar

## Conecta con
- `hilo-comunicacion`: la pregunta "qué te quiere hacer sentir y con qué palanca" sale de ahí (9/12/2026).
- `hilo-escribir`: si lo que se vio da para una pieza de Hilo.
- `hilo-critical-thinking`: antes de afirmar qué dice o qué busca el video.

Mirás el video completo antes de decir nada: lo que se escucha y lo que se ve. Todo local, sin claves.

## Qué necesita
- `uv`, `ffmpeg` y `deno` (`brew install uv ffmpeg deno`). yt-dlp y whisper corren con `uvx`, no se instalan.
  Sin deno, yt-dlp avisa que YouTube está deprecado y pierde formatos (desde fines de 2025).
- La primera vez whisper baja su modelo (~1,6 GB, `whisper-large-v3-turbo`) a `~/.cache/huggingface`. Avisá antes.
- Mac con Apple Silicon para `mlx-whisper`. En otra máquina, usá `uvx --from openai-whisper whisper`.

## Pasos
Trabajás en una carpeta nueva del scratchpad, una por video (`D`).

1. **Bajar.** Si solo hay que transcribir, bajá audio solo (es 2 a 3 veces menos y whisper lo lee directo):
   `uvx --from 'yt-dlp[default,curl-cffi]' yt-dlp -i -f 'bestaudio[ext=m4a]/bestaudio' -o "$D/audio.%(ext)s" --write-info-json --write-auto-subs --sub-langs 'es-orig' --sub-format 'json3/vtt' --extractor-args 'youtube:skip=translated_subs' "<link>"`
   Si hace falta mirar los cuadros, cambiá `-f` por `'bv*[height<=720]+ba'` y `-o "$D/video.%(ext)s"`.
   Reglas que salieron del 9/12/2026: `-i` para que un subtítulo roto no aborte la bajada; pedir solo los subtítulos
   del idioma original (`es-orig`, o `.*-orig` si no es español). Los auto-traducidos dan HTTP 429 y abortan todo.
   Si dice "login required" o 401: el video es privado o Instagram limitó. Preguntá antes de usar cookies y
   sumá `--cookies-from-browser firefox` (Chrome suele fallar por cómo cifra las cookies).
2. **Datos**: del `*.info.json` sacá autor, fecha, duración (`ffprobe` si viene vacía), descripción, capítulos, likes y comentarios.
3. **Audio a texto**, aunque haya subtítulos (los automáticos fallan). Sin pasar por wav: mlx-whisper llama a ffmpeg por dentro.
   `uvx --python 3.12 --from mlx-whisper mlx_whisper "$D/audio.m4a" --model mlx-community/whisper-large-v3-turbo --language es --condition-on-previous-text False --word-timestamps True --hallucination-silence-threshold 2 -f txt -o "$D"`
   Por qué esos flags (9/12/2026, un podcast de 54 min salió entero como "..."): mlx-whisper no tiene detector de voz;
   si arranca con música, alucina y con `condition-on-previous-text` arrastra la alucinación hasta el final.
   `hallucination-silence-threshold` solo funciona con `word-timestamps True`; sin eso se ignora y el CLI no avisa.
   Si igual sale todo "...", repetí con `--clip-timestamps N` saltando los segundos de intro.
   Si el idioma no es español, cambiá `--language`. Tarda unos 5 veces menos que la duración del audio en una M1.
   Probado y descartado el 10/12/2026: `parakeet-mlx` (parakeet-tdt-0.6b-v3) es el doble de rápido pero en este mismo
   podcast devolvió inglés inventado mezclado con español ("why the tortugas are?") y el CLI no tiene flag de idioma.
4. **Cuadros** (solo si bajaste video): una hoja de contactos para la vista general y cuadros sueltos para leer lo chico.
   Elegí `N` para que salgan unos 12 cuadros (duración / 12, mínimo 2 s):
   `ffmpeg -loglevel error -i "$D/video.mp4" -vf "fps=1/N,scale=320:-1,tile=4x3" -frames:v 1 "$D/hoja.jpg"`
   `ffmpeg -loglevel error -i "$D/video.mp4" -vf "fps=1/N,scale=720:-1" "$D/c_%03d.jpg"`
   Leé la hoja con Read. Si hay texto en pantalla que no se lee, abrí el cuadro suelto.
   Videos de más de 10 minutos: hoja por tramos, y avisá cuánto miraste. Si no bajaste video, decí que no lo viste.

## Qué entregás
1. Ficha: autor, fecha, duración, link.
2. De qué va, en dos o tres líneas.
3. Lo que se dice (resumen, y la transcripción entera si la piden) y lo que se ve, por separado.
   Si piden la transcripción, dejala en un archivo con ficha arriba (canal, fecha, duración, link, cómo se hizo) y mandala.
4. **Lo que no cierra**: donde la voz y la pantalla dicen cosas distintas, números que no dan, promesas sin prueba,
   citas sin fuente. Ejemplo real: la voz decía 23 pedidos y la pantalla mostraba 22.
5. Qué busca el video (vender, juntar comentarios, enseñar), si se nota. Y **qué te quiere hacer sentir y con qué palanca**
   (vulnerabilidad, tribu, enemigo común, "vos sos especial"): la biopsia de `hilo-comunicacion`.
6. Dónde quedaron los archivos, con la ruta completa.

No inventás lo que no se ve ni se escucha. Si un tramo no se entiende, lo decís.
