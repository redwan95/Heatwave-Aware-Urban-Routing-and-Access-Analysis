# Heatwave-Aware-Urban-Routing-and-Access-Analysis
Integrating Extreme Heat, OpenStreetMap, and Climate Data for Urban Mobility Planning (Houston, TX)
This project demonstrates a fully reproducible, Python-based workflow to analyze how extreme heatwaves affect urban mobility, evacuation access, and route choice. Using open climate data and OpenStreetMap street networks, the script quantifies multi-day heatwave intensity and models “heat-aware” routing scenarios that avoid the hottest streets for both driving and walking. The analysis is designed to support urban resilience planning, heat-risk mitigation, evacuation strategy development, and public-health–informed transportation analysis.

⚙️ What the Code Does (High-Level Workflow)

> Downloads driving and walking street networks for Houston using OSMnx
> Builds a citywide spatial grid and retrieves hourly temperature & humidity from Open-Meteo
> Computes Heat Index (°F) using the NWS Rothfusz regression
> Identifies heatwave days using an adaptive, percentile-based threshold
> Calculates multi-day heatwave metrics (duration, intensity, events)
> Interpolates peak-day heat exposure to street network nodes
> Implements scenario routing:
> Baseline (fastest travel time)
> Heat-aware routing (penalizes hotter streets)
> Compares travel time impacts for drive vs walk modes
> Generates maps, charts, and CSV outputs for analysis and reporting

📊 Main Outputs (Saved Automatically)

All outputs are saved to the project folder:

CSV Files
> heatwave_duration_metrics.csv
→ Heatwave duration, longest streak, number of events
> grid_dailymax_heatindex.csv
→ Daily max Heat Index per grid cell
> scenario_routes_comparison.csv
→ Baseline vs heat-aware route travel times (drive & walk)

Maps (PNG)
> Baseline vs heat-aware routes (drive & walk)
> Peak-day Heat Index interpolated to street nodes
> Charts (PNG)
> Daily citywide Heat Index with heatwave threshold
> Extra travel time caused by heat-aware routing

Spatial Data
houston_poi_proxies.geojson
→ Cooling center proxies (libraries, shelters, civic buildings)

🔑 Key Variables for Walkthrough / Review Sessions
Variable	Purpose
PLACE	Study area (Houston, Texas, USA)
START_DATE, END_DATE	Heatwave analysis window
GRID_NX, GRID_NY	Weather grid resolution
HEATWAVE_PERCENTILE	Adaptive heatwave threshold
ALPHA_HEAT_PENALTY	Strength of heat avoidance in routing
N_ROUTE_PAIRS	Number of origin–destination pairs
PEAK_DAY	Hottest day used for routing scenarios

📊 Outputs (Auto-Saved)
CSV Files

heatwave_duration_metrics.csv
→ Total heatwave days, longest streak, number of events

grid_dailymax_heatindex.csv
→ Daily max Heat Index for each grid cell

scenario_routes_comparison.csv
→ Baseline vs heat-aware travel times (drive & walk)

Maps (PNG)

> Baseline vs heat-aware routes (drive & walk)
> Peak-day Heat Index interpolated to street nodes

Charts (PNG)

> Daily citywide Heat Index with heatwave threshold
> Additional travel time caused by heat-aware routing

Spatial Data

houston_poi_proxies.geojson
→ Cooling-resource proxies (libraries, shelters, civic buildings)

How to Run

> Open Google Colab
> Paste the script into a single notebook cell
> Run the cell (dependencies install automatically)

Outputs are saved to: /content/houston_heatwave_outputs/
