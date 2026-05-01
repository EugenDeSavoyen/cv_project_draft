# Domain Shift in Computer Vision: CIFAR-10 Robustness Study

## 1. Motivation

Computer vision models are usually evaluated on data drawn from the same distribution as their training set. In real applications, this assumption often fails: images can be blurred, noisy, darker than expected, or captured with different sensors and lighting conditions. This project studies that problem as domain shift: the labels and task stay the same, but the input distribution changes.

The goal is to show that clean test accuracy is not enough to understand model reliability, and that simple mixed-domain training can improve robustness under shifted conditions.

## 2. Method

The project uses CIFAR-10 as the source dataset and creates synthetic target domains from the CIFAR-10 test images. The domains are clean images plus three corruption families at three severity levels: Gaussian blur, Gaussian noise, and dark/low-contrast images.

Three training strategies are compared:

1. **Clean training:** train only on clean CIFAR-10.
2. **Noise-specialized training:** train on `noise_L2` images.
3. **Mixed-domain training:** train on clean images plus mild `blur_L1`, `noise_L1`, and `dark_L1` images.

The model is a small convolutional neural network. Accuracy and macro F1 are reported for each train/test domain pair. In `FAST_MODE`, the notebook uses 15,000 training samples and 3,000 test samples to keep runtime reasonable.

## 3. Expected Results and Interpretation

The clean-trained model should establish the main domain-shift effect: performance is reasonable on clean CIFAR-10 but drops as corruption severity increases. Severe noise and darkness are expected to be the hardest domains.

The `noise_L2` model should demonstrate specialization. It should improve strongly on noisy test domains, especially `noise_L2`, but it may lose accuracy on clean images and unrelated corruptions such as blur or darkness.

The mixed-domain model should be the strongest compact robustness strategy. It is expected to improve average shifted-domain accuracy because it sees several mild distribution changes during training. If it also preserves clean accuracy, that supports the conclusion that mixed-domain training can improve robustness without a large clean-domain penalty.

## 4. Reproducibility

The notebook fixes the random seed, uses deterministic subset selection, and makes test-time noise deterministic per sample. All final CSV tables and plots are written to `outputs/`, including the combined `comparison_all_models.csv` table.

To reproduce the project, run `domains.ipynb` from top to bottom. The most important final artifacts are:

- `outputs/results_clean_to_domains.csv`
- `outputs/results_noise_l2_to_domains.csv`
- `outputs/results_mixed_to_domains.csv`
- `outputs/comparison_all_models.csv`
- `outputs/accuracy_by_domain_lines.png`
- `outputs/accuracy_heatmap.png`

## 5. Limitations

The target domains are synthetic corruptions rather than a separate real-world dataset. The CNN is deliberately small, so the absolute accuracy is not the main contribution. The project studies supervised robustness through data augmentation, not unsupervised domain adaptation. Finally, `FAST_MODE` results are subset-based and should be treated as course-project evidence rather than benchmark-grade numbers.

## 6. Conclusion

This project demonstrates a practical domain-shift pattern in computer vision: a classifier trained only on clean data can fail under realistic image corruptions. Training on one corrupted domain improves that domain but does not guarantee broad robustness. Mixed-domain training provides a simple and effective compromise, improving robustness across multiple shifted domains while keeping the experiment compact and reproducible.
