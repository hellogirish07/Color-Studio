# Color Palette Generator

A Vue 3 and Vite color palette studio for generating, organizing, sharing, and exporting coordinated color palettes.

## Features

- Five palette modes: random, monochrome, analogous, complementary, and triadic
- Lock individual colors while generating new combinations
- Copy individual HEX values or export the palette as CSS custom properties
- Undo and redo palette changes with up to 50 saved states
- Browse, restore, and regenerate palette history
- Share palettes through URL query parameters
- Keyboard shortcut: press `Space` to generate a palette
- Toggleable live preview with configurable role-to-color mappings
- Toast notifications for copy, lock, unlock, and sharing actions

## Tech Stack

- Vue 3 Composition API
- Vite
- Lucide Vue icons
- HTML, CSS, and JavaScript

## Prerequisites

- Node.js 20.19+ or 22.12+
- npm

## Project Structure

```text
src/
├── App.vue
├── main.js
├── style.css
└── components/
    ├── PaletteGenerator.vue
    ├── PaletteHistory.vue
    ├── PaletteHistory.css
    ├── SharePalette.vue
    ├── SharePalette.css
    ├── CSSExport.vue
    ├── CSSExport.css
    ├── ColorCard.vue
    ├── ColorCard.css
    ├── LivePreview.vue
    └── LivePreview.css
```
