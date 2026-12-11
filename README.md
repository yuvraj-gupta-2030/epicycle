# epicycle

**Draw any loop. It turns into spinning circles, and every circle is a note.**

Live demo of the project could be seen by downloading the index.html file.

Epicycle is a single-file audiovisual toy. Sketch a shape with your mouse or finger and it is decomposed with a Fourier transform into a chain of rotating circles (epicycles). The chain redraws your shape in glowing rainbow trails, and the same circles drive a synthesizer, so every drawing has its own sound.

## How it works

1. **Resample.** Your stroke is closed into a loop and resampled to 512 evenly spaced points.
2. **Fourier transform.** A hand-written discrete Fourier transform turns those points into 512 complex coefficients. Each one is a circle with a radius, a spin speed and a starting angle. They are sorted by size, so the biggest circles carry the shape.
3. **Epicycles.** The circles are chained tip to tail. Following the last tip traces your drawing.
4. **Sound.** The 18 biggest circles become oscillators. Spin speed picks a pentatonic note, radius sets loudness, and spin direction pans the note left or right. Each voice swells and fades as its circle rotates. The output runs through a compressor and an echo.
5. **Controls.** Move the cursor up and down to sweep the low-pass filter. Sliders set how many circles are used and how fast they spin.

## Run it

No build step and no dependencies. Open `index.html` in a browser. Sound starts on your first click or tap, because browsers require a gesture before playing audio.

## Built with

Written entirely with Claude in claude.ai chat and published as an Artifact. Plain HTML, CSS, Canvas 2D and the Web Audio API.
