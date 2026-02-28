# Query

The Query panel searches PostgreSQL databases for specific CAN bus events and lets you ingest the results into other apps for visualisation.

## Overview

Query connects to a PostgreSQL database containing historical CAN frames and runs analytical queries to find events like byte value changes, payload transitions, and mirror frame mismatches. Results can be ingested back into the session system, allowing the Decoder and Graph apps to visualise the surrounding frames.

## Getting Started

1. **Connect to a Database** — Select a PostgreSQL profile from the IO dropdown in the top bar
2. **Load a Catalog** (optional) — Select a TOML catalog to enable signal-aware frame selection
3. **Configure a Query** — Choose a query type and set parameters on the Query tab
4. **Add to Queue** — Click "Add to Queue" to submit the query
5. **View Results** — Switch to the Results tab when the query completes
6. **Ingest** — Click "Ingest" on any result row to load surrounding frames into other apps

## Query Types

| Type | Description |
|------|-------------|
| Byte Changes | Find when a specific byte in a frame changed value |
| Frame Changes | Find when any byte in a frame's payload changed |
| Mirror Validation | Find timestamps where mirror frames don't match their source |

## Interface Elements

### Query Tab

Configure and submit queries:

| Control | Description |
|---------|-------------|
| Query type | Select the analysis type from the dropdown |
| Frame ID | Pick from catalog or enter manually (hex/decimal) |
| Byte index | Select signal from catalog (auto-calculates byte position) or enter manually |
| Mirror frame | For mirror validation — auto-resolves source frame via catalog `mirrorOf` metadata |
| Extended ID | Filter by standard (11-bit) or extended (29-bit) frame IDs |
| Tolerance | Time window for matching mirror/source frame pairs (milliseconds) |
| Time bounds | Optional start/end timestamps — leave blank to search entire history |
| Context window | How much data to load when ingesting a result (presets: ±1s, ±5s, ±30s, ±1m) |
| Result limit | Maximum rows returned (100–100,000) |
| SQL preview | Read-only view of the generated PostgreSQL query |

### Queue Tab

Track submitted queries:
- Each query shows its status: pending, running, completed, or error
- Completed queries display result count and execution time
- Click a query to view its results
- Delete queries individually (cancels if still running)
- Queries execute sequentially — one at a time

### Results Tab

Browse and act on query results:

| Query Type | Result Row Contents |
|------------|---------------------|
| Byte Changes | Timestamp, old value → new value |
| Frame Changes | Timestamp, changed byte indices |
| Mirror Validation | Mirror timestamp, Δ time delta, payload comparison with mismatches highlighted |

**Actions:**
- **Ingest** — Click on any result row to load frames around that timestamp (using the configured context window) into the session system
- **Ingest All** — Load the entire results time range at once
- **Bookmark** — Save the results time range with a name for future queries

Results are paginated (100, 500, 1,000, or all rows per page).

### Stats Tab

Monitor database activity:
- **Running Queries** — PID, user, duration (colour-coded), query text, and cancel button
- **Active Sessions** — PID, user, application, state, client IP, and terminate button
- Auto-refresh interval: manual, 5s, 10s, or 30s

Shows activity from all WireTAP instances connected to the same database.

## Bookmarks

Save discovered time ranges for reuse:

1. Run a query and view results
2. Click the **Bookmark** button in the results toolbar
3. Enter a name — start/end times are pre-filled from the results
4. Saved bookmarks appear in the Time Bounds dropdown for future queries

Bookmarks are stored per IO profile in the settings database.

## Database Requirements

The Query app expects a PostgreSQL table with the following schema:

| Column | Type | Description |
|--------|------|-------------|
| `id` | integer | CAN frame ID (11-bit or 29-bit) |
| `extended` | boolean | True for extended frames |
| `ts` | timestamptz | Frame reception timestamp |
| `data_bytes` | bytea | Frame payload (0–64 bytes) |

A helper function `get_byte_safe(bytea, int)` is used for safe byte extraction.

## Catalog Integration

Loading a catalog enables:
- **Signal-aware frame selection** — Pick frames and signals from a dropdown instead of entering IDs manually
- **Automatic byte index** — Selecting a signal auto-calculates `byteIndex = floor(startBit / 8)`
- **Mirror frame resolution** — Catalog `mirrorOf` metadata auto-populates source frame ID for mirror validation queries

## Tips

- Use the SQL preview to understand exactly what query will run before submitting
- Start with narrow time bounds and increase if no results are found
- Set a small context window (±1s) for precise event inspection, or larger (±1m) for broader context
- Use the Stats tab to monitor long-running queries and cancel if needed
- Bookmark important time ranges during investigation for quick reference later
- Mirror validation is useful for verifying redundant CAN bus architectures

## See Also

- [Discovery](Discovery) — Capture raw frames
- [Decoder](Decoder) — Decode signals in tabular form
- [Graph](Graph) — Visualise signals as charts
- [Settings](Settings) — Configure PostgreSQL profiles
