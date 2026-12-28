<h1 align="center">CohereAD</h1>

<p align="center"><strong>Coherent Explanation for Training-Free Few-Shot Multimodal Anomaly Detection</strong></p>

CohereAD finds defects using a few defect-free examples. One modality selects **where to look** for a reference. The other determines **how to reconstruct** the patch. RGB and surface normals then swap roles to check both appearance and geometry.

https://github.com/user-attachments/assets/9b1b89c9-e672-4b8d-a4e5-628d4d2544d1

<p align="center"><a href="https://github.com/Junhaocai27/CohereAD/raw/refs/heads/main/CohereAD_bidirectional_film.mp4">Download the original MP4</a> &nbsp;·&nbsp; 56 s &nbsp;·&nbsp; 1080p &nbsp;·&nbsp; 6.27 MB</p>

## What to watch for

Follow the blue and red markers on **Foam** from MVTec 3D-AD and **GummyBear** from EyeCandies. Blue marks a normal patch and red marks a defect. Both examples use four defect-free reference images.

| Time | What happens |
|:---|:---|
| **00:04** | **RGB → surface normals (SN).** Color and texture select candidate regions. The paired surface normals reconstruct the expected geometry. |
| **00:16** | **SN → RGB.** Geometry selects comparable surfaces. RGB similarity weights their features to reconstruct the expected appearance. |
| **00:27** | **Localization.** The two reconstruction errors add up at each patch. Compare the responses at the red and blue markers. |
| **00:37** | **Calibration.** Local and global checks adjust the image score while the pixel map stays fixed. |
| **00:47** | **Ablations.** Two controlled comparisons isolate the effects of reconstruction and score calibration. |

## Why use two directions?

A stain on a flat surface can resemble a shadow in a groove. Geometry helps the detector look for other flat surfaces first. Within those regions, color similarity still helps account for harmless variations in finish. Reversing the roles lets the detector test for unusual geometry as well.

A single frozen vision transformer encodes both inputs. **Cross-Modal Coupled Admission (CA)** selects reference regions, and **Calibrated Normal Reconstruction (CR)** combines their features. **Local–Global Consistency Calibration (LGC)** checks individual examples and the agreement between appearance and geometry across the object. No category-specific network training is required.

## Four-shot results in the video

Each cell shows mean image-level AUROC (%) across ten categories, before and after the indicated change to CohereAD-S.

| Comparison | MVTec 3D-AD | EyeCandies |
|:---|---:|---:|
| CA + CR | 87.82 → **90.39** | 79.90 → **84.26** |
| LGC | 84.61 → **91.67** | 83.29 → **84.57** |

The **CA + CR** comparison replaces same-modality matching with cross-modal reconstruction while LGC is off. The **LGC** comparison keeps CA + CR and the base score fixed, then enables calibration. The two rows use different scoring rules, so the gains are independent and cannot be added.
