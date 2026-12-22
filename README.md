<div align="center">

<img src="assets/banner.png" alt="Hybrid AR–LSTM model for birth-rate forecasting" width="100%">

<br/>

**A hybrid AR + LSTM model for time-series forecasting of birth rates — the AR part captures the linear trend, the LSTM learns the nonlinear residual.**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Toadoum/Hybrid-AR-LSTM-model-for-prediction-of-birth/blob/master/Hybrid_AR%26LSTM_model.ipynb)
[![nbviewer](https://img.shields.io/badge/render-nbviewer-F37726.svg)](https://nbviewer.org/github/Toadoum/Hybrid-AR-LSTM-model-for-prediction-of-birth/blob/master/Hybrid_AR%26LSTM_model.ipynb)
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## Overview

Two model families are classic for time series, and each is good at one thing:

- **AR / ARIMA** model the **linear** structure (trend and autocorrelation).
- **LSTM** networks model the **nonlinear** structure.

Real series have both. This project combines the two best single models — **AR**
and **LSTM** — into one architecture, so the linear part and the nonlinear part
are each handled by the model that fits them best. The target is an 8-step moving
average of a birth series (`MVA8`).

## Method

<div align="center">
<img src="assets/architecture.png" alt="Hybrid AR–LSTM architecture" width="90%">
</div>

The idea is additive decomposition:

1. **AR** fits the linear component of the series → prediction `L̂ₜ`.
2. Take the **residual** the AR left behind: `eₜ = Yₜ − L̂ₜ`.
3. **LSTM** learns that residual (the nonlinear part) → prediction `N̂ₜ`.
4. The **hybrid** forecast adds them back together: `Ŷₜ = L̂ₜ + N̂ₜ`.

So the AR explains what is linear, and the LSTM only has to learn what the AR
missed.

## Results

On the held-out test window, the hybrid model gave the **lowest forecasting error
of the three approaches** — lower than AR alone and lower than LSTM alone (notebook:
MAE ≈ 0.17). Combining the models helped because each one covers a part of the
signal the other cannot.

<div align="center">
<img src="assets/forecast_test.png" alt="Test data vs predicted data" width="70%">
<br/>
<em>Predicted vs. actual on the test window.</em>
</div>

## Repository contents

```
.
├── Hybrid_AR&LSTM_model.ipynb   # the full notebook: AR, LSTM, and the hybrid
├── assets/                      # architecture + forecast figures
├── requirements.txt
├── LICENSE
└── README.md
```

## Run it

**In the browser (easiest):** click the **Open in Colab** badge above.

**Locally:**

```bash
git clone https://github.com/Toadoum/Hybrid-AR-LSTM-model-for-prediction-of-birth.git
cd Hybrid-AR-LSTM-model-for-prediction-of-birth
pip install -r requirements.txt
jupyter notebook "Hybrid_AR&LSTM_model.ipynb"
```

The notebook was written in Google Colab and reads its input series from Google
Drive, so point the data-loading cell at your own series before running.

## Data

The birth-series data is **not** included in this repository. Replace the
Drive-mount / load cells with your own time series (one value per time step).

## Notes

The notebook reflects 2019-era APIs. If you re-run it today, two small updates
help: `statsmodels`' `AR` is now `AutoReg`, and `keras` imports now come from
`tensorflow.keras`.

## Citation

```bibtex
@misc{toadoumsari_hybrid_ar_lstm,
  author = {Toadoum Sari, Sakayo},
  title  = {Hybrid AR–LSTM model for birth-rate prediction},
  year   = {2019},
  howpublished = {\url{https://github.com/Toadoum/Hybrid-AR-LSTM-model-for-prediction-of-birth}}
}
```

## License

[MIT](LICENSE).

## Author

**Sakayo Toadoum Sari** — AIMS Cameroon (Industrial Mathematics).
