# Causal-ICU: Counterfactual ICU Digital Twin for Sepsis

> **An AI-powered clinical decision support tool that uses causal inference to find the optimal moment to switch septic shock patients from IV fluids to vasopressors — hour by hour, patient by patient.**

---

## Overview

In septic shock, clinicians face one of the most time-critical decisions in critical care:

- **Continue IV fluids** — or — **Switch to vasopressors?**

Switch **too early**: Vasopressors constrict vessels before adequate volume loading → cardiac output drops → organ failure worsens.  
Switch **too late**: Prolonged hypotension causes irreversible AKI and myocardial depression → patient dies.

**Causal-ICU** models the exact crossover hour — called the **pivot point** — for each individual patient using a multi-parameter causal engine. It then simulates counterfactual survival curves for every possible decision, giving clinicians a real-time, explainable AI recommendation.

---

## Features

### 🏥 ICU Triage Board
- Multi-patient queue with urgency stratification (Critical / High Risk / Moderate)
- Per-patient vitals snapshot, SOFA score, and critical reasoning at a glance
- Supports real MIMIC-III data or falls back to synthetic demo patients

### ⏱ Digital Twin Simulation
- Hour-by-hour vital signs playback (auto-play or manual step)
- Live streaming charts for MAP, lactate, heart rate, SpO₂, urine output, temperature, respiratory rate
- Pivot and no-return hour markers overlaid on all charts

### 🧠 Causal Engine
The core engine computes patient-specific outcomes using:

| Scenario | Behaviour |
|---|---|
| **Too Early** (> 2h before pivot) | Vasoconstriction on empty tank → cardiac output drops → harm |
| **Optimal** (within ±2h of pivot) | Volume loaded + vasopressors → MAP restores → peak benefit |
| **Too Late** (> 2h past pivot) | AKI developing → attenuated benefit, ~2.3% survival lost per hour |
| **Point of No Return** | Irreversible multi-organ failure → vasopressors now worse than fluids-only |
| **Fluids Only** | MAP never recovers → multi-organ failure |

### 📊 Counterfactual Analysis
- 4 simultaneous survival curves (too early / optimal / too late / no-return)
- Fluids-only baseline for comparison
- Pivot and no-return reference lines on all charts

### 📈 Individual Treatment Effect (ITE)
- Hour-by-hour ITE with confidence intervals
- Negative ITE = vasopressors would actively harm the patient
- Alert fires automatically when ITE crosses the 5% threshold

### 🔬 XAI (Explainable AI) Reasoning
- Feature-level breakdown: which vitals are driving the model's recommendation and by how much
- "Why MAP alone isn't enough" — multi-parameter justification
- Causal narrative explaining why the pivot hour was computed as it was

### 💉 Treatment Simulator
- Lock in a decision (fluids vs vasopressors) at any hour
- Immediately see: predicted 28-day survival, timing classification, clinical narrative, and 5-hour vital trajectory projection
- Decision survives as a locked outcome; reset button available for re-simulation

### 📋 Parameter Guide
- Interactive clinical reference for MAP, lactate, heart rate, SpO₂, urine output, creatinine, SOFA
- Normal ranges, critical thresholds, and differential effect of fluids vs vasopressors for each parameter

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend framework | React 19 + Vite 8 |
| Charts | Recharts 3 |
| Fonts | IBM Plex Sans, DM Mono (Google Fonts) |
| Data pipeline | Python 3 + pandas + NumPy |
| Patient data | MIMIC-III clinical database (or synthetic fallback) |
| Build tooling | Vite, ESLint, @vitejs/plugin-react |

---

## Project Structure

```
Counterfactual-icu-digital-twin-for-sepsis/
├── src/
│   ├── App.jsx              # Entire application (causal engine + UI)
│   ├── App.css
│   ├── main.jsx
│   ├── index.css
│   └── assets/
│       ├── hero.png
│       ├── react.svg
│       └── vite.svg
├── public/
│   ├── patients.json        # Pre-extracted MIMIC-III patient data (optional)
│   ├── icons.svg
│   └── favicon.svg
├── mimic_extract.py         # MIMIC-III raw data extractor
├── package.json
├── vite.config.js
├── eslint.config.js
└── index.html
```

---

## Getting Started

### Prerequisites

- Node.js ≥ 18
- npm ≥ 9
- (Optional) Python 3.8+ with `pandas` and `numpy` for real MIMIC-III data

### Installation

```bash
git clone https://github.com/your-org/Counterfactual-icu-digital-twin-for-sepsis.git
cd Counterfactual-icu-digital-twin-for-sepsis
npm install
```

### Running the App

```bash
npm run dev
```

Open `http://localhost:5173` in your browser. The app will load with synthetic demo patients if `public/patients.json` is absent.

### Build for Production

```bash
npm run build
npm run preview
```

---

## Using Real MIMIC-III Data (Optional)

The app ships with a synthetic fallback. To use real patient data from [MIMIC-III](https://physionet.org/content/mimiciii/1.4/):

1. Apply for access and download the MIMIC-III Clinical Database Demo (or full release) from PhysioNet.

2. Run the extractor:

```bash
pip install pandas numpy
python3 mimic_extract.py --mimic_dir /path/to/mimic-iii-clinical-database-demo-1.4
```

The script expects these CSVs in the `--mimic_dir` folder:

```
ICUSTAYS.csv
CHARTEVENTS.csv
LABEVENTS.csv
OUTPUTEVENTS.csv
INPUTEVENTS_MV.csv
PATIENTS.csv
ADMISSIONS.csv
```

3. Move the generated `patients.json` into the `public/` directory:

```bash
mv patients.json public/
```

4. Restart the dev server. The header will show **● MIMIC-III Real Patient Data** instead of **● Synthetic Demo Data**.

---

## How the Causal Engine Works

### Pivot Hour Computation

The pivot hour is computed per patient from five admission parameters:

```
pivot = clamp(3, 14,
    10 - (sofa - 8) × 0.55
       - max(0, 65 - map) × 0.14
       - max(0, lactate - 2) × 0.38
)
```

Sicker patients (higher SOFA, lower MAP, higher lactate) reach their pivot earlier.

### Point of No Return

```
no_return_delta = 10h  (base)
                - 3h   (if SOFA ≥ 13)
                - 2h   (if SOFA ≥ 11)
```

### Survival Modelling

Baseline fluids-only survival at hour `h`:

```
base = 0.86 - sofa × 0.050
            - (age - 50) × 0.003
            - max(0, lactate - 2) × 0.020
            - max(0, 65 - map) × 0.005
            - (creatinine > 2 ? 0.05 : 0)
```

Survival if vasopressors started at `startHour`, evaluated at hour `h`:

| Timing | Effect |
|---|---|
| Too early (`delta < -2`) | `base - harm - postDecay` |
| Optimal (`abs(delta) ≤ 2`) | `base + min(benefit, 0.22) + 0.04` |
| Too late (`delta > 2`) | `base + max(0, benefit - delayPenalty)` |
| Past no-return | `base - overDelta × 0.015 - time × 0.005` |

Delay cost is approximately **−2.3% survival per hour** past the pivot.

### ITE (Individual Treatment Effect)

```
ITE(h) = survival_vasopressors(h) - survival_fluids(h)
```

Negative ITE before the pivot means vasopressors would actively harm the patient at that hour.

---

## Patient Subgroups

The engine automatically classifies each patient into one of four risk subgroups:

| Tag | Criteria | Clinical Implication |
|---|---|---|
| AKI-Elderly | creatinine > 2.0 and age > 65 | Early vasopressors critical |
| High-Lactate Shock | lactate > 4.0 and SOFA ≥ 11 | Aggressive therapy indicated |
| Moderate Sepsis | SOFA ≤ 8 | Fluid trial may still be appropriate |
| Septic Shock | Default profile | Follow pivot point carefully |

---

## Vital Signs Reference

| Parameter | Normal | Critical | Unit |
|---|---|---|---|
| MAP | 70–100 | < 65 | mmHg |
| Lactate | < 2.0 | > 4.0 | mmol/L |
| Heart Rate | 60–100 | > 130 | bpm |
| SpO₂ | ≥ 96 | < 90 | % |
| Urine Output | 30–50 | < 20 | mL/hr |
| Creatinine | 0.6–1.2 | > 2.0 | mg/dL |
| SOFA Score | 0–5 | ≥ 11 | /24 |

---

## Linting

```bash
npm run lint
```

---

## Important Disclaimer

> **This tool is for research and educational purposes only.**  
> It is not a certified medical device and must not be used to make real clinical decisions. All survival estimates are model outputs based on simplified causal assumptions, not validated clinical predictions. Always defer to qualified clinicians and established sepsis management guidelines (e.g. Surviving Sepsis Campaign).

---

## License

MIT — see `LICENSE` for details.

---

## Acknowledgements

- [MIMIC-III Clinical Database](https://physionet.org/content/mimiciii/) — Johnson et al., PhysioNet
- [Surviving Sepsis Campaign guidelines](https://www.sccm.org/SurvivingSepsisCampaign/Home) — clinical context
- [Recharts](https://recharts.org/) — charting library
- [Vite](https://vitejs.dev/) — build tooling
