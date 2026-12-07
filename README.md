# Neon Snake

A polished, single-file HTML5 canvas snake game. No build step, no dependencies — just open `index.html` in any modern browser.

## Features
- 🎮 Canvas rendering with a subtle grid on a dark board
- 🟢 Neon snake (green body, cyan head) and pink food for high contrast
- 📊 Live score, best score (persisted in `localStorage`), and speed multiplier
- ⚡ Speed increases as you eat — the game gets faster the further you go
- 💀 Game-over screen with one-click restart
- 🎨 Respects `prefers-color-scheme` (page retints; the board stays dark for neon contrast)
- 📱 Responsive layout, crisp on high-DPI screens

## Controls
| Action | Keys |
| --- | --- |
| Move | Arrow keys or `WASD` |
| Start / Restart | `Space` or `Enter` |

## Play
```
open index.html
```
Or serve it locally if you prefer:
```
npx serve .
```
