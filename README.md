# Condo 3D studio

Walk through a real 2-bedroom condo in the browser, move the furniture around, and see it in a different style before spending any money.

It is one HTML file. No build step, no backend, no sign-in.

![3D view of the condo from above](preview.jpg)

**[Open the live demo](https://boechanghorn.github.io/condo-3d-studio/)**

## What you can do

- **Four views:** floor plan, 3D dollhouse, third-person walk, and first-person
- **Edit the furniture:** drag, rotate, copy, recolour, remove, or add from a catalogue of about 35 pieces
- **Restyle the whole home:** five presets, seven colour palettes, four floors, and paint for each area
- **Hang your own pictures:** images stay in your browser and are never uploaded
- **Day and night lighting**
- **Undo, redo and saved versions**, kept in your browser's local storage

## Controls

| Action | Mouse and keyboard | Touch |
| --- | --- | --- |
| Turn the 3D view | Drag | Drag |
| Pan | Right-drag, or Shift-drag | Two fingers |
| Zoom | Scroll | Pinch |
| Move furniture | Drag it | Drag it |
| Rotate or remove selected item | `R`, `Delete` | Buttons on screen |
| Walk | `W` `A` `S` `D`, or click the floor | Tap the floor |
| Look around while walking | Drag, or left and right arrows | Drag |
| Undo, redo | `Ctrl+Z`, `Ctrl+Shift+Z` | Buttons on screen |

## Run it

Open `index.html` in Chrome, Edge, Firefox or Safari. You need an internet connection, because Three.js and the font load from a CDN.

File previews inside chat apps usually block scripts, so share a hosted link and not the file.

## How it works

- **Rendering:** [Three.js](https://threejs.org) r128, with shadows and image-based reflections. It redraws only when something changes, to save battery.
- **Walls:** a short list of segments with door and window openings. The same list drives the 3D geometry, the collision checks and the spots where art can hang.
- **Furniture:** every piece is built in code from simple shapes. There are no model files to download.
- **Textures:** tile, wood, marble and fabric are drawn on a canvas when the page loads.
- **Click to walk:** a breadth-first search over a 9 cm grid, then the path is straightened where there is a clear line.
- **State:** the design is one small JSON object, which makes undo, presets and saved versions simple.

## How it was made

I supplied photos, a walkthrough video and the idea. The layout came from a published floor plan, checked against the video. The code was written with Claude, Anthropic's AI assistant.

## Limits

- Room sizes are estimates scaled from the total floor area. Measure before buying furniture.
- Furniture is a simplified likeness, not an exact copy.
- The building's name and location are left out on purpose.
