# SkyMart Payment Monitor

A self-contained, real-time-style payment monitoring dashboard for SkyMart's Southeast Asia operations. Built as a single HTML file with no backend or build step required.

---

## Setup & Run

1. Download or clone the repository.
2. Open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge).
3. No server, no dependencies, no installation. The file is fully self-contained.

The dashboard loads with 24 hours of pre-scripted transaction data already rendered. All interactions — filters, tooltips, table sorting — work offline.

---

## Key Design Decisions

### Heatmap for processor × country
The heatmap answers one question instantly: *which combination of processor and geography is failing?* A table of numbers would require the operator to read and compare 25 cells mentally. A color grid makes the outlier visible in under a second — the eye goes straight to the red. The 24h average is shown as the primary number, but the cell color reflects the worst recorded hourly rate so that a short, severe outage is not hidden behind an otherwise healthy day.

### Time series for trends
Two very different failure modes are present in this dataset: a sudden vertical drop (GlobalPay) and a slow diagonal slope (AsiaBridge). A heatmap collapses time and cannot show either of those shapes. A line chart over 24 hours makes both patterns unambiguous — the spike and the slope are immediately readable without explanation. The two dashed reference lines (75% amber, 60% red) give the operator fixed anchors so they do not have to memorise thresholds.

### Alerts at the top
Operators opening a monitoring dashboard during an incident are not browsing — they are looking for the answer to *"is something broken right now?"* Placing the alert panel directly below the header means the answer is visible without scrolling, regardless of screen size. Alerts are sorted by severity so the most critical issue is always on the first line. If everything is healthy, the panel shows a single green confirmation line rather than disappearing, which avoids the ambiguity of a blank panel.

### Dark theme
Payment operations centres run around the clock. Dark interfaces reduce eye strain during night shifts and also provide better perceptual contrast for the red/amber/green color system used throughout the dashboard — saturated colors on a dark background are significantly easier to distinguish under fatigue than the same colors on white. The palette was modelled after Grafana, which is the de-facto standard in infrastructure monitoring, making the visual language already familiar to most ops teams.

---

## How to Use the Dashboard

### Step 1 — Read the alert panel first
The two lines immediately below the header are your starting point. Each alert identifies the processor, the severity (CRITICAL or WARNING), and the time window affected. In a real incident this is the information you would read aloud to your team in the first thirty seconds.

### Step 2 — Find the failure in the time series
Look at the right-hand chart. Each processor is a colored line. Find the line that matches the alerted processor and follow it across the 24-hour axis. A sudden vertical drop indicates a hard outage. A steady diagonal slope indicates gradual degradation. Hover over any point to see the exact auth rate and transaction volume for that hour.

### Step 3 — Check geographic spread in the heatmap
Look at the left-hand heatmap. Find the row for the affected processor. If all five country cells in that row are red, the failure is global across your Southeast Asia footprint. If only one or two cells are red, the issue may be regional — a local payment rail or a country-specific acquirer connection. This distinction determines whether you escalate to the processor globally or contact the regional team first.

### Step 4 — Use filters to isolate the signal
The three dropdowns at the top allow you to filter by Processor, Country, and Payment Method. All four visualisations update simultaneously.

- **Filter by processor** — isolates one line in the chart, one row in the heatmap, and one row in the table. Useful when you want to brief a processor's technical team on exactly what their numbers look like.
- **Filter by country** — shows only transactions originating from that market. Use this when a regional partner reports an issue and you need to confirm whether it is limited to their geography.
- **Filter by payment method** — narrows down to a specific instrument (e.g. GrabPay, Bank Transfer). If the failure only appears on one method, the root cause is likely at the instrument level, not the processor level.

Use the **Reset** button to return to the full unfiltered view.

### Step 5 — Verify in the summary table
The Processor Summary table at the bottom ranks processors from worst to best by their peak issue rate (not the 24h average). The **Peak Issue** column shows the single worst hourly rate recorded and the hour it occurred. The **Status** badge reflects that worst-case rate, not the average — a processor that was healthy for 22 hours but critical for 2 is correctly labelled CRITICAL, not OK.

### Heatmap color reference

| Color | Threshold | Meaning |
|-------|-----------|---------|
| Green | Auth rate > 75% | Operating normally |
| Amber | Auth rate 60–75% | Degraded — monitor closely |
| Red | Auth rate < 60% | Critical — escalate immediately |

---

## The Two Problem Scenarios

### Scenario 1 — GlobalPay sudden outage

**Where to find it:**
- **Alert panel:** First line, red CRITICAL badge. The time window 14:00–16:00 is shown explicitly.
- **Time series chart:** The red GlobalPay line drops sharply at hour 14 to 45%, bottoms out at 11% at hour 15, begins a partial recovery at hour 16 (20%), and stabilises at 70% from hour 17 onward. The shaded red region on the chart marks the outage window.
- **Heatmap:** The GlobalPay row shows red cells across all five countries, with "Min: 11%" displayed as the sub-label. This confirms the outage was not geographic — it affected the entire processor.
- **Summary table:** GlobalPay appears in the top row (worst first) with a CRITICAL badge and a Peak Issue of 11% at 15:00.

**What this simulates:** A payment processor experiencing a complete authentication service failure during peak afternoon trading hours, with a partial and incomplete recovery. The 70% post-recovery rate (below the 75% green threshold) means the processor is still not fully healthy by end of day.

---

### Scenario 2 — AsiaBridge gradual degradation

**Where to find it:**
- **Alert panel:** Second line, CRITICAL badge. The alert reads *"gradual degradation since 00:00"* to distinguish this pattern from the sudden outage above.
- **Time series chart:** The amber AsiaBridge line begins at 75% and slopes downward continuously across all 24 hours, crossing the 75% amber threshold almost immediately, crossing the 60% red threshold around hour 8, and reaching 28% by hour 23. This is the classic signature of a slow infrastructure failure — a memory leak, a connection pool exhausting, or a downstream database degrading.
- **Heatmap:** The AsiaBridge row shows red cells with low average rates across all countries, reflecting that the degradation was not geographically isolated.
- **Summary table:** AsiaBridge appears alongside GlobalPay in the critical section with a Peak Issue of 28% at hour 23.

**What this simulates:** A processor experiencing a slow, progressive failure over a full business day — the kind of incident that is easy to miss until it becomes severe because no single hour shows a dramatic change. This is exactly the scenario that motivated building the trend chart: the 24h average alone (around 50%) understates how bad the situation is at the end of the day.

---

## What I Would Improve With More Time

### 1. Live data feed via WebSocket
The current dashboard regenerates a static 24-hour dataset on page load. In production, it should connect to a WebSocket endpoint that pushes new transaction batches every 30 seconds. The time series would scroll forward in real time and the alert panel would update automatically. The architecture is already correct for this — `applyFilters()` is the single function that drives all four visualisations, so wiring it to a live data callback is a one-step integration.

### 2. Per-cell hourly drill-down in the heatmap
Clicking a heatmap cell currently does nothing. A natural extension would be to open a small overlay panel showing the hourly breakdown for that specific processor × country combination — a miniature time series for just that cell. This would let an operator confirm whether a country's red cell reflects a consistent all-day problem or a single bad hour, without needing to re-filter the whole dashboard.

### 3. Alert acknowledgement and annotation
Ops teams need to record when an alert was seen, who is investigating, and what the current hypothesis is. Adding a one-click "Acknowledge" button on each alert — which stamps a timestamp and a free-text note and changes the badge from blinking to static — would turn the dashboard from a read-only display into a lightweight incident coordination tool. This requires no backend: notes could be persisted to `localStorage` for single-operator use.

### 4. Configurable thresholds per processor
The 75% and 60% thresholds are currently hardcoded. Different processors have different baseline performance characteristics — a 72% auth rate might be normal for Bank Transfer but alarming for Visa. A settings panel where ops managers can define per-processor, per-method SLA thresholds would eliminate false alerts and make the severity classification genuinely meaningful rather than based on a single global rule.
