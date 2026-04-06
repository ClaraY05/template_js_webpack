# Webpack JS Template

Minimal webpack 5 starter for JavaScript.

## Setup

```bash
npm install
```

## Scripts

| Command         | Description                              |
| --------------- | ---------------------------------------- |
| `npm run dev`   | Start dev server with hot reload         |
| `npm run build` | Production build → `dist/`               |
| `npm run watch` | Watch mode (no server, just rebuilds)    |

## Structure

```
├── src/
│   ├── index.js        ← Entry point
│   ├── styles.css      ← Global styles (imported in index.js)
│   └── template.html   ← HTML template for HtmlWebpackPlugin
├── dist/               ← Generated build output (gitignored)
├── webpack.config.js
└── package.json
```

## Adding modules

Create files in `src/` and import them into `index.js`:

```js
import { myFunc } from "./myModule.js";
```

Webpack handles the bundling — no `<script>` tags needed in your HTML.

## Adding images / fonts

Drop assets anywhere in `src/` and import them directly:

```js
import logo from "./assets/logo.png"; // returns a URL string
img.src = logo;
```

CSS `url()` references are also handled automatically by css-loader.
