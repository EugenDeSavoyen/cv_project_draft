# Domain Shift in Computer Vision

This course project studies domain shift on CIFAR-10 using synthetic image corruptions: blur, noise, and dark/low-contrast images.

## Files

- `domains.ipynb` - main reproducible notebook.
- `report.md` - short course-project report.
- `outputs/` - generated CSV tables and plots.
- `data/` - CIFAR-10 download/cache.

## How to Run

Open `domains.ipynb` and run all cells from top to bottom. The notebook uses `FAST_MODE=True` by default, with 15,000 training samples and 3,000 test samples, so it is suitable for local course-project iteration.

## Requirements

Python packages used by the notebook:

- numpy
- pandas
- matplotlib
- pillow
- torch
- torchvision
- scikit-learn
- jupyter / nbformat

## Outputs

The notebook regenerates final result files in `outputs/`, including:

- `history_clean_train.csv`
- `results_clean_to_domains.csv`
- `history_noise_l2_train.csv`
- `results_noise_l2_to_domains.csv`
- `history_mixed_train.csv`
- `results_mixed_to_domains.csv`
- `comparison_all_models.csv`
- `accuracy_by_domain_lines.png`
- `accuracy_heatmap.png`
