<p align="center"><strong>Offline Python Demo App UI</strong></p>

<p align="center">
  <img src="https://github.com/MindsApplied/Minds_AI_EEG_Filter/blob/main/images/MAI_Offline_Demo_UI.png" width="900" alt="Offline Demo UI">
</p>

*Not required for filter usage*

---

### 1) Installation
```bash
pip install "mindsai-filter-python[offline] @ git+https://github.com/MindsApplied/Minds_AI_EEG_Filter@main"
```

The **Offline** demo loads CSV, TSV, TXT, EDF, and BDF files, applies the **Minds AI Filter** to the EEG columns you pick, previews **Raw / Filtered / Residual** for a **selected channel**, and exports:
- **Filtered CSV, EDF, and BDF** (same shape; selected EEG columns replaced with filtered values)
- **Metrics JSON** (SNR + reduction metrics for the selected channel)

Default example input and output data with artifacts, can be found in the file ```examples/data/eeg.edf```. After installing this package and its dependencies, the script can be called via Python in a CLI.

For mathematical notation for console flags, SNR, and other metrics, see: **[Signal Metrics and Mathematics](https://github.com/MindsApplied/Minds_AI_EEG_Filter/wiki/Signal-Metrics-and-Mathematics)**

For real-time demo app, see:
**[Real-time Minds AI Filter Demo Application](https://github.com/MindsApplied/Minds_AI_EEG_Filter/wiki/Real%E2%80%90time-Minds-AI-Filter-Demo-Application)**

---

### 2) UI Inputs (hardcoding not required)

- **File** — choose a `.csv` or `.edf` to process.
- **Sampling rate (Hz)** — used for windowing/time axes (e.g., `256`).
- **Filtered data windows** — 1s, 4s, 30s, 60s.
- **Column range (1‑based, non-contiguous)** — EEG columns to filter.  
  *Example:* `1-16, 21-23` means columns 1 through 16 and 21 through 23 (19 channels total). The UI is **1‑based**; output data maps to **0‑based**.
- **Channel index** — which EEG channel (within your chosen range) to display; **0‑based within that range**.
- **SNR method** — `power_ratio` | `amplitude_ratio` | `variance_ratio` (only affects SNR estimates, output data not affected).
- **Export Filtered + Metrics** — writes `*_filtered.csv` and `*_metrics.json` next to your input file.

Constraints:
- **Max file size to filter** — 30mins.
- **Max data displayed** — 2mins
- **Electrode count** — Min: 4 ch, Max: 64 ch.
> If you have alternative needs, fortunately the package is available for free to test yourself!
---

### 3) Methods (high‑level; for troubleshooting)

- `parse_column_range_ui(range_text)`  
  Interprets the **1‑based inclusive** UI range (e.g., `2-17`) and converts it to **0‑based** indices for slicing. Prevents off‑by‑one errors and clarifies the EEG block size.

- `load_csv_to_array(path)`  
  Robust CSV read with **comma/tab/whitespace** delimiter handling and **UTF‑8 / latin‑1** fallback. Skips empty rows and preserves matrix shape for later export. Check here if files render oddly or headers/encodings vary.

- `select_preview_channel(start0, end0, channel_idx_within_range)`  
  Maps the UI **Channel index** (0‑based within the chosen block) to the absolute column in the CSV. Avoids mistakes when the first EEG column doesn’t start at index 0.

- `compute_snr_and_reductions(x_raw, y_filt, snr_method)`  
  Computes SNR according to the **UI‑selected method** and standard reduction metrics (variance/RMS/PTP, peak drop). Numbers match the definitions in the Metrics wiki page.

- `export_filtered_csv(input_csv_path, filtered_matrix)`  
  Writes a **shape‑preserving** CSV next to the input file (e.g., `myfile_filtered.csv`). Only the EEG block is replaced; non‑EEG columns pass through untouched. Useful when downstream tools expect the original layout.

- `export_metrics_json(input_csv_path, fs_hz, snr_method, metrics_dict)`  
  Saves a compact JSON with the **selected channel**’s SNR and reductions (e.g., `myfile_metrics.json`). Mirrors the real‑time app’s field names for easy comparison.

---

### 4) Outputs

**Filtered CSV, EDF, BDF** — same shape as input; the selected EEG columns are replaced by MAI filtered values in the uploaded file.  
**Metrics JSON** — includes SNR (by chosen method) and reduction metrics for the selected channel (via “Export Filtered + Metrics”):

```json
{
  "fs_hz": 256,
  "channels": 21,
  "duration_sec": 280.0,
  "lambda": 1e-33,
  "snr_method": "power_ratio",
  "snr_db_channel": 6.0798066630932945,
  "impact_channel": {
    "peak_before": 96.95663537221957,
    "peak_after": 142.4563501664452,
    "peak_reduction": -45.499714794225625,
    "mean_shift": -0.0009309320545593492,
    "median_shift": -0.31332783164815603,
    "artifact_variance_reduction_pct": -60.73962881868944
  },
  "tags_channel": {
    "artifact_suppression": true,
    "drift_correction": true,
    "smoothing_effect": true
  },
  "thresholds": {
    "artifact_suppression_pct": 20.0,
    "drift_uv": 5.0,
    "smoothing_pct": 5.0
  },
  "filter_window_sec": 30.0,
  "filter_chunks": 10
}
```