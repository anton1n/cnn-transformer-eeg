# cnn-transformer-eeg
CNN-Transformer for cross-subject EEG motor imagery classification. 80.8% LOSO accuracy on PhysioNet (109 subjects), above the CCST baseline. Fine-tunes from just 4 calibration trials via layer-wise freezing of a 130-param head.

Paper: [EEGTCNet: A CNN-Transformer Architecture with Layer-wise Fine-Tuning for Cross-Subject EEG Motor Imagery Classification](https://doi.org/10.1016/j.procs.2026.10.265) (KES 2026, Procedia Computer Science 292).
