---

## Overview

A self-supervised contrastive learning pipeline for detecting pneumonia from chest X-rays, designed for settings where labeled data is scarce. The model learns visual representations from unlabeled images first, then uses a small labeled subset to train a classifier.

---

## Dataset

[Chest X-Ray Images (Pneumonia) — Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)

| Split | Purpose | Normal | Pneumonia |
|---|---|---|---|
| Train (original) | Contrastive learning | 1,341 | 3,875 |
| Test (original) | Classifier training | 234 | 390 |
| Val (original) | Final evaluation | 8 | 8 |

---

## Architecture

```
Image → Augmentation (×2) → ResNet-18 (frozen) → Projection Head → NT-Xent Loss
                                                         ↓
                                                   Classifier Head → Normal / Pneumonia
```

Three components:

1. **ResNet-18** — Pre-trained, frozen backbone for feature extraction
2. **Contrastive Model** — Learns image embeddings via self-supervised NT-Xent loss
3. **Classifier** — 3-layer MLP trained on labeled data using the frozen contrastive embeddings

---

## Results

| Metric | Normal | Pneumonia |
|---|---|---|
| Precision | 0.86 | 0.78 |
| Recall | 0.75 | 0.88 |
| F1-score | 0.80 | 0.82 |
| **Accuracy** | | **81.25%** |

An 81.25% accuracy is strong for a self-supervised approach with very limited labeled data.

---