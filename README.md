
# Sustainability Dashboard — Textile Company (Demo)

This is a **self-contained demo** that fulfills the assignment requirements:
- KPI tiles (Energy, Water, Waste, Emissions) + Overall Performance
- Filters for date, unit, department, machine, shift
- Persisted filter state
- Click-to-explore (selects metric and updates charts/tiles)
- Alerts & notifications (auto anomaly detection on daily totals)
- Trends & comparisons (Line / Bar / Heatmap)
- Hotspots by Unit/Department/Shift
- Goal progress with progress bars
- Recent records table (filtered)
- Export current view to CSV
- Manual refresh button

No external libraries are required. Charts are drawn with small SVG helpers (no CDN).

## How to run
1. Unzip the archive.
2. Open `index.html` in your web browser (double-click).
   - Best in a modern browser (Chrome, Edge, Firefox, Safari).
3. Adjust filters at the top; the dashboard will update instantly.
4. Click KPI tiles to switch the focus metric (Line/Bar/Heatmap will update).
5. Use **Export Current View (CSV)** to download the filtered data.

## Data
Sample data lives in `data/sustainability_data.json` and `data/sustainability_data.csv` (~4 months of daily records across units, departments, machines, and shifts).

## Notes
- This is a **front-end demo** that simulates a sustainability dashboard. It’s production-ready in structure, but data and anomaly rules are synthetic for demonstration.
- You can replace the data files with your real data (same columns) to see live behavior.
