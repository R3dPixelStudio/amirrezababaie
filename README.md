# Interactive résumé

A React and TypeScript portfolio that combines a 3D canvas, a page overlay and a printable résumé.

[App.tsx](src/App.tsx) shows how the preloader, canvas container and overlay fit together. Start with the CanvasContainer component for scene changes and ResumePDF for changes to the document view. Check both the interactive layout and print preview when editing shared content.

## Run locally

From the repository root with Node.js and npm installed, run

```sh
npm install
npm run dev -- --host 127.0.0.1
```

Open the URL Vite prints. Run `npm run build` for the production bundle.
