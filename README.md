# Denoising Ring Laser Gyroscope Data Using Deep Learning

Code for the paper **"Denoising Ring Laser Gyroscope Data Using Deep Learning Model"**, published at the 2025 IEEE International Conference on Interdisciplinary Approaches in Technology and Management for Social Innovation (IATMSI).
📄 [Read the paper on IEEE Xplore](https://doi.org/10.1109/IATMSI64286.2025.10984574)

Ring Laser Gyroscopes (RLGs) are optical gyroscopes used for high-precision inertial navigation in aircraft, ships and spacecraft. Their output is affected by noise such as dithering noise, bias variations and other stochastic errors, which reduces navigation accuracy. This project compares classical denoising methods with **U-Net autoencoders** and **hybrid models** that combine deep learning with signal processing.

## Overview

The work has two parts:

| | Static data | Dynamic data |
|---|---|---|
| **Signal** | Gyroscope output in its stable state, without the transitions between rates | Gyroscope output including the transitions between rates |
| **Classical baselines** | PCA, EMD | Kalman filter |
| **Deep learning** | **Model 1:** U-Net | **Model 3:** U-Net with a five-layer encoder |
| **Hybrid** | **Model 2:** U-Net + EMD | **Model 4:** U-Net + Kalman filter |

```
Model 2:  Noisy signal ──► U-Net (Model 1) ──► EMD ────────────► Denoised signal
Model 4:  Noisy signal ──► U-Net (Model 3) ──► Kalman filter ──► Denoised signal
```

## Methods

### Classical baselines
- **PCA** ([`01_static_pca.ipynb`](01_static_pca.ipynb)): builds a lagged matrix from each window, keeps only the main principal components, and rebuilds the signal.
- **EMD** ([`02_static_emd.ipynb`](02_static_emd.ipynb)): splits each window into intrinsic mode functions (IMFs) and rebuilds it from the lowest-frequency ones.
- **Kalman filter** ([`05_dynamic_kalman_filter.ipynb`](05_dynamic_kalman_filter.ipynb)): a one-dimensional constant-rate Kalman filter run over the continuous signal.

### U-Net autoencoders with transfer learning
Each window of the signal is reshaped into a 2D grid and processed by a U-Net. Both U-Nets are trained in two stages:

1. **Pre-training with grid search** over batch size and learning rate (2000 epochs). The weights with the lowest validation loss are kept.
2. **Fine-tuning:** the first encoder layers are frozen and the rest of the network is trained for another 2000 epochs.

Training uses MSE loss and the Adam optimizer.

- **Model 1, static** ([`03_static_unet.ipynb`](03_static_unet.ipynb)): windows of 100 samples (10 × 10). Two-layer encoder, max pooling, two-layer bottleneck, up-convolution and a skip connection from the encoder.
- **Model 3, dynamic** ([`06_dynamic_unet.ipynb`](06_dynamic_unet.ipynb)): windows of 2,500 samples (50 × 50). Five-layer encoder with two max-pooling steps, three-layer bottleneck, and a decoder with a skip connection from the bottleneck.

### Hybrid models
- **Model 2: U-Net + EMD** ([`04_static_unet_emd.ipynb`](04_static_unet_emd.ipynb)): the output of Model 1 is passed through EMD, keeping only the lowest-frequency IMFs.
- **Model 4: U-Net + Kalman filter** ([`07_dynamic_unet_kalman.ipynb`](07_dynamic_unet_kalman.ipynb)): Model 3 denoises every window, the outputs are joined into one continuous signal, and a Kalman filter smooths the result.

## Evaluation

- The data is split **80% train / 10% validation / 10% test**, with the same random seed in every notebook, so all methods are compared on the same test windows.
- **Standard deviation per true rate** is the main metric: for each rate level, how much the denoised output fluctuates. Lower means less noise.
- RMSE, MAE and PSNR are also reported.
- **Computational cost:** each notebook measures the time and memory needed to denoise the test set.

## Results

The full results, including the standard deviation comparisons, denoising plots and computational cost of each method, are available in the [published paper](https://doi.org/10.1109/IATMSI64286.2025.10984574).

## Data

The RLG data used in the paper was collected from a ring laser gyroscope at ISRO's Inertial Systems Unit and is **confidential, so it is not included** in this repository.

To experiment with the notebooks, you can create a simulated dataset: generate step changes in angular rate (the paper uses 0, ±1, ±2, ±3, ±5, ±10, ±15, ±20, ±30, ±40 and ±60 °/s) and add the stochastic noise types typical of RLGs, such as quantization noise, white Gaussian noise (angle random walk), bias instability, rate random walk and rate ramp. Save it as `rlg.xlsx` with two columns:

| Column  | Description                            |
|---------|----------------------------------------|
| `Noise` | Noisy gyroscope reading (model input)  |
| `Label` | True angular rate (target)             |

**Results on simulated data will differ from those reported in the paper,** which were obtained on real RLG measurements.

## Repository structure

```
├── 01_static_pca.ipynb
├── 02_static_emd.ipynb
├── 03_static_unet.ipynb             # Model 1
├── 04_static_unet_emd.ipynb         # Model 2 (uses the trained Model 1)
├── 05_dynamic_kalman_filter.ipynb
├── 06_dynamic_unet.ipynb            # Model 3
├── 07_dynamic_unet_kalman.ipynb     # Model 4 (uses the trained Model 3)
└── README.md
```

## Getting started

### Requirements
- Python 3.9+
- PyTorch
- NumPy, pandas, scikit-learn, matplotlib, openpyxl
- EMD-signal (`PyEMD`), for the EMD notebooks

```bash
pip install torch numpy pandas scikit-learn matplotlib openpyxl EMD-signal
```

### Run
1. Clone this repository.
2. Place your data file `rlg.xlsx` in the same folder as the notebooks.
3. Open the notebooks in Jupyter or Google Colab and run all cells from top to bottom.

**Order matters for the hybrids:** run `03` before `04`, and `06` before `07`. The hybrid notebooks load the U-Net weights saved by those notebooks.

Training each U-Net takes 2000 + 2000 epochs; a GPU (for example on Google Colab) is recommended.

## Citation

If you use this work, please cite:

```bibtex
@inproceedings{kamath2025rlg,
  title     = {Denoising Ring Laser Gyroscope Data Using Deep Learning Model},
  author    = {Kamath, K. Sathvik and Nair, M. Lekshmi and Anish, G. S. and Nikhil, M. and Sivasankar, T.},
  booktitle = {2025 IEEE International Conference on Interdisciplinary Approaches in Technology and Management for Social Innovation (IATMSI)},
  year      = {2025},
  doi       = {10.1109/IATMSI64286.2025.10984574}
}
```

## Authors

K. Sathvik Kamath, M. Lekshmi Nair, Nikhil M. (College of Engineering Trivandrum), Anish G. S., T. Sivasankar (ISRO Inertial Systems Unit)

## Tech stack

Python · PyTorch · PyEMD · NumPy · pandas · scikit-learn · Matplotlib
