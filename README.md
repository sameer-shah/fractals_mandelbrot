# Mandelbrot Set

An interactive Mandelbrot set explorer. Drag to move, scroll or pinch to zoom, or jump to
well-known spots such as Seahorse valley and the mini Mandelbrot. The page also explains what
the set is and how the picture is computed.

Live at <https://sameer-shah.github.io/fractals_mandelbrot/>.

It is a single static `index.html` with no build step, served by GitHub Pages from `main`.

## How it stays fast

The image is computed in the browser, pixel by pixel:

- **Web Workers:** the image is split into strips and computed in parallel on every CPU core.
- **Progressive rendering:** a 1/4-resolution pass is drawn first (and the previous frame is
  shifted/scaled instantly while dragging), then the full-resolution pass.
- **Direct pixel writes:** colours go straight into an `ImageData` buffer via a colour lookup
  table, instead of one `fillRect` call per pixel.
- **Interior shortcut:** points inside the main cardioid and the period-2 bulb are recognised
  with a formula and skipped.
- **Adaptive iterations:** the iteration limit grows with the zoom level.

Zoom is capped at about 10^13×, the limit of 64-bit floating point.
