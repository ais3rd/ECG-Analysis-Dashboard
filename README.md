# ECG Analysis Dashboard (BMW Basic 2026 — Materi I)

![ECG analysis dashboard](screenshot.png)

A Streamlit + Plotly dashboard that loads an ECG CSV, detects R-peaks with an
adaptive threshold and a refractory period, then reports the R-peak count, BPM,
SDNN (HRV in ms), and a coarse heart-rate classification.

> **Attribution / what is mine.**
> This is **not** an app I built from scratch. The starter architecture, dataset,
> and dashboard shell were provided by the **BMW2026-Basic-Python** course repo:
> <https://github.com/ZinniXX004/BMW2026-Basic-Python>.
> The handover explicitly marked several `TODO`s; those are the parts I wrote.
> Everything else came from the starter.

## What I implemented (my part)

| TODO in the starter | File | Function / spot |
| --- | --- | --- |
| **CP2-a** — collect candidate peaks: sample above the percentile threshold and higher than both neighbours | `src/signal_utils.py` | `find_r_peaks` (candidate loop) |
| **CP2-b** — apply the refractory period: keep the larger peak when two are closer than `refractory_s` | `src/signal_utils.py` | `find_r_peaks` (peak-selection loop) |
| **CP2-c** — compute RR intervals and return `60 / mean(RR)` | `src/signal_utils.py` | `hitung_bpm` |
| **CP3-a** — show SDNN in milliseconds | `src/app_dashboard.py` | `kolom[2].metric(...)` |
| **CP3-b** — show the heart-rate classification | `src/app_dashboard.py` | `kolom[3].metric(...)` |

I also adjusted the BPM metric formatting (`f"{bpm:.2f}"`) in the dashboard.

## What came from the starter (not mine)
- `muat_sinyal`, `potong_window`, `normalisasi_zscore`, `hitung_sdnn_ms`,
  `klasifikasi_hr` in `src/signal_utils.py`
- The whole Streamlit/Plotly page layout, sidebar controls, EKG trace and RR bar
  chart in `src/app_dashboard.py` (only the TODOs above are mine)
- The bundled datasets and `data/make_dataset.py`
- All documentation and `ATTRIBUTION.md`

## Files
- `src/signal_utils.py` — signal processing (CP2 TODOs filled by me)
- `src/app_dashboard.py` — Streamlit dashboard (CP3 TODOs filled by me)
- `data/` — sample signals (synthetic) + MIT-BIH demo excerpt
- `requirements.txt` — pinned dependencies (from the starter)
- `ATTRIBUTION.md` — data licenses and required citations

## Run
```
pip install -r requirements.txt
streamlit run src/app_dashboard.py
```

> The starter pins `numpy 1.26.4` and `pandas 2.2.2`, which target **Python 3.11 /
> 3.12** (no wheels for 3.13). Use one of those interpreter versions.

## Data and attribution
All bundled signals are synthetic, except `data/demo/` which contains a derived
excerpt of **MIT-BIH record 100** (ODC-BY 1.0). See [`ATTRIBUTION.md`](ATTRIBUTION.md)
and `data/demo/SUMBER.md` for the required citations.

> Engineering learning tool, **not** a diagnostic device. Do not use for medical
> decisions.

## Credit
Original exercise and starter code:
[ZinniXX004/BMW2026-Basic-Python](https://github.com/ZinniXX004/BMW2026-Basic-Python)
— BMW Basic 2026, Materi I.
