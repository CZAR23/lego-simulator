# LEGO Simulator

A web-based 3D simulator for LEGO building steps.

## Live Demo

Experience the live demo here: **[https://CZAR23.github.io/lego-simulator/](https://CZAR23.github.io/lego-simulator/)**
(Note: Replace `lego-simulator` with your actual repository name if it differs).

## How to run locally
You can serve the directory using a simple HTTP server (due to CORS policies for loading GLB and JSON files):

```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000/lego_simulator.html` in your browser.

## Features
- **3D Visualization:** Uses Three.js to render LEGO bricks.
- **Step-by-step Assembly:** Parses step data to animate connection of parts.
- **Live Demo Loading:** Click the "LOAD LIVE DEMO" button to auto-load the included scene.
- **Custom Uploads:** Upload your own scene JSON generated with compatible part metadata.

## Structure
- `lego_simulator.html` - The main application UI and logic.
- `glb/` - Contains the 3D models of the parts.
- `json/` - Contains demo simulation scenes.
- `all.json` - Contains metadata and connection point data for parts.
