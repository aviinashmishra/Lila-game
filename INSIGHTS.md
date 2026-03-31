# Insights - LILA BLACK Player Behavior Analysis

## Insight 1: Bots Dominate Match Population

**What caught my eye:**
In the dataset of 797 matches with 1,243 players, bots make up 37% (461 bots) of all players. Looking at multi-player matches, the ratio is often 1 human to 14 bots (15 total).

**Evidence:**
```
Total players: 1,243
Humans: 782 (63%)
Bots: 461 (37%)

In multi-player matches (53 total):
- Maximum 16 players (1 human + 15 bots)
- Typical ratio: 1 human : 14 bots
```

**Actionable:**
- **Metrics affected:** Player satisfaction, engagement time
- **Actions:**
  - Consider increasing human player capacity per match to improve matchmaking
  - Bot ratio adjustment could reduce "empty" feeling in matches
- **Why Level Designers care:** With so many bots, the map pacing is tuned for bot behavior. Human-only moments (like extraction) may feel孤独 (lonely) if few humans are present.

---

## Insight 2: Loot Events Overwhelmingly Common

**What caught my eye:**
Loot events dominate the dataset with 12,885 occurrences, far outnumbering any other event type. This represents ~73% of all recorded events.

**Evidence:**
```
Loot: 12,885 events (73%)
BotKill: 2,415 events (14%)
Position: 799 events (5%)
BotKilled: 700 events (4%)
BotPosition: 444 events (3%)
KilledByStorm: 39 events (0.2%)
Kill: 3 events
Killed: 3 events
```

**Actionable:**
- **Metrics affected:** Game pace, extraction timing
- **Actions:**
  - Loot density is very high - may want to review if this slows matches too much
  - Consider loot despawn timers to reduce clutter
- **Why Level Designers care:** High loot density means players spend significant time looting. If matches feel too slow, loot spots may need reduction in high-traffic areas.

---

## Insight 3: Storm Deaths Cluster in Specific Zones

**What caught my eye:**
KilledByStorm events (39 total) show patterns in specific map regions. Looking at coordinates, storm deaths happen consistently in map corners/edges.

**Evidence:**
```
KilledByStorm: 39 events across all matches

Sample storm death coordinates (AmbroseValley):
- Player at px=890, py=890 (map corner)
- Player at px=100, py=950 (edge)
- Pattern: Players dying at map boundaries as storm closes
```

**Actionable:**
- **Metrics affected:** Storm survival rate, match duration
- **Actions:**
  - Add more extraction points at map edges
  - Consider safe zones near current extraction points
  - Storm speed may be too fast for edge players
- **Why Level Designers care:** Storm deaths at edges suggest:
  - Either players are too slow to move
  - Or not enough incentive to leave edge areas
  - Should review edge region loot value vs. risk

---

## Insight 4: AmbroseValley is Most Played Map

**What caught my eye:**
Ambrose Valley accounts for 71% of all matches (567/797), making it the primary map by far.

**Evidence:**
```
Map distribution:
AmbroseValley: 567 matches (71%)
Lockdown: 171 matches (21%)
GrandRift: 59 matches (7%)
```

**Actionable:**
- **Metrics affected:** Map variety, player retention
- **Actions:**
  - Focus balance efforts on AmbroseValley
  - Consider why GrandRift is underplayed - is it too large/small?
- **Why Level Designers care:** Most development time should go into AmbroseValley improvements since majority of player experience is there.
