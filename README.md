# reels-code-3d

Reels verticales explicativos en **3D estilo toon, hechos 100 % por código**: Three.js dibuja la escena, Chrome sin pantalla graba cuadro a cuadro y ffmpeg arma el video. Sin Blender, sin After Effects.

<p align="center"><img src="docs/proceso.svg" alt="Proceso de creación de un reel 3D por código" width="100%"></p>

## Videos

### ¿Por qué el tanque va en el techo?
14 s · 1080×1920 · loop

https://github.com/user-attachments/assets/4bef8bc1-7ba0-43a2-9270-56c0f1edd597

### Cohete que aterriza solo
70 s · 1080×1920 · cadena de "peros"

https://github.com/user-attachments/assets/fd86dce7-b3b4-4875-9ee5-d337a19ff6bf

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
