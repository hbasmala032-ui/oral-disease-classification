# # Oral Disease Classification Using CNN

An educational image-classification experiment using a CNN to classify
oral disease images into **six categories**.
> ⚠️ Not a clinical diagnosis system.

---

## Dataset & Preparation
- Source: Oral Diseases dataset (Kaggle, via `kagglehub`)
- 13,862 images found → removed 4,530 conflicting-label + 422 same-label
  duplicates (SHA-256) → **8,910 unique images**

| Class | Images |
|---|---|
| Calculus | 449 |
| Data caries | 1,754 |
| Gingivitis | 1,095 |
| Hypodontia | 1,215 |
| Mouth Ulcer | 2,563 |
| Tooth Discoloration | 1,834 |

## Methodology
- Split: 70% train (6,237) / 15% val (1,336) / 15% test (1,337)
- Input: RGB, 160×160, normalized to [0,1], batch 32
- CNN: 3 conv+pool blocks (32/64/128 filters) → flatten → dense(128) → softmax
- Augmentation + class weights + Adam + early stopping + LR reduction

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

## Conclusion
Best on **Hypodontia**, **Mouth Ulcer**, **Gingivitis**;
weakest on **Data caries** and **Tooth Discoloration**.
Results limited to this dataset/split; exact-byte dedup does not rule out
near-duplicates or patient overlap. Folder labels (e.g. `Data caries`)
should be verified before clinical interpretation.

## Files
- `Oral_Disease.ipynb` — full notebook
- `Oral_Disease_Report.pdf` — detailed report with all figures
