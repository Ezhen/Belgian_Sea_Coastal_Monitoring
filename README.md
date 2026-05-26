# bcsmon — Belgian Coastal Station Monitor

Multivariate oceanographic timeseries analysis for the VLIZ LifeWatch
fixed coastal monitoring network (62 stations, 8 variables, 10-minute
resolution).

---

## Installation

```bash
# on NIC5 / Yoda environment
cd ~/Validation
unzip bcsmon.zip

cat > bcsmon_pkg/pyproject.toml << 'TOML'
[build-system]
requires = ["setuptools", "wheel"]
build-backend = "setuptools.build_meta"
TOML

pip install bcsmon_pkg/ --no-deps --no-build-isolation
python -c "import bcsmon; print(bcsmon.__version__)"
```

**Dependencies:** `numpy` · `pandas` · `matplotlib` · `scipy` · `erddapy`
Optional: `pyarrow` (for Parquet caching)

---

## Package structure

```
bcsmon/
├── __init__.py              Public API
├── utils.py                 Constants, density, season helpers
├── intake/
│   └── vliz.py              ERDDAP download + Parquet caching
├── analyse/
│   ├── timeseries.py        Per-station diagnostics and climatology
│   ├── stratification.py    SST-SBT, density, onset/breakdown
│   ├── currents.py          Current roses and tidal analysis
│   ├── watermass.py         T-S diagrams and water mass ID
│   └── extremes.py          Heatwaves, salinity drops, storms
└── compare/
    ├── stations.py          Cross-station correlation and lag analysis
    └── eof.py               EOF/PCA across station network
```

---

## Full workflow

```python
import bcsmon

# ── Step 1: Download and cache ────────────────────────────────────
bcsmon.download(
    date_start  = "2022-01-01",
    date_end    = "2025-01-01",
    out_parquet = "bcsmon_data.parquet",
)

# ── Step 2: Load (with optional filters) ──────────────────────────
df = bcsmon.load(
    "bcsmon_data.parquet",
    stations   = None,          # None = all 62
    variables  = None,          # None = all 8
    date_start = "2022-01-01",
    date_end   = "2025-01-01",
)

# ── Step 3: Per-station timeseries ────────────────────────────────
bcsmon.analyse(df, station="a2", out_prefix="examples/outputs/ts")

# ── Step 4: Stratification ────────────────────────────────────────
bcsmon.stratification_dashboard(
    df, stations=["a2","b1","c3"],
    out_prefix="examples/outputs/strat",
)

# ── Step 5: Current rose + tidal analysis ─────────────────────────
bcsmon.current_rose(df, station="a2", layer="surface", season="JJA")

harmonics = bcsmon.tidal_analysis(df, station="a2", variable="scur")
print(harmonics["harmonics"])

# ── Step 6: T-S diagram ───────────────────────────────────────────
bcsmon.ts_diagram(df, color_by="season", layer="both")

# ── Step 7: Extreme events ────────────────────────────────────────
events = bcsmon.detect_extremes(df, station="a2",
                                 out_prefix="examples/outputs")
print(f"Heatwaves: {len(events['mhw'])}")
print(events["mhw"])

# ── Step 8: Cross-station correlation ─────────────────────────────
corr = bcsmon.station_correlation(df, variable="sst", season="JJA")

lag  = bcsmon.compare.stations.lag_correlation(
    df, station="a2", T_var="sst", B_var="sbt")
print(f"Surface→bottom lag: {lag['lag_hrs']:.1f} hours")

# ── Step 9: EOF/PCA ───────────────────────────────────────────────
eof = bcsmon.compute_eof(df, variable="sst", n_modes=4,
                          out_prefix="examples/outputs/eof")
print(f"EOF1 explains {eof['variance_pct'][0]:.1f}% of variance")
```

---

## Variables

| Column | Description | Units |
|---|---|---|
| `sst` | Sea surface temperature | °C |
| `sss` | Sea surface salinity | PSU |
| `sbt` | Sea bottom temperature | °C |
| `sbs` | Sea bottom salinity | PSU |
| `scur` | Surface current speed | m/s |
| `scurdir` | Surface current direction | ° from N |
| `bcur` | Bottom current speed | m/s |
| `bcurdir` | Bottom current direction | ° from N |

Derived by `stratification_dashboard()`:

| Column | Description |
|---|---|
| `strat_T` | Thermal stratification SST−SBT (°C) |
| `strat_S` | Haline stratification SBS−SSS (PSU) |
| `strat_rho` | Density stratification ρ_bottom−ρ_surface (kg/m³) |
| `mixed` | Boolean: water column mixed (strat_rho < 0.1 kg/m³) |

---

## Figures produced

| Function | Figures |
|---|---|
| `analyse()` | Multi-panel timeseries, monthly + DoY climatology per variable |
| `stratification_dashboard()` | 4-panel stratification timeseries, seasonal bar chart, onset/breakdown |
| `current_rose()` | Polar speed×direction histogram with mean vector |
| `tidal_analysis()` | Observed vs fit, residual, constituent amplitudes |
| `ts_diagram()` | T-S scatter with isopycnals and water mass envelopes |
| `detect_extremes()` | SST + MHW shading, SSS + drop markers, current + storm shading |
| `station_correlation()` | Correlation heatmap (62×62) |
| `lag_correlation()` | Cross-correlation function vs lag (hours) |
| `compute_eof()` | Spatial loadings bar charts, PC timeseries, scree plot |

---

## Tidal constituents resolved

M2 (12.42h) · S2 (12.00h) · N2 (12.66h) · K1 (23.93h) · O1 (25.82h) · M4 (6.21h)

---

## Changelog

```bash
log "bcsmon 0.1.0: initial package — intake, analyse, compare"
```
# Belgian_Sea_Coastal_Monitoring
