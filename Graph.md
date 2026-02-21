# Graph

The Graph panel visualises decoded CAN signals as interactive charts, gauges, and live value lists.

## Overview

Graph loads a signal catalog and decodes incoming frames in real time, plotting signal values over time. It supports multiple panel types arranged in a draggable grid layout, with tools for zooming, measuring, and exporting data. Panels and layouts persist across sessions.

## Panel Types

| Type | Purpose |
|------|---------|
| Line Chart | Time-series plot with zoom, pan, measurements, and statistics |
| Gauge | Radial dial showing current signal values |
| List | Live table of latest signal values |

Create panels using the **Add Panel** dropdown in the top bar. Each panel can display multiple signals simultaneously.

## Getting Started

1. **Load a Catalog** — Select a catalog from the dropdown in the top bar
2. **Add a Panel** — Choose Line Chart, Gauge, or List from the Add Panel menu
3. **Add Signals** — Click the **+** button on a panel to open the signal picker
4. **Start Streaming** — Select a source profile and begin capture
5. **Interact** — Zoom, pan, measure, and export as needed

## Line Chart Features

### Zoom and Pan

| Interaction | Action |
|-------------|--------|
| Click-drag a region | Zoom into the selected time range |
| Scroll wheel | Zoom in/out centred on the cursor position |
| Shift + left-click drag | Pan the X-axis |
| Middle-click drag | Pan the X-axis |
| Reset button (header) | Return to full data range |

Zoom and pan work together — zoom into a region, then pan to scroll through it.

### Follow Mode

During live capture, follow mode automatically scrolls the chart to show the latest data as it arrives. Follow mode is enabled by default.

- Any manual zoom or pan interaction disables follow mode
- Click the follow mode toggle in the panel header to re-enable it
- Follow mode state persists per panel

### Measurement Cursors

Click twice on a chart to place two measurement cursors. An overlay appears showing:

| Field | Description |
|-------|-------------|
| C1 / C2 | Timestamps of each cursor |
| Δt | Time difference between cursors |
| Per-signal values | Signal value at each cursor position with delta |

- Click a third time to clear both cursors
- Double-click anywhere to clear cursors
- Drag-zoom does not place cursors (small movements are ignored)

### Statistics Overlay

Toggle the statistics overlay using the bar chart icon in the panel header. When enabled, the overlay displays min, average, and max values for each signal in the top-right corner of the chart.

Statistics are computed from all data in the current buffer and reset when data is cleared.

### Dual Y-Axes

When a panel contains two or more signals, each signal can be assigned to the left or right Y-axis:

1. Open **Panel Settings** (gear icon)
2. Use the **L** / **R** toggle next to each signal
3. Signals on different axes scale independently

The right Y-axis only appears when at least one signal is assigned to it.

## Panel Configuration

Open Panel Settings (gear icon) to configure:

| Setting | Description |
|---------|-------------|
| Title | Panel display name |
| Signal colour | Colour picker per signal (line chart and gauge) |
| Display name | Override the catalog signal name |
| Signal order | Drag to reorder signals |
| Y-axis (L/R) | Assign signals to left or right axis (line chart, 2+ signals) |
| Min / Max | Value range (gauge only) |
| Replace signal | Swap a signal source without removing it |

## CSV Export

Click the download button in the panel header to export data as CSV.

**Format:**
- First column: ISO-8601 timestamps (e.g. `2026-02-21T10:30:45.123Z`)
- Subsequent columns: `Signal Name (unit)`
- Signals with different update rates produce sparse rows — missing values are left empty

A native save dialog opens with a default filename based on the panel title.

## Buffer Size

Configure the per-signal buffer size in **Settings → General**. The buffer determines how many data points are retained per signal.

| Size | Use Case |
|------|----------|
| 1,000 | Low memory, short-term monitoring |
| 10,000 | Default — suitable for most sessions |
| 100,000 | Long captures with full history |

When the buffer is full, the oldest data is overwritten. Changing the buffer size takes effect for new data.

## Layout Management

Panels are arranged in a 12-column draggable grid. Drag panel headers to reposition, drag edges to resize.

**Save and restore layouts:**
1. Click the layout dropdown in the top bar
2. **Save** — Name and save the current panel arrangement
3. **Load** — Restore a previously saved layout
4. **Delete** — Remove a saved layout

Panel configurations (signals, colours, axes, follow mode, stats) are included in saved layouts.

## Panel Header

The panel header serves as both a drag handle and a toolbar. The icon bar expands on hover and includes:

| Button | Action |
|--------|--------|
| + | Add signal to panel |
| Follow mode | Toggle auto-scroll (line chart) |
| Stats | Toggle min/avg/max overlay (line chart) |
| Reset zoom | Return to full data range (line chart) |
| Export | Download panel data as CSV |
| Gear | Open panel settings |
| Clone | Duplicate the panel |
| × | Remove the panel |

## Tips

- Use follow mode during live capture, then disable it to inspect specific events
- Place measurement cursors around an event to see exact signal deltas
- Assign correlated signals to the same panel with dual Y-axes for comparison
- Export to CSV for offline analysis in spreadsheets or other tools
- Save layouts for different analysis scenarios (e.g. "Engine Signals", "Braking Events")
- Increase the buffer size before long captures to retain full history

## See Also

- [Discovery](Discovery) — Capture raw frames
- [Decoder](Decoder) — Decode signals in tabular form
- [Catalog Editor](Catalog-Editor) — Create and edit signal catalogs
- [Settings](Settings) — Configure buffer size and IO profiles
