# OpenCooking Web Frontend

Vue.js 3 + Nuxt.js 3 Frontend für die OpenCooking Plattform.

## Tech Stack

- Vue.js 3 (Composition API)
- Nuxt.js 3
- JavaScript (TypeScript optional)
- Tailwind CSS (empfohlen für UI)
- Pinia (State Management)

## Installation

```bash
npm install
```

## Development Server

```bash
npm run dev
```

Die Anwendung läuft unter `http://localhost:3000`

## Build

```bash
# Production Build
npm run build

# Preview Production Build
npm run preview
```

## Wichtige Befehle

```bash
# Neue Komponente generieren
npx nuxi add component ComponentName

# Neue Page generieren
npx nuxi add page pageName

# Dependencies installieren
npm install

# Dev Server starten
npm run dev
```

## Projektstruktur

```
web-frontend/
├── assets/          # CSS, Bilder, Fonts
├── components/      # Vue Komponenten
├── composables/     # Wiederverwendbare Composition Functions
├── layouts/         # Layout-Komponenten
├── pages/           # Routen (automatisches Routing)
├── plugins/         # Vue Plugins
├── public/          # Statische Dateien
├── server/          # Server API Routes (optional)
├── stores/          # Pinia Stores
└── nuxt.config.ts   # Nuxt Konfiguration
```
