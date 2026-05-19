# LEGO Simulator Hub

A web-based 3D environment for visualizing and simulating LEGO models.

## Live Demo

Experience the live demo here: **[https://CZAR23.github.io/lego-simulator/](https://CZAR23.github.io/lego-simulator/)**
*(Note: Replace `lego-simulator` with your actual repository name if it differs).*

## How to run locally
You can serve the directory using a simple HTTP server (due to CORS policies for loading GLB and JSON files):

```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000/` in your browser.

## Features
- **Central Hub Landing Page:** A sleek portal to choose your experience.
- **LEGO Playground:** A standard 3D viewer environment for static LEGO structures.
- **LEGO Step Simulator:** 
  - **3D Visualization:** Uses Three.js to render and animate LEGO bricks.
  - **Step-by-step Assembly:** Parses step data to animate connection of parts.
  - **Live Demo Loading:** One-click loading of predefined assembly scenes.

## Structure
- `index.html` - The main landing page portal.
- `lego_simulator.html` - The interactive step-by-step build simulator.
- `lego.html` - The standard LEGO 3D viewer/playground.
- `glb/` - Contains the 3D models of the parts.
- `json/` - Contains demo simulation scenes.
- `all.json` - Contains metadata and connection point data for parts.
