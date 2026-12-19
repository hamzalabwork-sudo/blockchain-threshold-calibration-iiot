<p align="center">
  <img src="docs/project-icon.svg" alt="Blockchain-Governed Threshold Calibration for Zero-Trust IIoT Gateways" width="120">
</p>

<p align="center">
  <a href="docs/RESEARCH.md"><img src="https://img.shields.io/badge/Research-Guide-2463C5.svg" alt="Research Guide"></a>
  <a href="code/"><img src="https://img.shields.io/badge/Source-Code-0B806F.svg" alt="Source Code"></a>
  <a href="EXPERIMENTS.md"><img src="https://img.shields.io/badge/Run-Experiments-7247B5.svg" alt="Run Experiments"></a>
  <a href="results/"><img src="https://img.shields.io/badge/Study-Results-AC521E.svg" alt="Study Results"></a>
</p>

# Blockchain-Governed Threshold Calibration for Zero-Trust IIoT Gateways

> [Hamza Ibrahim](https://orcid.org/0009-0003-6388-9249), Muhammad Bello Aliyu, Love Allen Chijioke Ahakonye, Jae-Min Lee and Dong-Seong Kim
>
> Benign industrial traffic often arrives in correlated bursts. A gateway that treats each event as independent can isolate healthy devices too often. This study calibrates the isolation threshold using benign traffic recorded at the site.
>
> - 📈 **Calibration** combines three cumulative sum (CUSUM) statistics to handle sustained, low-rate and correlated activity.
> - 🔐 **Governance** binds the threshold to the deployed detector and requires separate operator and auditor approvals.
> - 🔁 **Monitoring** lets the gateway request recalibration when traffic dependence changes.

## 📦 What's included

- [x] [Gateway and calibration code](code/) with [cached detector scores](data/scores/)
- [x] [ThresholdRegistry contract](contracts/ThresholdRegistry.sol) and local ledger benchmarks
- [x] [Experiment record](EXPERIMENTS.md) and [per-seed results](results/)

[Full research guide](docs/RESEARCH.md)

## 🚀 Quick start

<details>
<summary>Clone the repository</summary>

```bash
git clone https://github.com/hamzalabwork-sudo/blockchain-threshold-calibration-iiot.git
cd blockchain-threshold-calibration-iiot
```

</details>

Use Python 3.13 from the repository root to run the baseline comparison with cached scores. Docker is only required for the ledger experiment.

```bash
python -m pip install -r requirements.txt
python code/baselines.py
python code/summarize_baselines.py
```

## 📊 False isolation and detection

The study evaluated three datasets under five traffic models. Seed 43 informed the design. The table reports held-out seeds 44–51, with separate benign samples for calibration and evaluation.

| Rule | Largest mean false isolation | Worst seed | Mean detection |
|---|---:|---:|---:|
| Ville bound | 17.9% | 34.9% | 79% |
| Residual CUSUM | 1.5% | 4.6% | 79% |
| Guarded evidence CUSUMs | 1.04% | 4.2% | 89% |
| **Guarded evidence and residual CUSUMs** | **1.03%** | **3.9%** | **96%** |

The combined rule came closest to the 1% target on average. Individual seeds still exceeded it. On both Anvil and a four-signer Clique network, the contract rejected all 11 attempted violations.

[Baseline comparison](results/baselines_summary.md) · [Governance results](results/governance_summary.md) · [Companion federated detector](https://github.com/hamzalabwork-sudo/ztfl-zero-trust-fl-iiot)

## 📝 Citation and license

The manuscript is under review. Use the preferred paper citation in [CITATION.cff](CITATION.cff). The code is available under the [MIT License](LICENSE).

## 📬 Contact

For questions about the study or its implementation, [open an issue](https://github.com/hamzalabwork-sudo/blockchain-threshold-calibration-iiot/issues).
