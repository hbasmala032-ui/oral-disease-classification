# Oral Disease Classification Using CNN

**Prepared by:** Aya Khalad & Basmala Hesham

An educational image-classification experiment that uses a convolutional
neural network (CNN) to classify oral disease images into **six categories**.
> ⚠️ This is **not** a clinical diagnosis system.

---

## Dataset & Preparation
- Downloaded **Oral Diseases** dataset from Kaggle via `kagglehub`.
- Found **13,862** images; removed **4,530** conflicting-label duplicates
  and **422** same-label duplicates using **SHA-256** hashes.
- Final dataset: **8,910** unique images across 6 classes.

| Class | Images |
|---|---|
| Calculus | 449 |
| Data caries | 1,754 |
| Gingivitis | 1,095 |
| Hypodontia | 1,215 |
| Mouth Ulcer | 2,563 |
| Tooth Discoloration | 1,834 |

![Class distribution](images/class_distribution.png)

## Methodology
- Stratified split: **70% train (6,237)**, **15% val (1,336)**, **15% test (1,337)**.
- Images: RGB, resized to **160×160**, normalized to `[0,1]`, batch size **32**.
- **Baseline CNN:** 3 conv+max-pool blocks (32, 64, 128 filters) →
  flatten → dense(128) → softmax.
- Augmentation: horizontal flips, small rotations, zooms.
- Class weights for imbalance; Adam optimizer; sparse categorical cross-entropy.
- Early stopping (patience 5, restore best weights) + LR reduction on plateau.

## Results

| Metric | Value |
|---|---|
| Test accuracy | **84.59%** |
| Test loss | 0.4636 |
| Macro F1 | 0.8391 |
| Correct / Incorrect | 1,131 / 206 |

### Per-class metrics
| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Calculus | .72 | .81 | .76 | 67 |
| Data caries | .72 | .75 | .73 | 263 |
| Gingivitis | .88 | .92 | .90 | 164 |
| Hypodontia | .93 | .96 | .95 | 183 |
| Mouth Ulcer | .90 | .91 | .91 | 385 |
| Tooth Discoloration | .85 | .73 | .79 | 275 |

![Confusion matrix](images/confusion_matrix.png)

## Conclusion
The model performs best on **Hypodontia**, **Mouth Ulcer**, and **Gingivitis**,
and struggles most with **Data caries** and **Tooth Discoloration**
(confused with each other and with Mouth Ulcer).
Results are limited to the dataset and split used; exact-byte duplicate
removal does not rule out near-duplicates or patient overlap.
Folder-derived labels (e.g. `Data caries`) should be verified before
any clinical interpretation.

## Files
- `Oral_Disease.ipynb` — full notebook
- `Oral_Disease_Report.pdf` — detailed report
