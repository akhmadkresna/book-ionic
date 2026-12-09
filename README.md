# Color the Car! 🎨🚗

A simple coloring game for kids. Pick a color, tap a part of the picture to fill it.
Pure HTML + Canvas, no build step, works on phones and tablets.

- Tap a part to color it (🧽 = eraser, rainbow = changes color each tap)
- ↩️ undo, 🗑️ start over, 💾 save as PNG, 🔊 sound on/off
- Progress is saved in the browser

## Add a new picture
In `index.html`, create another object like `CAR` (regions are SVG path strings in an 800x500 space) and add it to `PICTURES`. A picture picker appears automatically when there is more than one.

## Hosting
GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
