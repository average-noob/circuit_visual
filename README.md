# Circuit lab

**[Open the web app → average-noob.github.io/circuit_visual](https://average-noob.github.io/circuit_visual/)**

An interactive DC circuit teaching module for introductory physics (Physics 2).

It covers five circuits: series, parallel, combination, RC (capacitor) and RL (inductor).
Each circuit can be viewed three ways:

- **3D, free rotation**: realistic parts (battery, color-banded resistors or light bulbs, knife switch, parallel-plate capacitor, enamelled-wire inductor) floating in space. Drag to turn it any way, right-drag to move, scroll or pinch to zoom, click a part to inspect it.
- **Water pipes**: the same circuit as a pump, narrow pipes, a rubber membrane (capacitor) and a heavy water wheel (inductor).
- **2D diagrams**: the schematic beside the water-pipe analogy.

Sliders change the EMF and component values. Meters, Kirchhoff's-law bars, time graphs for RC and RL, worked equations and "Try this" questions update live. Time-dependent circuits stop about 10 s after reaching steady state.

## Run it

Open `index.html` in a browser. It is a single file with no build step.
The 3D view loads three.js 0.147.0 from jsDelivr, so it needs an internet connection and WebGL; the 2D view works offline.

To publish it, turn on GitHub Pages: **Settings → Pages → Deploy from a branch → main / root**.

## Model assumptions

Wires have no resistance. Resistors and bulbs are ohmic. The capacitor and inductor are ideal.
