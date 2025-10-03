# SNR & Metrics Reference

This page defines the signal-quality metrics used in the MindsApplied demo apps and clarifies **where you’ll see them**. Metrics are calculated **per rolling window** (real-time) or **per processed window/file** (offline). The each app also shows an **all-channel average trace** for context.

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

## Core SNR (dB)

Power-based SNR compares kept signal power to removed noise power:

$$
\mathrm{SNR}_{\mathrm{dB}}
= 10 \log_{10}\left(\frac{\mathrm{var}[y]}{\mathrm{var}[r] + \epsilon}\right).
$$

**Other equivalent forms used in the apps**

**Power ratio**

$$
\mathrm{SNR}_{\mathrm{dB}}
= 10 \log_{10}\left(\frac{E[s^{2}]}{E[n^{2}] + \epsilon}\right), \quad s \equiv y,\; n \equiv r.
$$

**Amplitude ratio (mean absolute)**

$$
\mathrm{SNR}_{\mathrm{dB}}
= 20 \log_{10}\left(\frac{E[\,|s|\,]}{E[\,|n|\,] + \epsilon}\right).
$$

**Variance ratio**

$$
\mathrm{SNR}_{\mathrm{dB}}
= 10 \log_{10}\left(\frac{\mathrm{var}[s]}{\mathrm{var}[n] + \epsilon}\right).
$$

**Quick read**
- \(> 0\) dB: kept power exceeds residual → cleaner window  
- \(\approx 0\) dB: balanced  
- \(< 0\) dB: residual dominates (motion/blink/dropout window)

---

## Reduction metrics

How much the filter reduced variability or peaks relative to raw:

**Variance reduction (\%)**

$$
\%\Delta \mathrm{var}
= 100 \left( 1 - \frac{\mathrm{var}[y]}{\mathrm{var}[x] + \epsilon} \right).
$$

**RMS reduction (\%)**

$$
\%\Delta \mathrm{rms}
= 100 \left( 1 - \frac{\mathrm{rms}[y]}{\mathrm{rms}[x] + \epsilon} \right).
$$

**Peak reduction (\%)**

$$
\%\Delta \mathrm{ptp}
= 100 \left( 1 - \frac{\mathrm{ptp}[y]}{\mathrm{ptp}[x] + \epsilon} \right).
$$

---

## Residual diagnostics

Directly characterizing what was removed:
- Residual RMS: \(\mathrm{rms}[r]\)  
- Residual variance: \(\mathrm{var}[r]\)  

---

## Baseline & drift checks

To verify reduced slow drifts without bias:

- Mean/median shift: \(|\mu[y] - \mu[x]|\)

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
  - **Filtered CSV** — original file shape preserved; chosen EEG columns replaced with filtered values.
  - **Metrics JSON** — window/file-wide stats for the **selected channel**; example:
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

> **Note:** Both apps currently report **time-domain** metrics; no spectral/band metrics are computed.

---

## Pseudocode

Code for the equations.

```python
import numpy as np

eps = 1e-12
r = x - y  # residual

# Core SNR (power ratio)
snr_db = 10*np.log10((np.var(y) + eps) / (np.var(r) + eps))

# Reduction metrics
dvar_pct = 100 * (1 - (np.var(y) + eps) / (np.var(x) + eps))
drms_pct = 100 * (1 - (np.sqrt(np.mean(y**2)) + eps) / (np.sqrt(np.mean(x**2)) + eps))
dptp_pct = 100 * (1 - (np.ptp(y) + eps) / (np.ptp(x) + eps))

# Baseline shift
mean_shift = float(abs(np.mean(y) - np.mean(x)))
