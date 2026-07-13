# TrafficWatch

![Node.js](https://img.shields.io/badge/Node.js-20-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?style=flat&logo=express&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-ws-blue?style=flat)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900?style=flat&logo=leaflet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

A self-hosted, real-time live traffic map combining aircraft, marine vessels, and road traffic conditions on a single interactive Leaflet map. Built with a Node/Express backend and a WebSocket bridge for live ship data.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Run with Docker](#run-with-docker)
  - [Run without Docker](#run-without-docker)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## Features

- ✈️ **Live aircraft tracking** via the OpenSky Network API
- 🚢 **Live marine vessel tracking** via AISstream, streamed to the client over WebSocket
- 🚗 **Real-time road traffic overlay** via TomTom traffic tiles
- 🗺️ **Multiple map styles** — dark, voyager, positron, topographic, and satellite base layers
- 🔌 Lightweight Express backend acting as an API/WebSocket proxy, keeping provider keys server-side
- 🐳 One-command Docker deployment

## Tech Stack

- **Backend:** Node.js, Express, `ws` (WebSocket server)
- **Frontend:** Leaflet.js, vanilla HTML/CSS/JS
- **Data sources:** OpenSky Network (flights), AISstream (marine AIS), TomTom (traffic tiles)
- **Deployment:** Docker & Docker Compose

## Getting Started

### Prerequisites

- API credentials for the services you want to enable:
  - [OpenSky Network](https://opensky-network.org/) client ID/secret
  - [AISstream](https://aisstream.io/) API key
  - [TomTom](https://developer.tomtom.com/) API key

### Run with Docker

```bash
git clone https://github.com/<your-username>/trafficwatch.git
cd trafficwatch
cp .env.example .env
# edit .env and add your own API keys
docker compose up -d --build
```

Open your browser to:

```text
http://localhost:26500
```

### Run without Docker

```bash
git clone https://github.com/<your-username>/trafficwatch.git
cd trafficwatch
cp .env.example .env
# edit .env and add your own API keys
npm install
npm start
```

The server listens on the port set by `PORT` in `.env` (default `3000`).

## Configuration

All configuration is handled via environment variables in `.env` (see `.env.example`):

| Variable | Description |
|---|---|
| `PORT` | Port the Express server listens on |
| `OPENSKY_CLIENT_ID` | OAuth client ID for the OpenSky Network API |
| `OPENSKY_CLIENT_SECRET` | OAuth client secret for the OpenSky Network API |
| `AISSTREAM_API_KEY` | API key for AISstream marine vessel data |
| `TOMTOM_API_KEY` | API key for TomTom traffic tile layer |

Any feature whose corresponding key is missing will simply be disabled/skipped rather than crashing the server.

⚠️ Never commit your real `.env` file — only `.env.example` (with placeholder values) should be tracked in git. Treat all of the above as secrets: don't share them in issues, logs, or screenshots.

## Project Structure

```text
trafficwatch/
├── server.js          # Express server: API proxy + WebSocket bridge
├── package.json
├── Dockerfile
├── docker-compose.yaml
└── public/
    ├── index.html      # Map page
    ├── app.js           # Leaflet map + live data rendering
    └── style.css
```

## Contributing

Issues and pull requests are welcome — additional data sources, map styles, and performance improvements are all fair game.

## License

Add a license of your choice (e.g. MIT) before publishing — see [choosealicense.com](https://choosealicense.com/) if you're unsure which one fits.
