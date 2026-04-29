# Detecting and counting trees from satellite images

This project implements a density map based method for dense object counting, specifically applied to tree counting in aerial images.

**Paper:** [https://urn.fi/URN:NBN:fi:oulu-202503132017](https://urn.fi/URN:NBN:fi:oulu-202503132017)

**Pretrained models (.tar files):** [https://zenodo.org/records/14274482](https://zenodo.org/records/14274482)

## Method Overview

As stated in the paper, this project consists of three phases, each building on the previous one:

- **Phase 1 & 2** use "static" kernels, where the standard deviation (sigma) is fixed.
- **Phase 3** introduces an "adaptive" model, where the standard deviation becomes a learnable parameter. This generally improves detection performance, with a slight trade-off in counting accuracy compared to Phase 2.

Both model variants are implemented in the `utils/` directory (`static.py` and `adaptive.py`). To switch between them, modify the model selection in `train.py`.

## Features

- U-Net architecture for density map prediction
- Density Map Generation (DMG) model for ground truth generation
- Static and adaptive kernel variants
- Supports training, validation, and testing phases
- Visualization tools for density maps

## Installation & Setup

Run the setup script:

```bash
sh ./startup.sh
```

This script will:

- Create and activate a virtual environment
- Install all required packages
- Download the Yosemite Tree Dataset
- Preprocess the dataset

## Dataset Preparation

The Yosemite dataset is used with three sub-image sizes: 320×320 for training, and 960×960 and 4800×4800 for evaluation.

1. Download the dataset:

   ```bash
   gdown --folder https://drive.google.com/drive/folders/1NWAqslICPoTS8OvT8zosI0R7cmsl6x9j -O ./data
   ```

2. Preprocess the dataset (example for 320×320):

   ```bash
   python utils/preprocess_dataset.py --subimage_size 320 --save_dir ./processed_data_320
   ```

## Pretrained Models

Pretrained models are available on [Zenodo](https://zenodo.org/records/14274482). The correct checkpoint mappings are:

| Phase   | Checkpoint                 |
| ------- | -------------------------- |
| Phase 1 | `checkpoint_epoch_484.tar` |
| Phase 2 | `checkpoint_epoch_510.tar` |
| Phase 3 | `checkpoint_epoch_471.tar` |

Place each model in its own directory at the project root:

```
./phase_1/checkpoint_epoch_484.tar
./phase_2/checkpoint_epoch_510.tar
./phase_3/checkpoint_epoch_471.tar
```

## Training

To train the model:

```bash
python train.py
```

You can override config parameters using command-line arguments:

```bash
python train.py --override data_dir=./new_data_path lr=1e-4
```

## Testing

To evaluate a model:

```bash
python test.py --model_dir ./phase_3 --data_dir ./processed_data_320
```

## Visualization

To visualize density maps:

```bash
python visualizer.py --model_dir ./phase_3 --data_dir ./processed_data_320
```

## Configuration

The `config.json` file contains all the hyperparameters and settings for the model. You can modify this file to change the model's behavior.

## Project Structure

- `models/`: Contains the U-Net and DMG model implementations
- `datasets/`: Includes the TreeCountingDataset class
- `utils/`: Helper functions and classes for training and evaluation
  - `static.py`: Static kernel model variant
  - `adaptive.py`: Adaptive kernel model variant
- `train.py`: Main script for training the model
- `test.py`: Script for evaluating the model on the test set
- `visualizer.py`: Script for visualizing density maps
