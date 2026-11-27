# Separating Calibration From Unknown-Attack Rejection: A Dual-Channel Uncertainty Framework for Open-Set SDN-IoT Intrusion Detection

Code for the IEEE Access article by M. Dilawar, A. Afzal, M. N. Aftab, I. Din, et al.

The notebook reproduces **every table and figure** in the paper. It runs on the **free Google Colab CPU runtime**; no GPU is needed.

## What the framework does

- **Decision channel:** a Random Forest calibrated with isotonic regression assigns the class label.
- **OOD channel:** raw maximum-softmax uncertainty, `u_raw(x) = 1 - max_c p(c|x)`, decides whether the flow is accepted or rejected.
- **Threshold:** the 99th percentile of `u_raw` on known calibration traffic only. Unknown-test labels are never used.
- **Extension:** class-conditional thresholds (one threshold per predicted class).

## Datasets (not included, download from the original providers)

| Dataset | Files needed |
|---|---|
| InSDN | `Normal_data.csv`, `OVS.csv`, `metasploitable-2.csv` |
| Edge-IIoTset | `ML-EdgeIIoT-dataset.csv` |

Place them in Google Drive:

```
MyDrive/SDN_IoT_Project/InSDN/      <- the three InSDN CSV files
MyDrive/SDN_IoT_Project/EdgeIIoT/   <- ML-EdgeIIoT-dataset.csv
```

## How to run

1. Open `SDN_IoT_IEEE_Access_CPU.ipynb` in Google Colab.
2. Set `Runtime -> Change runtime type -> CPU`.
3. Click `Runtime -> Run all` and allow Google Drive access.
4. A full run takes about 25–35 minutes. Set `QUICK_TEST = True` in the first code cell for a 5-minute dry run.

If Colab disconnects, run all cells again. Finished experiments are cached and reload automatically.

## Outputs

Saved to `MyDrive/SDN_IoT_Project/IEEE_Access_outputs/`:

- `tables/*.csv`: all paper tables plus supplementary tables
- `figures/*.png` and `*.pdf`: all figures at 300 dpi
- `All_Tables.xlsx`: every table in one workbook
- `IEEE_Access_outputs.zip`: tables, figures and workbook together

## Requirements

Python 3 with scikit-learn, pandas, NumPy, SciPy, matplotlib, seaborn and joblib. All are preinstalled on Google Colab.

## Citation

If you use this code, please cite the article (details will be added after publication).
