# 🛰️ SAR InSAR Coherence Correction Using Deep Learning

## 📌 Project Overview

This project focuses on **SAR (Synthetic Aperture Radar) coherence correction** using Deep Learning techniques, specifically a residual U-Net architecture implemented with PyTorch.

The model is trained on physically simulated Sentinel-1 InSAR data to learn and correct radar coherence distortions while preserving the underlying physical characteristics of the interferometric signal.

The simulation incorporates realistic InSAR physical parameters, including Single Look Complex (SLC) data, satellite baseline geometry, and Digital Elevation Models (DEM).

## 🎯 Objectives

- Develop a deep learning model for SAR coherence correction.
- Simulate realistic Sentinel-1 InSAR observations.
- Detect and correct different radar artefacts.
- Preserve spatial structures and interferometric information.
- Integrate physical constraints into the training process.

## 🛰️ Radar Configuration

| Parameter | Configuration |
|---|---|
| Satellite | Sentinel-1 |
| Radar Band | C-band |
| Wavelength | 5.6 cm |
| Input Data | Simulated InSAR data |
| Simulation | Physical InSAR simulation |
| DEM | Digital Elevation Model |
| SLC | Single Look Complex |

## 🧠 Deep Learning Architecture

The proposed model is based on a **Residual U-Net** architecture.

U-Net combines:
- Encoder: extracts spatial features at different scales.
- Bottleneck: learns complex representations.
- Decoder: reconstructs corrected coherence maps.
- Skip connections: preserve spatial information.
- Residual connections: facilitate learning corrections.

## ⚠️ Simulated Radar Artefacts

The simulation reproduces several types of radar distortions:

1. **Overestimation:** artificially increased coherence values.
2. **RFI (Radio Frequency Interference):** interference affecting radar observations.
3. **Edge Ringing:** unwanted oscillations near image boundaries.
4. **Noise Bias:** systematic distortion caused by noise.

## 📉 Composite Loss Function

A composite loss function is designed to improve correction quality while preserving physical consistency.

The loss combines:

- **MSE Loss:** measures the difference between predicted and reference coherence.
- **Gradient Loss:** preserves spatial structures and transitions.
- **Range Loss:** constrains the predicted coherence values to the expected range.
- **Physical Constraint Loss:** encourages physically consistent predictions.

The overall objective is:

\[
L_{total} =
L_{MSE} + L_{gradient} +
L_{range} + L_{physical}
\]

The individual loss terms can be weighted according to the training configuration.

## 🛠️ Technologies Used

- Python
- PyTorch
- NumPy
- Matplotlib
- SciPy
- Google Colab
- CUDA / NVIDIA GPU

## 🚀 Execution

The project can be executed using Google Colab.

### Step 1: Open Google Colab

https://colab.research.google.com/

### Step 2: Enable GPU

Navigate to:

`Runtime → Change runtime type → T4 GPU`

### Step 3: Load the project

Upload the notebook or clone the GitHub repository.

### Step 4: Execute the training pipeline

Run the cells in order to:
1. Generate simulated InSAR data.
2. Build the training dataset.
3. Initialize the residual U-Net.
4. Train the model using the composite loss.
5. Evaluate the correction results.
6. Visualize the predicted coherence maps.

## 📊 Expected Outputs

The project aims to produce:

- Simulated noisy coherence maps.
- Corrected coherence maps.
- Comparison between reference and predicted results.
- Training and validation loss curves.
- Quantitative evaluation of correction performance.

## 📁 Project Structure

```text
SAR-Coherence-Correction/
│
├── README.md
├── .gitignore
│
├── notebooks/
│   └── SAR_Coherence_Correction.ipynb
│
├── src/
│   ├── model.py
│   ├── simulation.py
│   ├── loss.py
│   └── train.py
│
├── results/
│
└── requirements.txt
```

*Adapt this structure to the actual organization of your project.*

## 🔬 Scientific Approach

This project combines deep learning with radar signal processing principles. Rather than relying exclusively on data-driven learning, it incorporates physical InSAR simulation and physical consistency constraints into the training objective.

The main goal is to investigate the potential of physics-informed deep learning for improving SAR coherence estimation.

## 👩‍💻 Author

Developed as a Deep Learning and Radar Remote Sensing project.

**Framework:** PyTorch  
**Application:** SAR / InSAR Processing  
**Model:** Residual U-Net

---

*Note: The model is trained on simulated data. Its performance on real Sentinel-1 observations requires separate validation.*