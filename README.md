# reels-code-3d

Reels verticales explicativos en **3D estilo toon, hechos 100 % por código**: Three.js dibuja la escena, Chrome sin pantalla graba cuadro a cuadro y ffmpeg arma el video. Sin Blender, sin After Effects.

<p align="center"><img src="docs/proceso.svg" alt="Proceso de creación de un reel 3D por código" width="100%"></p>

## Videos

| ¿Por qué el tanque va en el techo? | Cohete que aterriza solo |
|---|---|
| <!-- VIDEO 1: arrastra aquí tanque_en_el_techo.mp4 al editar este README en GitHub --> _Video pendiente_ | <!-- VIDEO 2: arrastra aquí cohete.mp4 al editar este README en GitHub --> _Video pendiente_ |
| 14 s · 1080×1920 · loop | 70 s · 1080×1920 · cadena de "peros" |

> Para poner los videos: edita este archivo en GitHub y arrastra el `.mp4` encima del texto "Video pendiente". GitHub lo sube y lo muestra con reproductor.

<p align="center"><img src="docs/proceso.gif" alt="Proceso en GIF" width="480"></p>

## Cómo se hace

1. **Guion** — tipo "cadena de peros": cada solución destapa el siguiente problema. Hook de 5 golpes en 4 segundos.
2. **Voz** — locutor generado en Magnific; sus tiempos por palabra definen cámara y subtítulos, así nada queda desfasado.
3. **Escena** — `src/kit.js` (materiales toon, contorno de tinta, texturas procedurales, cámara por poses, subtítulos palabra por palabra, flujo, explosiones) + un archivo por video (`src/scene.js`, `src/rocket.js`).
4. **Render** — `render.mjs` abre la página en Chrome sin pantalla, avanza el reloj cuadro a cuadro y pasa las imágenes a ffmpeg. En GitHub Actions se graba en tramos paralelos.
5. **Sonido** — efectos y música sincronizados con la línea de tiempo (`audio.py`) y mezcla final con la voz.

## Recursos

| Parte | Herramienta |
|---|---|
| Escena 3D | [Three.js](https://threejs.org) |
| Empaquetado | esbuild |
| Grabación | puppeteer-core + Google Chrome |
| Video | ffmpeg (H.264, 30 fps) |
| Voz y música | Magnific (ElevenLabs / Gemini TTS, Lyria) |
| Efectos | Python (numpy, scipy) o Magnific |
| Fuente | Unbounded 800 |
| Render en la nube | GitHub Actions (`.github/workflows/render.yml`) |

## Uso local

```bash
npm ci
ENTRY=src/rocket.js npm run bundle
node render.mjs --stills 1,30,60     # revisar cuadros sueltos
node render.mjs video.mp4            # grabar
```

Escrito junto con Claude.
