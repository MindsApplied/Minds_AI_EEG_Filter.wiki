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

The **Offline** demo loads a CSV, applies the **Minds AI Filter** to the EEG columns you pick, previews **Raw / Filtered / Residual** for a **selected channel**, and exports:
- **Filtered CSV** (same shape; selected EEG columns replaced with filtered values)
- **Metrics JSON** (SNR + reduction metrics for the selected channel)

Requires Default example input and output data with artifacts, from the Neurosity Crown, can be found in the file ```examples/data/eeg.csv```. After installing this package and its dependencies, the script can be called via Python in a CLI.

For mathematical notation for console flags, SNR, and other metrics, see: **[Signal Metrics and Mathematics](https://github.com/MindsApplied/Minds_AI_EEG_Filter/wiki/Signal-Metrics-and-Mathematics)**

For real-time demo app, see:
**[Real-time Minds AI Filter Demo Application](https://github.com/MindsApplied/Minds_AI_EEG_Filter/wiki/Real%E2%80%90time-Minds-AI-Filter-Demo-Application)**

---

### 2) UI Inputs (hardcoding not required)

- **File** — choose a `.csv` to process.
- **Sampling rate (Hz)** — used for windowing/time axes (e.g., `256`).
- **Column range (1‑based, inclusive)** — EEG columns to filter.  
  *Example:* `2-17` means columns **2 through 17** (16 total). The UI is **1‑based**; the app maps to **0‑based** internally.
- **Channel index** — which EEG column (within your chosen range) to preview; **0‑based within that range**.
- **SNR method** — `power_ratio` | `amplitude_ratio` | `variance_ratio` (affects SNR readout/JSON).
- **View mode** — `overlay` (raw, filtered, residual together) or `split`.
- **Export Filtered + Metrics** — writes `*_filtered.csv` and `*_metrics.json` next to your input file.

Constraints:
- **Max file size** — 10MB.
- **Recording duration** — Min: 5 s, Max: 90 s.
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

**Filtered CSV** — same shape as input; the selected EEG columns are replaced by MAI filtered values in the uploaded file.  
**Metrics JSON** — includes SNR (by chosen method) and reduction metrics for the selected channel (via “Export Filtered + Metrics”):

```json
{
    {
      "fs_hz": 256,
      "channels": 8,
      "duration_sec": 30.0,
      "lambda": 1e-25,
      "snr_method": "power_ratio",
      "snr_db_channel": 4.2,
      "impact_channel": {
        "peak_before": 85.3,
        "peak_after": 62.1,
        "peak_reduction": 23.2,
        "mean_shift": -1.1,
        "median_shift": -0.8,
        "artifact_variance_reduction_pct": 37.5
      },
      "thresholds": { "artifact_suppression_pct": 20, "drift_uv": 5, "smoothing_pct": 5 },
      "notes": "Residual = raw - filtered."
}
```