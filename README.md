# NeuroECM
(ongoing research)

**A physics-informed neural network fusion model for the equivalent circuit model (ECM) of a Li-ion battery.**

NeuroECM combines a physics-based 2-RC equivalent circuit model with neural networks. An LSTM estimates State-of-Charge (SOC) from the current history. Small MLPs learn the battery's nonlinear parameters. The circuit equations stay in the forward pass, so the model remains interpretable and predicts terminal voltage for arbitrary discharge current profiles.

This repository accompanies the paper:

> S. Sahu, S. Acharya, R. Dutt and A. Acharyya, "NeuroECM: A Physics-Informed Neural Network Fusion Model for Equivalent Circuit Model of Li-ion Battery," *2025 23rd IEEE Interregional NEWCAS Conference (NEWCAS)*, 2025.
> DOI: [10.1109/NEWCAS64648.2025.11106964](https://doi.org/10.1109/NEWCAS64648.2025.11106964)

![NeuroECM workflow](docs/images/workflow.png)

*Workflow: experimental data collection, neural network training, the neural-net-fused battery model, and predicted vs. true curves.*

## Why

- **Pure data-driven models** (neural networks alone) are accurate but black boxes.
- **Pure equivalent-circuit models** are interpretable but need their nonlinear parameters identified, which is hard and sensitive.
- **Earlier physics-informed approaches** either only feed physical components into a network or use the physics model just to model the error term, and they need a lot of prior knowledge of the battery parameters.

NeuroECM puts the ECM equations inside the model and lets neural networks learn the unknown parameters from experimental data. It needs less training data than a purely data-driven model.

## Battery model

A 2-RC equivalent circuit: internal resistance `R0`, two RC pairs (`R1`, `C1` for fast charge-transfer dynamics and `R2`, `C2` for slow diffusion), and a bulk capacitance `Cb` that represents stored charge.

![2-RC equivalent circuit](docs/images/ecm-2rc-circuit.png)

```
Vt(t) = Vb(t) - I(t)*R0 - V1(t) - V2(t)
```

| Symbol | Meaning |
|--------|---------|
| `Vt` | terminal voltage |
| `Vb` | open-circuit voltage (OCV) |
| `V1`, `V2` | voltage drops across the two RC pairs |
| `I` | current (positive when charging, negative when discharging) |
| `Cb` | bulk capacitance, a third-order polynomial in SOC |
| `R1` | resistance modelled as a function of SOC (`chi0 + chi1*exp(chi2*(1 - SOC))`) |

## Architecture

![NeuroECM architecture](docs/images/neuroecm-architecture.png)

`g1` (LSTM) maps the current to SOC. `g2` and `g3` (MLPs) map SOC to the open-circuit voltage `Vb` and the resistance `R1`. The circuit equations on the right then compute the terminal voltage `Vt` and update the state `[I, I1, I2]` for the next time step. A simplified block view is in [`docs/images/neuroecm-architecture-simplified.png`](docs/images/neuroecm-architecture-simplified.png).

The network predicts `1/R1` instead of `R1` to avoid exploding gradients.

**LSTM `g1` (SOC estimation)**

| Setting | Value |
|---------|-------|
| Input size | 2 |
| Hidden size | 128 |
| Layers | 4 |
| Output | linear layer, 128 features to 1 |
| Optimizer | Adam, learning rate 0.00015 |
| Loss | MSE, 100 epochs |

**MLPs**

| Network | Maps | Layers (input to output size) |
|---------|------|-------------------------------|
| `g2` | (current, SOC) to `Vb` | Linear+ReLU (2 to 8), Linear+ReLU (8 to 8), Linear+Sigmoid (8 to 1) |
| `g3` | SOC to `1/R1` | Linear+ReLU (1 to 8), Linear+ReLU (8 to 4), Linear+ReLU (4 to 1) |

The MLPs are trained with Adam, an initial learning rate of 0.02, and a multi-step learning rate scheduler with a factor of 0.05.

## Loss function

- **Weighted smooth MAE (`wMAE`).** A smooth-L1 style loss (threshold 0.1) with per-time-step weights that favour early-stage accuracy. This reduces error accumulation over a long recursive prediction. It is used in place of the usual MSE.
- **Boundary loss.** A penalty for predicted voltages outside the physical range, below the discharge cut-off voltage or above the charge cut-off voltage. It keeps predictions realistic.
- **Total loss:** `L = L_wMAE + L_boundary`.

## Experiment

| Item | Value |
|------|-------|
| Cell | LG 18650 Li-ion, 2 Ah nominal |
| Equipment | Biologic BCS815 series cycler, room temperature |
| Charging | 1 A constant current to 4.2 V, then constant voltage until current falls to 20 mA |
| Discharge | Random current, stated as 2 to 6 A (the plotted profiles reach up to 8 A), each segment 2 to 6 minutes, down to 3 V |
| Sampling | every 8 s. 100 to 250 samples per discharge cycle |
| Ground truth | SOC from Coulomb counting against rated capacity |
| Split | 80% of discharge cycles for training, 20% for testing |
| MLP training data | 60 points from each training cycle |

![Discharge profiles of five test cycles](docs/images/discharge-profiles-test-cycles.png)

*Voltage and current of five discharge cycles from the testing dataset. Each colour is one cycle.* The full set of recorded cycles is in [`docs/images/discharge-profiles-dataset.png`](docs/images/discharge-profiles-dataset.png).

`R0`, `R2`, `C1` and `C2` have little effect when aging is not considered. They were set by parameter sweep to R0 = 0.05 ohm, R2 = 0.008 ohm, C1 = 280 F and C2 = 16 F. `R1` is the parameter learned by the network.

## Results

| Metric | LSTM (SOC) | MLP (terminal voltage) |
|--------|-----------:|-----------------------:|
| MAE | 0.03963 | 0.04592 |
| RMSE | 0.04720 | 0.05814 |

These are test-set errors on held-out discharge cycles.

![SOC and terminal voltage predictions](docs/images/results-current-soc-voltage.png)

*Five randomly selected test discharge cycles. Top: input current. Middle: true vs. predicted SOC from the LSTM. Bottom: true vs. predicted terminal voltage from the full model.*

## Future work

SOH estimation, temperature effects, and optimizing the model for real-time battery management systems.

## Repository status

This repository currently holds the project description. Code, trained models and data are not yet included.

## Citation

If you use this work, please cite the paper above. GitHub's "Cite this repository" button uses [`CITATION.cff`](CITATION.cff). BibTeX:

```bibtex
@inproceedings{sahu2025neuroecm,
  author    = {Sahu, Souris and Acharya, Sirjan and Dutt, Rashi and Acharyya, Amit},
  title     = {{NeuroECM}: A Physics-Informed Neural Network Fusion Model for Equivalent Circuit Model of Li-ion Battery},
  booktitle = {2025 23rd IEEE Interregional NEWCAS Conference (NEWCAS)},
  year      = {2025},
  doi       = {10.1109/NEWCAS64648.2025.11106964}
}
```

## Acknowledgement

AESICD Laboratory, Department of Electrical Engineering, Indian Institute of Technology Hyderabad.
