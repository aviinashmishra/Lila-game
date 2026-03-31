# LILA BLACK - Player Journey Visualization Tool

A web-based visualization tool for Level Designers to explore player behavior on game maps.

## Tech Stack

- **Frontend:** React + Vite
- **Map Library:** Leaflet.js with react-leaflet
- **Data Processing:** Python (PyArrow for parquet, JSON for output)
- **Deployment:** Static files (Vercel-ready)

## Quick Start

### Prerequisites
- Node.js 18+
- Python 3.8+

### Setup

```bash
# 1. Install frontend dependencies
cd frontend
npm install

# 2. Build the project
npm run build

# 3. Preview locally
npm run preview
```

### Data Processing (already done)

The processed data is in `frontend/public/output/`. To reprocess:

```bash
python process_data.py
python build_index.py
cp -r output/* frontend/public/output/
```

## Workflow: From Raw Data to Visualization

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Raw Parquet   │────▶│  Python Process  │────▶│   JSON Output   │
│   Files (.nakama)│     │  (process_data.py)│    │   (matches)     │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                          │
                                                          ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Leaflet.js    │◀────│  React Frontend  │◀────│    JSON Fetch   │
│   Map Render    │     │  (MapViewer)     │     │   (on demand)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

### Step 1: Raw Data (Parquet)
- Source: `player_data/February_*/` directories
- Format: `.nakama-*` files (parquet format)
- Contains: Player position events, kills, deaths, loot within matches

### Step 2: Data Processing (Python)
- Script: `process_data.py`
- Operations:
  1. Read all parquet files from `player_data/`
  2. Decode game events (Position, Kill, Death, Loot, Storm)
  3. Convert world coordinates (x, z) to pixel coordinates for each map
  4. Group events by match_id
  5. Downsample position events to 2s intervals
  6. Detect human vs bot players (UUID vs numeric ID)
  7. Export to JSON files in `output/`

- Script: `build_index.py`
- Operations:
  1. Scan processed JSON files
  2. Build index with metadata (date, map, player count, match ID)
  3. Output to `output/index.json`

### Step 3: Frontend (React + Leaflet)
- Loads `output/index.json` on startup for match filtering
- Fetches individual match JSON files on demand
- Renders:
  - Player paths (solid lines for humans, dotted for bots)
  - Event markers (kills, deaths, loot, storm deaths)
  - Heatmaps for kill/death density
  - Timeline playback with speed control

## Features

- **Map Visualization:** Display player paths on minimaps (AmbroseValley, GrandRift, Lockdown)
- **Human/Bot Distinction:** Humans shown with solid colored lines, bots with dotted gray lines
- **Event Markers:** Kill (red), Death (purple), Loot (gold), Storm (purple X)
- **Filtering:** Filter by date, map, and match
- **Timeline Playback:** Play/pause with speed control (1x, 2x, 5x)
- **Heatmaps:** Kill zones, death zones, traffic density

## Project Structure

```
/
├── player_data/          # Original parquet data
│   ├── February_11/
│   └── February_14/
├── output/               # Processed JSON files
│   ├── index.json        # Match index
│   └── February_14/      # Match data by date
├── frontend/             # React application
│   ├── src/
│   │   ├── components/   # MapViewer, FilterPanel, etc.
│   │   ├── App.jsx       # Main app
│   │   └── App.css       # Styles
│   └── public/
│       ├── output/       # Match JSON files
│       └── minimaps/     # Map images
├── process_data.py       # Data pipeline (parquet → JSON)
├── build_index.py        # Build match index
├── ARCHITECTURE.md       # Architecture docs
└── INSIGHTS.md           # Game insights
```

## Environment Variables

None required. All data is preprocessed and served statically.

## Deployment

The built files in `frontend/dist/` can be deployed to any static hosting:

```bash
# Deploy to Vercel
cd frontend
vercel deploy --prod
```

## Data Notes

- Timestamps are normalized to match-relative milliseconds
- Position events are downsampled to 2s intervals
- Bot detection uses UUID format (human) vs numeric (bot)
