# Miami-ML — Miami-Dade Permit Reconnaissance

Exploratory notebook that pulls building-permit data from the Miami-Dade Open
Data Hub, geocodes the addresses, and builds spatial heatmaps of construction
spend.

## What's in here

- `notebooks/miami_recon_v1.ipynb` — end-to-end pipeline:
  1. Paginate Miami-Dade FeatureServer (~140k permits, last 3 years)
  2. Geocode addresses via US Census batch geocoder (parallelized, cached)
  3. Filter outliers (top 1% / bottom 5% of `EstimatedValue`)
  4. KNN-impute missing prices using the median of the 10 nearest priced properties (haversine distance)
  5. Stratified KNN variant — neighbors must share `ApplicationTypeDescription`
  6. Plotly density heatmaps
- `data/geocode_census.csv` — cached geocoding results so reruns skip the slow part
- `requirements.txt` — Python dependencies

## Setup

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter lab
```

## Data source

Miami-Dade Open Data Hub — `miamidade_permit_data` FeatureServer.
Note: the layer is a non-spatial Table (no geometry), which is why the
notebook geocodes addresses client-side.

## Known quirks

- Census batch geocoder match rate is ~80–95%; unmatched rows stay `NaN` and
  are dropped from the heatmap.
- The 14MB `data/miami_permits_raw.csv` snapshot is gitignored — the notebook
  regenerates it from the API.
