# Bot Studio

A browser-based creative workshop by Meghna Sarmah. Three illustrated bot personas turn a brief into a story seed, character concept, color palette, and downloadable generative SVG poster.

**[Open the live workshop](https://meghna020.github.io/bot-studio/)**

## What it does

- Four creative worlds: dreamlike, cosmic, wild, and midnight.
- A creative-energy control changes composition density and story stakes.
- Seeded procedural generation makes each poster reproducible.
- Save up to twelve creations locally, reopen them, or remove them.
- Export an editable SVG poster or Markdown creative brief.
- Responsive layout, keyboard controls, labeled inputs, live status feedback, and reduced-motion support.

## How it works

Pip assembles story ingredients, Dot builds a character, and Hue composes a poster. These are **rule-based creative personas, not AI agents or language models**. The brief becomes the concept title and story premise; the app does not semantically interpret arbitrary prompts. Authored ingredients combine with seeded geometry and palette rules. No API keys, paid backend, or build step is needed.

The three files are `index.html`, `studio.css`, and `studio.js`. Serve this directory with any static web server. The parent portfolio publishes it through GitHub Pages.

## Privacy and limitations

Briefs and saved creations stay in the browser. Google Fonts is requested for typography, with system font fallbacks. Saves are specific to the browser and can disappear if site data is cleared. Export important work. Output is a starting point for creative exploration; story ingredients are finite and may repeat. Posters are SVG files, not AI-generated raster images.

## Project focus

Creative coding, deterministic procedural generation, SVG composition, client-side state management, accessible interaction design, and static deployment.
