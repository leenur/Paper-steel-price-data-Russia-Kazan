# Analysis of Steel Price Data in Kazan, Russia

This repository contains data and research code for analyzing steel prices in Kazan, Russia, as presented in the paper **"Isaev, Gainetdinov - Izv. KGASU"**.

## Project Overview
The research focuses on two main areas:
1.  **Time Series Analysis:** Monitoring the fluctuation of steel prices (reinforcement, beams, channels, etc.) over time.
2.  **Geometric Parameter Correlation:** Using 3D surface fitting to analyze how geometric properties (width, thickness, section area) of various steel profiles correlate with their market price.

## Repository Structure

### Notebooks (.ipynb)
- `steel_price_time_series_paper.ipynb`: Processes temporal price data and generates time series visualizations for different steel profiles.
- `graph3d_sortament_paper.ipynb`: Performs 3D visualization and surface fitting (regression analysis) for steel assortment parameters.
- `Optim_cage_paper.ipynb`: Contains optimization logic related to structural steel cages and pricing.

### Data Files (.xlsx)
The Excel files provide the structural parameters and pricing for various steel profiles:
- **Profiles:** `DVB.xlsx` (I-beams), `DVK.xlsx` (Columns), `DVSH.xlsx` (Wide-flange beams), `ANG_S.xlsx` (Angles), `GSP_KV.xlsx` (Square tubes), `GSP_PR.xlsx` (Rectangular tubes), `SHV_P.xlsx` (Channels).
- **Price Lists:** Files like `plate_245_price.xlsx`, `plate_345_price.xlsx`, and others containing specific steel grades (C245, C345) and their costs.
- **Aggregated Data:** `time_series_data.xlsx` contains the consolidated time series information.

## How to use this repository for LLM / Research Checks
- **Data Access:** All profile data is stored in `.xlsx` format. Use `pandas.read_excel()` to load them.
- **Code Execution:** The notebooks are configured to run in a Python environment with `pandas`, `matplotlib`, `scikit-learn`, and `plotly`.
- **Finding Verification:** 
    - To check price trends, run `steel_price_time_series_paper.ipynb`.
    - To verify the relationship between profile geometry and price, refer to `graph3d_sortament_paper.ipynb`.

## Authors
- Isaev
- Gainetdinov

*Based on findings from the paper published in Izv. KGASU.*
