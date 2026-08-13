# Beyond Analogs: Diagnosing the Observational Limits of Retrieval-Based Cross-Basin Flood Forecasting

This repository contains the source code and reproducibility
materials for:

> Nguyen, N. V. "Beyond Analogs: Diagnosing the
> Observational Limits of Retrieval-Based Cross-Basin Flood Forecasting."
> Water Resources Research.

## Overview

This repository provides the code used for data preprocessing,
retrieval-based forecasting experiments, evaluation, and generation
of figures reported in the manuscript.
---
---

## Repository Structure

```directory
.
├── README.md                           # This documentation file
├── paper_CAMELS_US_v2.ipynb            # Consolidated, Colab-ready experimental notebook
```


---

## Getting Started

### 1. Running on Google Colab (Recommended)
The primary notebook `paper_CAMELS_US_v2.ipynb` is designed to run end-to-end on Google Colab. 
- Open the notebook in [Google Colab](https://colab.research.google.com/).
- Enable GPU acceleration: `Runtime > Change runtime type > Hardware accelerator > GPU`.
- Mount your Google Drive when prompted to store dataset files.
- Run the cells sequentially to download the CAMELS-US dataset, run diagnostics, train models, and plot results.

### 2. Local Environment Installation
If you prefer to run the code locally, ensure you have Python 3.9+ and install the required dependencies:

```bash
# Clone the repository
git clone
cd d-rapt-flood-forecasting

# Create and activate a conda environment
conda create -n drapt python=3.9 -y
conda activate drapt

# Install required python packages
pip install numpy pandas matplotlib seaborn scikit-learn scipy torch tqdm notebook
```

---

## Dataset Acquisition

The models are trained and evaluated on the NCAR **CAMELS-US** dataset (Catchment Attributes and Meteorology for Large-sample Studies). The notebook automatically downloads and extracts the public daily forcing and streamflow dataset (v1.2) using the high-speed utility `aria2`.

If downloading manually, retrieve the archive from the NCAR repository:
- URL: [NCAR CAMELS Dataset](https://ral.ucar.edu/solutions/products/camels)
- DOI: `10.5065/D6MW2F4D`
- Place the extracted folder under `basin_dataset_public_v1p2` in your designated data root.


---

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
