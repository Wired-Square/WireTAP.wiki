# Sessions

The Session Manager provides real-time visualisation and control of all active IO sessions across WireTAP.

## Overview

The Session Manager displays a node graph showing how data flows from sources through sessions to listening apps. It provides controls for starting, stopping, and reconfiguring sessions, managing listeners, and monitoring session events through a detailed log.

## Interface

### Visual Tab

A node graph with three columns showing the data flow:

| Column | Node Type | Colour | Description |
|--------|-----------|--------|-------------|
| Left | Source | Purple | IO profiles feeding data (e.g., GVRET, CSV, MQTT) |
| Centre | Session | Cyan | Active sessions processing frames |
| Right | Listener | Green | Apps connected to sessions (Decoder, Graph, etc.) |

Edges connect sources to sessions and sessions to listeners. Animated edges indicate active streaming. Interface labels on edges show bus mappings (e.g., `bus0 → bus1`).

**Interactions:**
- Click a node to view its details in the right panel
- Click the canvas background to deselect
- Drag to pan, scroll to zoom
- Use the minimap for navigation

### Detail Panel

Clicking a node reveals details and actions in the right panel:

**Session Details:**

| Field | Description |
|-------|-------------|
| Session ID | Full identifier |
| State | Running, Stopped, Paused, or Error (colour-coded) |
| Device Type | e.g., `multi_source`, `gvret_tcp` |
| Listener Count | Number of connected apps |
| Buffer Info | Frame count (if buffered) |
| Capabilities | Badges for transmit, pause, time-range, realtime |

**Session Actions:**

| Action | Description |
|--------|-------------|
| Start | Begin streaming (disabled if already running) |
| Stop | Halt streaming |
| Pause | Suspend streaming (if supported) |
| Resume | Continue from paused state |
| Add Source | Add another profile to a multi-source session |
| Destroy | Terminate the session entirely |

**Source Details:** Profile name, ID, and device type. Sources can be removed from multi-source sessions (when more than one source is present).

**Listener Details:** Listener ID, session ID, active/inactive status, and registration time. Listeners can be evicted from their session.

### Log Tab

A searchable, filterable event log for debugging and monitoring:

**Event Categories:**

| Category | Events |
|----------|--------|
| Lifecycle | Session created, joined, left, destroyed |
| Stream | State change, stream ended, stream complete, error, speed changed, mode change |
| Status | Reconfigured, stats, buffer orphaned, buffer created, device connected, device probe |

**Log Controls:**

| Control | Description |
|---------|-------------|
| Event type filter | Toggle visibility by event category |
| Session filter | Show events for a specific session only |
| Search | Filter entries by text across all fields |
| Profile column | Toggle profile name visibility |
| Auto-scroll | Keep the latest entries in view |
| Copy | Copy filtered entries to clipboard |
| Clear | Remove all log entries |

Each log entry shows timestamp (HH:MM:SS.mmm), event type with colour badge, session ID, and details. Entries are deduplicated within 100ms and capped at 500.

### Top Bar

| Element | Description |
|---------|-------------|
| Active count | Badge showing number of active sessions |
| Auto-refresh | Toggle automatic refresh (2-second interval, on by default) |
| Refresh | Manual refresh button |

## Session Lifecycle

Sessions follow this state flow:

1. **Created** — An app requests a source profile via the IO session system
2. **Running** — Data is streaming from the source to all listeners
3. **Paused** — Streaming temporarily suspended (if the device supports it)
4. **Stopped** — Streaming halted, buffer finalised
5. **Destroyed** — Session terminated, all listeners disconnected

The Rust backend automatically destroys a session when its last listener disconnects.

## Multi-Source Sessions

The Session Manager is the primary interface for multi-source session control:

- View all profiles feeding a session as separate source nodes
- Add sources dynamically via the "Add Source" button
- Remove individual sources (when more than one is present)
- Interface labels show bus-to-bus mappings on edges

## App Icons

Each listener node displays an icon identifying the connected app:

| App | Icon |
|-----|------|
| Discovery | Search |
| Decoder | Activity |
| Graph | Line chart |
| Transmit | Send |
| Catalog Editor | File |
| Calculator | Calculator |
| Query | Database |
| Settings | Gear |

## Tips

- Use the Visual tab to understand which apps share a session — apps on the same session receive the same frames
- Check the Log tab to diagnose connection issues or unexpected session behaviour
- Enable auto-refresh to monitor sessions during live capture
- Use "Destroy" to clean up stuck sessions that aren't responding to stop commands
- The Log tab's search and filter tools are useful for tracing specific session events during debugging

## See Also

- [Discovery](Discovery) — Capture raw frames
- [Decoder](Decoder) — Decode signals using catalogs
- [Graph](Graph) — Visualise signals as charts
- [Settings](Settings) — Configure IO profiles
