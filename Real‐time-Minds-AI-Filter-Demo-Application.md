<p align="center"><strong>Online Python Demo App UI<strong></p>

<p align="center">
  <img src="https://github.com/MindsApplied/Minds_AI_EEG_Filter/blob/main/images/MAI_Online_Demo_UI.png" width="700" alt="Online Demo UI">
</p>

*Not required for filter usage*

---

### 1) Installation
```bash
pip install "mindsai-filter-python[examples] @ git+https://github.com/MindsApplied/Minds_AI_EEG_Filter@main""
```

The real-time demo app script visualizes live noise and artifact removal by your Minds AI Filter for a single channel, and all channels on average. It can connect to any headset via Brainflow and runs live synthetic data by default. It can be found in the examples folder as `Minds_AI_Filter_Real-time_Signal_Analysis.py`. After installing this package and its dependencies, the script can be called via Python in a CLI.

The app also provides signal quality metrics and injectable noise. Mathematical notation for console flags, noise injection, SNR, and other metrics can be found in **[Signal Metrics and Mathematics Wiki](https://github.com/MindsApplied/Minds_AI_EEG_Filter/wiki/Signal-Metrics-and-Mathematics)**. 

**Offline Upload** **[Demo App documentation can be found here](https://github.com/MindsApplied/Minds_AI_EEG_Filter/wiki/Offline-Minds-AI-Filter-Demo-Application)**.

---

### 2) Optional Configurations
```python
# Filter strength (regularization). Lower = stronger denoising (risk over‑smooth).
filterHyperparameter = 1e-25   # aka λ (lambda)

# Channel to focus in the main plot (0-based index within EEG set).
channel_idx = 4

# Rolling window length (seconds) used for metrics/plots.
window_seconds = 1

# Synthetic-noise toggles (Set False for real headsets unless testing)
ENABLE_NOISE_HIGHLIGHT = True
INJECT_BURST  = False
INJECT_FLAT   = False
INJECT_SINE   = False
INJECT_WHITE  = False

# Console “flag” thresholds 
ARTIFACT_SUPPRESSION_THRESH = 20.0  # % peak drop
DRIFT_THRESH_UV             = 5.0   # |mean| or |median| shift (μV)
VARIANCE_SMOOTHING_THRESH   = 5.0   # % variance drop

# Console Signal to Noise ratio variants 
SNR_METHOD = "power_ratio"  # also: "amplitude_ratio" | "variance_ratio"
```

#### 2.1 Sampling Rate & Board Selection (BrainFlow vs manual)
```python
from brainflow.board_shim import BoardShim, BrainFlowInputParams, BoardIds

USE_BRAINFLOW  = True
USE_SYNTHETIC  = False
params         = BrainFlowInputParams()
board_id       = BoardIds.SYNTHETIC_BOARD.value if USE_SYNTHETIC else BoardIds.CYTON_DAISY_BOARD.value

# If using BrainFlow, get fs from the board definition; else set MANUAL_FS
MANUAL_FS = 125
fs = BoardShim.get_sampling_rate(board_id) if USE_BRAINFLOW else MANUAL_FS

# Serial port only required for devices using an input port like usb
if not USE_SYNTHETIC:
    params.serial_port = "COM3"

# Unit scaling required for boards streaming microvolts such via brainflow. Not required for standalone filter. μV→V→mindsai_python_filter→μV→Plot
if USE_BRAINFLOW: 
    UNIT_SCALE_IN = 1e-6 else 1.0 

# Window size in samples
window_size = fs * window_seconds
```
> **Detrending (constant)** removes per‑channel DC offsets (in volts) before filtering so MindsAI isn’t fighting baseline bias.

---

### 3) Console Output: 

A typical two‑line console block per window is:

```
[Window: 12:34:56.001 → 12:34:57.001] [SNR: 9.19 dB | Signal ~8.3× stronger than noise | ≈89% signal power]  [Peak: 440.0→344.1 μV (↓95.9 μV, 22%) | Artifact Suppression]  [Variance ↓15.6% | Smoothing Effect]
[Baseline Shift: mean -3.1 μV | median -2.8 μV]  [SNR method: amplitude_ratio]
```

**Field mapping to math and config**

* **SNR (dB)** → Section 3.1. The *linear* value is \(10^{\mathrm{SNR}_{\mathrm{dB}}/10}\). The “signal power” fraction is \(\mathrm{SNR}_{\mathrm{lin}}/(1+\mathrm{SNR}_{\mathrm{lin}})\).
  * **Config:** `SNR_METHOD` chooses variance, power, or amplitude version.
* **Peak a→b (↓Δ, %)** → Section 3.2. If `%Δ_peak ≥ ARTIFACT_SUPPRESSION_THRESH`, the tag **Artifact Suppression** appears.
* **Variance ↓%** → Section 3.4. If `%Δσ² ≥ VARIANCE_SMOOTHING_THRESH`, the tag **Smoothing Effect** appears.
* **Baseline Shift (mean/median)** → Section 3.3. If `|Δ| ≥ DRIFT_THRESH_UV` for mean or median, the tag **Drift Correction** appears.
* **Window times** → Start/End of the plotted/metrics window (UTC, millisecond precision).

**How config changes affect the console**

* Lower **λ** (`filterHyperparameter`) → typically larger peak and variance drops (more tags), sometimes larger baseline shifts.
* Raise **thresholds** → fewer tags; lower thresholds → more sensitive.
* Change **SNR_METHOD** → dB and “signal power” readouts may differ across methods.

