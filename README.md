# CT Simulation and Image Processing Pipeline

## Overview
This project implements a complete CT imaging pipeline including simulation, reconstruction, post-processing and evaluation. The system is designed for experimentation with medical imaging workflows and objective image quality optimization.

The project consists of two main components:
- CT projection simulation using GATE
- CT image processing and evaluation software

---

## Features
- CT projection simulation (GATE)
- Multiple reconstruction methods (FBP, SART, ASDPOCS, etc.)
- Image post-processing (denoising, sharpening, gamma correction)
- Automated parameter optimization
- Objective image quality evaluation (SSIM, PSNR, MSE, NCC)
- Reproducible experiments with sample data

---

## Technologies
- Python
- OpenCV
- NumPy, SciPy
- SimpleITK
- Pandas
- LEAP-CT
- GATE (Linux)

---

## Project Structure
/simulation # GATE simulation scripts
/processing # Reconstruction and post-processing
/parameters # JSON configuration files
/sample_data # Example projection data
/results # Example outputs

---

## Requirements

### 1. Simulation (GATE)
- Linux OS
- GATE 10: https://github.com/OpenGATE/opengate
- Python 3.x
- Python libraries: numpy, scipy

### 2. Processing Software
- Python 3.8+
- Required libraries: numpy, scipy, SimpleITK, pandas, opencv-python, scikit-image
- LEAP-CT: https://github.com/LLNL/LEAP/wiki/Installing-and-Using-LEAP

---

## Usage

### Quick Start (with sample data)
python main.py result gate clean.mhd noisy.mhd

---

## Simulation (GATE)

Run simulation: python3 simulation.py 140 1e7 result
Parameters:
- `140` → source energy (keV)
- `1e7` → particles per time step (recommended: 1e5–1e7)
- `result` → output directory

Output:
- `projection.mhd`
- `projection.raw`

---

## Processing

The processing software requires a `parameters` folder with configuration files:

- `reconstruction_parameters.json`
- `parameter_ranges.json`
- `delta_ranges.json`

---

### Processing Modes

#### 1. External projection data

python main.py result gate clean.mhd noisy.mhd

#### 2. LEAP-CT generated data

python main.py result leap 50000 artefact

Parameters:
- `result` → output directory
- `gate / leap` → processing mode
- `50000` → noise level (Poisson noise, lower = more noise)

---

## Output Structure
/result
/original # clean reconstruction
/reconstructed # noisy reconstructions
/post_processed # processed results
best_deltas.txt # best reconstruction parameters
log.txt # execution log

Each reconstruction includes:
- CT images (.mhd)
- Evaluation metrics (CSV)

---

## Parameters

### reconstruction_parameters.json
Defines CT geometry and reconstruction setup:
- detector size, pixel spacing
- number of angles
- SOD / SDD distances
- slice configuration

---

### parameter_ranges.json
Defines search space for post-processing:
- bilateral filter parameters
- sharpening strength
- gamma correction

---

### delta_ranges.json
Defines reconstruction filter strengths.

---

## Results

The repository includes:
- Sample projection data
- Reconstructed CT images
- Post-processed outputs
- Evaluation metrics

Image quality improvements (e.g. SSIM) can reach ~15% depending on parameters.

---

## Notes
- Computationally intensive
- Designed for research and experimentation
- Parameter tuning significantly affects results

---

## Additional Resources
Full dataset and results:
https://drive.google.com/drive/folders/14xAFBqHkb4R41MbesTjC_3_lEXfi3bC7

---

## Author
Tamás Torma
