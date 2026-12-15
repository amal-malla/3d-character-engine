# 3D character engine

A cartoon character made entirely with [three.js](https://threejs.org/) code. No 3D model files and no images: every part (face, hair, clothes, board) is built from shapes in JavaScript.

## What it can do

- **Move:** breathe, blink, wave, nod, point at a board, think, turn around, and a camera close-up
- **Express:** calm, happy, excited, curious and puzzled faces
- **Talk:** type a line and the character says it with a moving mouth and captions
- **Voice:** choose any voice on your device and set its pitch and speed
- **Your own voice:** load a recording (MP3, WAV, M4A) and the mouth moves with it
- **Interact:** drag to turn the character, click it and it reacts

## Run it

Open `index.html` in a browser.

## How it works

- The body is built from spheres, cylinders and lathe shapes.
- A small animation loop blends each pose and expression smoothly.
- Speech uses the browser's Web Speech API. Lip sync for recordings measures the loudness of the audio with the Web Audio API.
- The board is drawn on a canvas and used as a texture.

## Credits

Designed and directed by Amal Malla. The code was written with the help of Claude (Anthropic), an AI assistant.

## License

All rights reserved. See [LICENSE](LICENSE).
