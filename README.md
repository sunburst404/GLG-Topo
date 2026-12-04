# GLG-Topo

**Drawing-level graph reconstruction from high-resolution P&IDs**

GLG-Topo turns piping and instrumentation diagrams (P&IDs) into graphs of components, crossing nodes, and direct solid or non-solid connections. The benchmark includes original drawings of **5,250 × 4,080** and **7,000 × 4,500 pixels** (about **21–32 megapixels**). Overlapping detector tiles preserve fine symbols and line details, while a single graph represents connections across the entire drawing.

![A high-resolution P&ID, a zoomed-in example with predicted nodes and edges, and an illustration of the full-drawing graph](assets/task.png)

*Left: input drawing. Upper right: local node and relation predictions. Lower right: illustration of the drawing-level topology.*

## How it works

![GLG-Topo architecture with tile-wise detection, node consolidation, global–local fusion, sparse attention, and drawing-level relation scoring](assets/framework.png)

1. **Detect locally and consolidate globally.** A detector processes overlapping 1,024 × 1,024 crops at native image scale. Detections are mapped to original-image coordinates and consolidated into one drawing-level node set.
2. **Align local detail with global context.** The model samples features from a resized whole-drawing view at the locations of the consolidated nodes and fuses them with local detector features.
3. **Refine nodes and score relations.** Geometry-guided sparse relation modeling (GSRM) uses learned proposals to select interaction neighbors and geometry to guide attention. The final classifier scores all unordered node pairs, including pairs spanning detector tiles.

## Predictions on full drawings

Blue boxes mark predicted components, and blue circles mark predicted crossing nodes. Green solid and dashed overlays indicate predicted solid and non-solid relations, respectively. Select a preview to inspect the full-resolution PNG.

[![Predicted graph over a full Dataset-P&ID drawing](assets/full-drawing-1-preview.png)](assets/full-drawing-1.png)

*Dataset-P&ID example · 5,250 × 4,080 pixels.*

[![Predicted graph over a full PID2Graph Synthetic drawing](assets/full-drawing-2-preview.png)](assets/full-drawing-2.png)

*PID2Graph Synthetic example · 7,000 × 4,500 pixels.*

![Cross-tile detail showing a vertical predicted connection through the blue-shaded overlap between detector windows](assets/cross-tile.png)

*Cross-tile detail. The green vertical connection on the left joins nodes above and below the blue-shaded overlap.*

## Data and results

We use two public synthetic P&ID sources distributed through [PID2Graph](https://zenodo.org/records/14803338): **Dataset-P&ID** (from Digitize-PID) and **PID2Graph Synthetic**. The evaluation uses 88 full test drawings (50 from Dataset-P&ID and 38 from PID2Graph Synthetic). Relation mAP averages the 101-point AP for solid and non-solid relations. R@R evaluates recall using each drawing's ground-truth relation count as its prediction budget.

### Image-to-graph baselines

All methods below detect nodes from images and are evaluated on the reconstructed drawing-level graphs. Results are percentages. The GLG-Topo row reports the mean ± sample standard deviation across five relation-training runs with a fixed detector. Each baseline uses one checkpoint.

| Method | Node mAP | Relation mAP | R@R | F1 |
| --- | ---: | ---: | ---: | ---: |
| YOLO26m + CV | 99.09 | 62.45 | 84.87 | 79.94 |
| Graph R-CNN | 98.89 | 84.75 | 90.50 | 91.44 |
| SGTR | 98.77 | 82.63 | 88.57 | 88.83 |
| RelationFormer | 98.47 | 87.80 | 90.73 | 93.62 |
| RelTR | 97.72 | 85.08 | 89.28 | 91.50 |
| EGTR | 97.88 | 86.35 | 89.65 | 91.86 |
| **GLG-Topo** | 98.75 | **91.81 ± 0.24** | **94.39 ± 0.24** | **94.47 ± 0.22** |

### API models given ground-truth nodes

In this exploratory comparison on the same 88 drawings, each API model receives a drawing marked with ground-truth nodes and a list of their IDs, classes, and locations. It predicts typed connections between the supplied nodes. The API requests use original-size Dataset-P&ID images and half-size PID2Graph Synthetic images. Ground-truth edges are used only for evaluation. The GLG-Topo reference uses a single run (seed 42) of the image-to-graph pipeline with model-detected nodes.

| Model | Node input | Relation mAP (%) | Solid AP (%) | Non-solid AP (%) | R@R (%) |
| --- | --- | ---: | ---: | ---: | ---: |
| Qwen4-Max | Ground-truth nodes | 71.84 | 87.22 | 56.47 | 88.86 |
| GPT-6.1 Sol | Ground-truth nodes | 58.26 | 66.86 | 49.67 | 68.07 |
| Kimi K2.6 | Ground-truth nodes | 16.52 | 31.56 | 1.47 | 47.97 |
| DeepSeek Flash | Ground-truth nodes | 12.71 | 24.05 | 1.38 | 40.31 |
| **GLG-Topo (image-to-graph reference)** | **Model-detected nodes** | **91.43** | **95.60** | **87.26** | **94.14** |

## Availability and license

This repository contains the method overview, figures, and selected results. The training and inference code and model weights are currently private.

The public showcase materials are licensed under [CC BY-SA 4.0](LICENSE). See [Attribution](ATTRIBUTION.md) for the source drawings, credits, and changes made to the figures.
