# World Map Adventure

An interactive, kid-friendly web app to learn countries, flags, and capitals through a playful 3D globe experience.

## Live Demo

- [learn-world-map.vercel.app](https://learn-world-map.vercel.app/)

## Features

- Interactive 3D globe with real country polygons
- 28 major countries across Europe, Asia, Africa, and the Americas
- Clickable countries with highlighted borders
- Country Explorer panel with:
  - Flag
  - Capital city
  - Fun fact
- Quiz Mode with flags-only multiple-choice options
- World Tour mode for guided country discovery
- Explored-country flag tracker with green check marks, shown after the first discovery
- Light mode by default with a persistent dark mode toggle
- Local progress persistence via `localStorage`
- Responsive layout for desktop and mobile

## Tech Stack

- Plain HTML, CSS, JavaScript
- [globe.gl](https://github.com/vasturiano/globe.gl) for 3D globe rendering
- External world GeoJSON for country polygons

## Run Locally

```bash
cd /Users/denishvachhani/Projects/LetsBuild/learn-world-map
python3 -m http.server 8000
```

## Project Structure

- `index.html` - complete app (UI, styling, game logic, theme toggle, and globe interactions)
- `README.md` - project documentation

## How To Play

1. Rotate and zoom the globe.
2. Tap a country to explore details in `Country Explorer`.
3. Tap `Quiz Mode` and select the correct flag.
4. Use `Repeat Hint` to hear/see the prompt again.
5. Tap `World Tour` for guided discovery mode.
6. Build your explored-country flag collection as you discover the map; it appears in the header after your first discovery.

## Notes

- Internet connection is required for loading globe assets and country polygon data.
- A hard refresh (`Cmd+Shift+R`) helps after major UI changes.
