# GameTheory

**Find the rules that slow down your game.**

GameTheory is a local-first playtest notebook for tabletop game designers. It helps collect in-context player observations and analyze rulebook friction between revisions.

## Run the application
Download or clone this repository and open `index.html` in a modern browser. This is the complete, self-contained application, including the fonts, CSS and JavaScript. No installation, API key or server is required for local use.

## Editable source
Download and extract [GameTheory-v1.0-GitHub.zip](GameTheory-v1.0-GitHub.zip). It contains the original modular project with HTML, CSS, JS, font assets, tests, a CI workflow, standalone build script and commercial handover documentation.

From the extracted `gametheory` folder:

```sh
npm test
python3 -m http.server 8000
```

25 automated tests passed in the development environment. Real-browser smoke testing is included in the source archive but has not yet been run.

## Features
- Versioned rulebooks and invitation links/QR codes.
- Contextual participant observations, repeat openings and active reading time.
- Section-level analytics, revision comparison and feedback resolution.
- Result imports, report export, and workspace backup.
- Local-first storage, no mandatory third-party service or paid runtime dependency.

Players return their results manually as JSON files or copied JSON. Automatic cloud synchronization and payment processing are not included. The included sample game and sample observations are fictional.

For full architecture, privacy, release checklist and buyer handover instructions, see the documents within the source archive. Third-party licensing notices are included there and in the repository.

This repository is private. Verify IP and transfer terms before an exclusive sale, and use a host whose terms permit your intended commercial operation.
