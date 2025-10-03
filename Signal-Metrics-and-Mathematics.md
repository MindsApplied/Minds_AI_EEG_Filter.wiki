# SNR & Metrics Reference

This page defines the signal-quality metrics used in the MindsApplied demo apps and clarifies **where you’ll see them**. Metrics are calculated **per rolling window** (real-time) or **per processed window/file** (offline). Each app also shows an **all-channel average** trace for context.

Used by:
- [Real-time Minds AI Filter Demo](./Real%E2%80%90time-Minds-AI-Filter-Demo-Application)
- [Offline Minds AI Filter Demo](./Offline-Minds-AI-Filter-Demo-Application)

---

## Notation

Let \(x(t)\) be the raw signal for one channel and \(y(t)\) the filtered output over window \(W\).
The **residual** (what the filter removed) is

$$
r(t) = x(t) - y(t).
$$

Over \(W\), define

$$
\mu[z] = \frac{1}{|W|}\sum_{t \in W} z(t), \qquad
\mathrm{var}[z] = \frac{1}{|W|}\sum_{t \in W}\bigl(z(t) - \mu[z]\bigr)^2,
$$

$$
\mathrm{rms}[z] = \sqrt{\frac{1}{|W|}\sum_{t \in W} z(t)^2}, \qquad
\mathrm{ptp}[z] = \max_{t \in W} z(t) - \min_{t \in W} z(t).
$$

We use a tiny \(\epsilon\) to avoid division by zero when residuals are near zero.

---

## SNR (dB)

**General definition (decibels):**

$$
\mathrm{SNR}_{\mathrm{dB}} = 10 \log_{10}\!\left(\frac{P_{\mathrm{signal}}}{P_{\mathrm{noise}}}\right).
$$

**Choices for \(P_{\mathrm{signal}}, P_{\mathrm{noise}}\) (selectable via `SNR_METHOD`):**

**Power ratio** — mean-square power comparison  

$$
\mathrm{SNR}_{\mathrm{dB}}
= 10 \log_{10}\!\left(\frac{\mathrm{E}[\,s^{2}\,]}{\mathrm{E}[\,n^{2}\,] + \epsilon}\right),
\qquad s \equiv y,\; n \equiv r.
$$

**Amplitude ratio (mean absolute)** — absolute-amplitude comparison  

$$
\mathrm{SNR}_{\mathrm{dB}}
= 20 \log_{10}\!\left(\frac{\mathrm{E}[\,|s|\,]}{\mathrm{E}[\,|n|\,] + \epsilon}\right).
$$

**Variance ratio** — spread comparison (mean-removed)  

$$
\mathrm{SNR}_{\mathrm{dB}}
= 10 \log_{10}\!\left(\frac{\mathrm{var}[\,s\,]}{\mathrm{var}[\,n\,] + \epsilon}\right).
$$

> With zero-mean windows (or after constant detrend), \(\mathrm{var}[z] \approx \mathrm{E}[z^{2}]\), so **variance** and **power** ratios closely track each other.

**Linearization and “signal power fraction” used in the console:**

$$
\mathrm{SNR}_{\mathrm{lin}} = 10^{\mathrm{SNR}_{\mathrm{dB}}/10},
\qquad
\text{Signal Fraction} = \frac{\mathrm{SNR}_{\mathrm{lin}}}{1 + \mathrm{SNR}_{\mathrm{lin}}}.
$$

**Quick read**
- \(> 0\) dB: kept power exceeds residual → cleaner window  
- \(\approx 0\) dB: balanced  
- \(< 0\) dB: residual dominates (motion/blink/dropout window)

---

## Reduction metrics

How much the filter reduced variability or peaks relative to raw.

### Artifact Suppression (peak drop)

$$
\Delta_{\text{peak}} = \max_{t}\,|x_{\text{raw}}(t)| - \max_{t}\,|x_{\text{filt}}(t)|,
\qquad
\%\Delta_{\text{peak}} = 100\,\frac{\Delta_{\text{peak}}}{\max_{t}\,|x_{\text{raw}}(t)|}.
$$

### Variance Smoothing

$$
\%\Delta \mathrm{var}
= 100 \left( 1 - \frac{\mathrm{var}[\,y\,]}{\mathrm{var}[\,x\,] + \epsilon} \right).
$$

### RMS reduction

$$
\%\Delta \mathrm{rms}
= 100 \left( 1 - \frac{\mathrm{rms}[\,y\,]}{\mathrm{rms}[\,x\,] + \epsilon} \right).
$$

### Peak-to-Peak reduction

$$
\%\Delta \mathrm{ptp}
= 100 \left( 1 - \frac{\mathrm{ptp}[\,y\,]}{\mathrm{ptp}[\,x\,] + \epsilon} \right).
$$

---

## Residual diagnostics

Directly characterizing what was removed:
- Residual RMS: \(\mathrm{rms}[r]\)  
- Residual variance: \(\mathrm{var}[r]\)

---

## Baseline & drift checks

To verify reduced slow drifts without bias:

- Mean shift: \(|\mu[y] - \mu[x]|\)  
- Median shift: \(|\mathrm{med}[y] - \mathrm{med}[x]|\)

---

## Multi-channel vs single-channel

For a window with \(C\) EEG channels and \(T\) samples, arrays are shape \((C \times T)\).

- **Single-channel metrics** operate on one channel \(x \in \mathbb{R}^{T}\).
- **All-channel average (EEG-only)** excludes AUX/EMG/ACC:
  
  $$
  \bar{x}(t) = \frac{1}{|S|}\sum_{c \in S} x_{c}(t),
  $$
  
  where \(S\) is the EEG index set (e.g., BrainFlow’s `BoardShim.get_eeg_channels(board_id)`).

---

## How & where you’ll see these

### Real-time Demo
- **UI:** time series for the focused channel (Raw, Filtered, Removed Noise) plus **All-Channel Average** panel.
- **Console (per rolling window):** lines such as  
  `SNR_dB=… | dVar%=… | dRMS%=… | PTP_before→after | mean_shift=…`
- **Files:** not written by default.

### Offline Demo
- **UI:** identical traces for the selected channel; controls for sampling rate, column range, channel index, SNR method, and view.
- **Exports (via “Export Filtered + Metrics”):**
    ```json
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

- **Console:** prints a short summary mirroring the JSON.

---

## Noise models (real-time app only)

For synthetic tests we optionally inject simple noise terms to stress-test the filter. Let \(x(t)\) be the clean input and \(y(t)\) the observed (noisy) signal.

**White noise (Gaussian):**

$$
y(t) = x(t) + \epsilon(t), \qquad \epsilon(t) \sim \mathcal{N}(0,\sigma^2)
$$

**Power-line sinusoid (50/60 Hz):**

$$
y(t) = x(t) + A \sin(2\pi f t + \phi), \qquad f \in \{50,\;60\}\ \mathrm{Hz}
$$

**Burst / spike segment** of length \(L\) samples, starting at random \(s\):

$$
y(t) = \begin{cases}
x(t) + b(t), & s \le t < s+L \\
x(t), & \text{otherwise}
\end{cases}
\qquad
b(t) \sim \mathcal{N}(\mu,\tau^2)
$$

**Flatline segment** (sensor stall) of length \(L\) samples:

$$
y(t) = \begin{cases}
0, & s \le t < s+L \\
x(t), & \text{otherwise}
\end{cases}
$$

> Synthetic bursts/flatlines are highlighted only when **injected**. Real artifacts are not auto-tagged.

---

## Console output

A typical two-line console block per window is:

    [Window: 12:34:56.001 → 12:34:57.001] [SNR: 9.19 dB | Signal ~8.3× stronger than noise | ≈89% signal power]  [Peak: 440.0→344.1 μV (↓95.9 μV, 22%) | Artifact Suppression]  [Variance ↓15.6% | Smoothing Effect]
    [Baseline Shift: mean -3.1 μV | median -2.8 μV]  [SNR method: amplitude_ratio]

**Field → definition & config**

- **SNR (dB)** → see **SNR (dB)**. Linear value \(10^{\mathrm{SNR}_{\mathrm{dB}}/10}\); “signal power” fraction \(\mathrm{SNR}_{\mathrm{lin}}/(1+\mathrm{SNR}_{\mathrm{lin}})\).  
  **Config:** `SNR_METHOD ∈ { "power_ratio","amplitude_ratio","variance_ratio" }`.
- **Peak a→b (↓Δ, %)** → see **Artifact Suppression (peak drop)**. If \(\%\Delta_{\text{peak}} \ge \texttt{ARTIFACT\_SUPPRESSION\_THRESH}\), tag **Artifact Suppression** appears.
- **Variance ↓%** → see **Variance Smoothing**. If \(\%\Delta \mathrm{var} \ge \texttt{VARIANCE\_SMOOTHING\_THRESH}\), tag **Smoothing Effect** appears.
- **Baseline Shift (mean/median)** → see **Baseline & drift checks**. If \(|\Delta| \ge \texttt{DRIFT\_THRESH\_UV}\) for mean or median, tag **Drift Correction** appears.
- **Window times** → start/end of the plotted/metrics window (UTC, millisecond precision).

**How config changes affect the console**

- Lower **\(\lambda\)** (`filterHyperparameter`) → typically larger peak and variance drops (more tags), possibly larger baseline shifts.
- Raise **thresholds** → fewer tags; lower thresholds → more sensitive.
- Change **`SNR_METHOD`** → dB and “signal power” readouts may differ across methods.

---

## Pseudocode

Code equivalent for provided equations.

```python
    import numpy as np

    eps = 1e-12
    r = x - y  # residual

    # SNR variants (choose one as your method)
    snr_db_variance  = 10*np.log10((np.var(y) + eps) / (np.var(r) + eps))
    snr_db_power     = 10*np.log10((np.mean(y**2) + eps) / (np.mean(r**2) + eps))
    snr_db_amplitude = 20*np.log10((np.mean(np.abs(y)) + eps) / (np.mean(np.abs(r)) + eps))

    # Linearized SNR and signal fraction (based on your chosen snr_db)
    snr_lin = 10 ** (snr_db_variance / 10.0)
    signal_fraction = snr_lin / (1.0 + snr_lin)

    # Reduction metrics
    dvar_pct = 100 * (1 - (np.var(y) + eps) / (np.var(x) + eps))
    drms_pct = 100 * (1 - (np.sqrt(np.mean(y**2)) + eps) / (np.sqrt(np.mean(x**2)) + eps))
    dptp_pct = 100 * (1 - (np.ptp(y) + eps) / (np.ptp(x) + eps))

    # Artifact suppression (peak drop)
    peak_before = float(np.max(np.abs(x)))
    peak_after  = float(np.max(np.abs(y)))
    dpeak       = peak_before - peak_after
    dpeak_pct   = 100 * dpeak / peak_before if peak_before > 0 else 0.0

    # Baseline shift
    mean_shift   = float(np.mean(y)   - np.mean(x))
    median_shift = float(np.median(y) - np.median(x))
```