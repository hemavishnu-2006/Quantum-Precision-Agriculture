# Quantum Precision Agriculture System

A bilingual (English and Telugu) smart-agriculture dashboard. The interface includes soil moisture, soil fertility and crop-yield indicators, irrigation controls, fertilizer information, pest alerts, voice alerts, analytics, soil information, crop information, and AI recommendation sections.

## Requirements

- Node.js 18 or later
- npm (included with Node.js)

## Run locally

1. Open this project folder in VS Code.
2. Open the VS Code terminal in this folder.
3. Install project dependencies (there are currently no third-party npm dependencies):

   ```bash
   npm install
   ```

4. Start the local web server:

   ```bash
   npm start
   ```

5. Open **http://localhost:3000** in Chrome or another browser.
6. To stop the server, press **Ctrl+C** in the terminal.

You can also open `index.html` directly in a browser, but using `npm start` is the recommended way to run the packaged project.

## Project structure

```text
Quantum_Precision_Agriculture_GitHub/
├── src/
│   └── server.js
├── node_modules/       # Local dependencies; ignored by Git
├── index.html          # Main dashboard
├── package.json
├── package-lock.json
├── README.md
├── .gitignore
└── start_here.txt
```

## GitHub upload

Upload the project folder contents to a GitHub repository. The `.gitignore` file intentionally excludes `node_modules`; GitHub users can recreate local dependencies with `npm install`.

## Notes

- The dashboard uses browser speech synthesis for voice alerts. Available Telugu voices depend on the operating system and browser.
- Some fonts, icons, charts, and soil images are loaded from external CDNs/URLs, so an internet connection may be needed for those resources.
- Sensor values shown in the dashboard are demonstration values unless connected to real sensor hardware and a backend.
