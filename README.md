# 🎨 DoodleGrid
A hand-drawn style whiteboard in the browser. No login, no backend.

[**▶ Live demo**](https://raghavendra-kasireddy.github.io/doodlegrid/)

![DoodleGrid screenshot]<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/ebcd2fee-b0bc-4b21-ac58-d85e23bf8e18" />


## Features
- Pen, shapes, text, eraser
- Background and sketch color pickers
- Undo / redo (Ctrl+Z / Ctrl+Y)
- Autosave and PNG export

## Tech
TypeScript · Vite · HTML Canvas · Rough.js

## Run locally
npm install && npm run dev

## How it works
Drawings are stored as an `elements[]` array, and the canvas is redrawn from it.
