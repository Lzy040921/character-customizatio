# Character Customization Menu

Interactive 3D character customizer built with React and Three.js. Adjust facial features, body proportions, skin, and hair in real time on male and female GLB models.

## Features

- **Face** — morph targets for nose, lips, eyes, and jaw
- **Body** — bone-scale controls for overall size, arms, and neck
- **Skin / Hair** — skin tone, roughness, hair color, lipstick or facial hair, tattoo opacity
- **Presets** — export and import character looks as JSON
- **Undo / Redo** — history for customization changes
- **Debug modes** — wireframe view and photobooth lighting

## Tech stack

- React 18 + TypeScript + Vite
- Three.js via `@react-three/fiber` and `@react-three/drei`
- Zustand for character state
- Tailwind CSS for the overlay UI

## Getting started

### Prerequisites

- Node.js 18+ and npm

### Install and run

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

### Build

```bash
npm run build
npm run preview
```

## Project layout

```
src/
  components/   # Scene, Character, Sidebar
  store/        # Zustand character store
public/
  characters/   # female_model.glb, man_model.glb
```

Place or replace GLB assets under `public/characters/` so the paths match what `Character.tsx` loads.
