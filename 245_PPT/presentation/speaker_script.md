# Speaker Script — CVIP 2026, Paper 245

This script follows the 14-slide main talk. Slides 15–19 are technical backups; slide 20 lists selected references. It is written as speaker prompts rather than a fixed-duration script; the conference presentation length was not supplied.

## 1. Title

Good morning/afternoon. I’m Harison Viju, presenting joint work with Madhu S. Nair from CUSAT. We study road damage detection on RDD2022 and ask how a set of complementary detectors can be combined without treating every damage class the same way.

## 2. Why one detector is not enough

RDD2022 has four damage categories with very different shapes: long, thin longitudinal cracks; transverse cracks; branching alligator damage; and compact potholes. A single YOLO11m checkpoint gives 64.11% mAP@50, but our premise is that different models may offer useful strengths for different morphologies.

## 3. A three-stage strategy

Our approach has three stages. First, we make three specialist variants by inserting geometry- or attention-aware modules into a common YOLO11m. Second, class-wise Weighted Box Fusion selects model sources, weights, and overlap thresholds per class. Third, a learned scorer re-ranks the fused boxes.

## 4. Data and evaluation protocol

We use the 23,767-image RDD2022 collection, with 16,650 training, 4,722 validation, and 2,395 held-out test images after the paper’s annotation filtering. The same COCO evaluation protocol is applied to all methods. Models are fine-tuned at 640 pixels; test evaluation uses 768-pixel inference with three-scale and horizontal-flip TTA.

## 5. Specialists: geometry-aware modules

GatedDyHead contributes scale-, spatial-, and task-aware attention at P3 through P5. HyperPatch-L10 applies Poincaré-distance attention to a compact 25-token representation at the backbone bottleneck. CrackSurgeon-OSPA adds horizontal, vertical, and diagonal context at P3 and P4. All use ReZero residual gates initialized near zero so pretrained features dominate initially. Individually, only OSPA exceeds baseline mAP@50, by 0.27 points; the other specialists are useful in the ensemble despite lower standalone scores.

## 6. C-WBF routing

C-WBF chooses a source set, source weights, and an IoU threshold for each class using validation search. D00, D10, and D20 use all four sources; D40 leaves out CrackSurgeon. The low skip-box threshold of 0.001 retains borderline candidates so cross-model agreement can support true positives that a stricter pre-fusion filter might discard.

## 7. Recalibration

The merged detection pool is described with 20 box-level features, including geometry, source confidence and class information. AMCRNet is a three-layer MLP; PMCNet is an XGBoost classifier using the identical features. Both are trained on training-set fused predictions only; validation data selects blending settings before test evaluation. The task is to estimate whether a detection is a true positive and use that score to re-rank boxes.

## 8. Overall test results

The YOLO11m baseline reaches 64.11% mAP@50 and 31.64% mAP@50:95. C-WBF alone increases these to 66.29% and 33.46%. Re-scoring gives a further, smaller improvement: PMCNet has the highest point estimates at 66.43% and 33.51%, or +2.32 percentage points mAP@50 over baseline.

## 9. Prior-work comparison

This table uses the manuscript’s unified re-evaluation of prior detectors on the held-out RDD2022 test split, with the same image size, test-time augmentation, and COCO metrics. Under that protocol, C-WBF and both re-scoring variants exceed the listed published methods. This avoids comparing reported numbers from different splits, datasets, or class taxonomies as if they were directly equivalent.

## 10. Per-class results

The class-wise view shows gains for all four categories when comparing C-WBF plus PMCNet with the baseline. The mAP@50 improvements are 2.13 points for D00, 2.80 for D10, 2.48 for D20, and 1.89 for D40. This is consistent with the goal of routing complementary model evidence by class rather than applying one uniform fusion setup.

## 11. Qualitative detections

This is a representative example from the manuscript, with ground truth and outputs from the baseline, fusion, and the two re-scoring variants. Treat it as an illustration, not as a substitute for the full test-set metrics; the quantitative evaluation uses all 2,395 test images.

## 12. Statistical and calibration interpretation

Paired image-level bootstrap intervals for both re-scoring variants exclude zero for mAP@50 improvement over baseline. However, the difference between PMCNet and AMCRNet is not statistically significant under the reported interval. Also, these are ranking-oriented re-scorers, not probability calibrators: test ECE increases from 0.0050 at baseline to 0.0636 for AMCRNet and 0.0619 for PMCNet.

## 13. Latency trade-off

The four-detector ensemble reaches 66.29% mAP@50 at 748.5 milliseconds per image under the specified P100 test setup; the re-scoring pipelines take 790.3 to 813.9 milliseconds. A two-detector baseline-plus-OSPA option gives 65.09% at 394.0 milliseconds, capturing some of the gain at about half the four-detector latency. Deployment choice therefore depends on the latency budget.

## 14. Takeaways

The main result is that complementary specialists can be more valuable as a routed ensemble than as standalone detectors. C-WBF provides most of the improvement; post-fusion re-scoring adds a smaller increment. The best result is 66.43% mAP@50, with explicit trade-offs in runtime and probability calibration. Thank you; I’m happy to take questions.

## Backup slides

- **C-WBF weights:** Share the complete validation-selected class routing settings if asked about the exact model weights and thresholds.
- **Controlled design checks:** Clarify that the HyperPatch layer-location comparison and the skip-box/OSPA-routing ablations are validation-set results, not test-set gains.
- **Calibration metrics:** Use this table when asked why improved AP does not mean calibrated confidence; calibration is left as future work in the manuscript.
- **Confusion analysis:** The included row-normalised matrices use Hungarian matching at IoU ≥ 0.50.
- **Individual specialist results:** Use this table to discuss precision/recall/F1 trade-offs and why standalone accuracy is not the sole test of ensemble utility.

- **Selected references:** Provide pointers to the dataset, detector, attention, fusion, hyperbolic embedding, and boosting methods.