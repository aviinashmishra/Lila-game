# Architecture

## Tech Stack
- Frontend: React + Vite, Leaflet.js
- Data: Python (PyArrow), pre-processed JSON
- Deploy: Static files (Vercel-ready)

**Why:**
- Leaflet: Industry standard for map visualizations, built-in heatmap support
- Pre-processed JSON: Level Designers need fast UX, not query flexibility
- Simple static deploy: Zero-config, global CDN for fast loads

## Data Flow
1. Parquet files → Python script (`process_data.py`)
2. Decode events, add pixel coords, group by match
3. Export JSON (1 file per match)
4. Frontend fetches JSON on demand
5. Leaflet renders paths + markers

## Coordinate Mapping
World (x, z) → Pixel (px, py):
```
u = (x - origin_x) / scale
v = (z - origin_z) / scale
px = u * 1024
py = (1 - v) * 1024  # Y-flip for image coords
```

**Map Configs:**
| Map | Scale | Origin X | Origin Z |
|-----|-------|----------|----------|
| AmbroseValley | 900 | -370 | -473 |
| GrandRift | 581 | -290 | -290 |
| Lockdown | 1000 | -500 | -500 |

**Validation:** Verified against README example (x=-301.45, z=-355.55 → px=78, py=890)

## Data Processing Assumptions

### Timestamps
- Stored as datetime objects representing **time within match** (not epoch-based)
- Format: `1970-01-21 11:52:36.501000` (arbitrary date, time is what matters)
- Convert to milliseconds from midnight: `(hour*3600 + minute*60 + second)*1000 + microsecond//1000`
- Each file represents a single player's events within one match

### Bot Detection
- **Primary method:** Check if `user_id` is UUID format (contains `-` and length > 10)
- Human: `f4e072fa-b7af-4761-b567-1d95b7ad0108`
- Bot: `1440`, `382`

### Event Sampling
- Position events sampled every ~30ms in raw data
- **Downsampled to every 2000ms** to reduce JSON size while maintaining smooth path visualization

### Match Grouping
- Files grouped by `match_id` from parquet metadata
- Each match can have multiple players (humans + bots)
- Example: 1 human + 14 bots = 15 files for one match

## Event Types
| Type | Category | Marker |
|------|----------|--------|
| Position | Movement | Path only |
| BotPosition | Movement | Dotted path |
| Kill | Combat | Red dot |
| BotKill | Combat | Red dot |
| Killed | Combat | Purple dot |
| BotKilled | Combat | Purple dot |
| KilledByStorm | Environment | Purple X |
| Loot | Item | Gold dot |

## Known Data Issues
1. **Short match durations:** Raw timestamps span only ~300-800ms per player (not real game time)
2. **Single file per match in output:** This is a grouping bug - each match should have all players
3. **Position sampling:** Downsampled to 2s intervals (may miss detail)

## Tradeoffs
| Decision | Chose | Over | Why |
|----------|-------|------|-----|
| Data format | Pre-processed JSON | Client-side parquet | Faster UX, simpler deploy |
| Map library | Leaflet | Canvas/WebGL | Standard tool, plugin ecosystem |
| Heatmap method | Density gradient | Grid counts | More intuitive for designers |
