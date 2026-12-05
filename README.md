# EcoProd — Environment Quality & Production Analysis

A Streamlit-based academic project that explores how environmental conditions and operational factors relate to industrial production.

## Features
- Upload your own CSV or use the included sample dataset
- Clean and validate production data
- KPI summary and date filtering
- Interactive time-series and scatter plots
- Correlation heatmap and automatic observations
- Exploratory Random Forest production estimate
- Filtered CSV download

## Run locally
1. Install Python 3.9 or newer.
2. Extract this ZIP and open a terminal in the project folder.
3. Create and activate a virtual environment (recommended).
4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Start the app:

   ```bash
   streamlit run app.py
   ```

The app opens in your browser, usually at `http://localhost:8501`.

## CSV format
`Production_Units` is required. Recommended optional columns:

- `Date` — date or month
- `Region` — location/industrial region
- `Air_Quality_Index`
- `PM2_5`
- `Water_Quality_Index`
- `Temperature_C`
- `Rainfall_mm`
- `Energy_Consumption_kWh`

Column names are normalized by replacing spaces with underscores. Numeric fields should contain numbers (commas are accepted).

## Project overview
**Problem:** Industrial production decisions are often made without examining environmental quality alongside operational performance.

**Proposed solution:** EcoProd brings environmental indicators and production records into one dashboard. It helps users explore patterns, identify correlations, and test an exploratory prediction model.

**Expected users:** Students, researchers, environmental analysts, and production managers.

**Limitations:** The included data is synthetic sample data for demonstration. Replace it with verified real-world or institutional data before drawing conclusions. Correlation and model predictions do not establish causation.
