# How Much to Unfreeze? Transfer Learning with MobileNetV2

The same 6-class scene-recognition task as my [CNN-from-scratch project](https://github.com/kd4greene/cnn-scene-classifier-from-scratch), now with **MobileNetV2 pretrained on ImageNet** and the full 14K-image dataset. The question: how much of the pretrained network should you retrain?

## Four fine-tuning strategies
| Strategy | Best validation accuracy |
|---|---|
| Frozen backbone, redesigned head (Dense 512 → 128, L2, 40% dropout) | 91.1% |
| Fully unfrozen backbone (LR 1e-5 to 3e-5) | 91.7% |
| **Unfreeze the last N layers** (N = 20, 40, 80) | **92.6%** |
| Unfreeze the last K convolutional blocks | 90.9% |

**Takeaway:** **partial unfreezing won.** Adapting only the top of the network kept the general visual features from ImageNet while specializing the task-specific layers. Training everything at once risked overwriting those features. Compared with the from-scratch CNN, pretrained features added about **13 points** of accuracy.

**Skills:** transfer learning · fine-tuning strategies · learning-rate control for pretrained models · MobileNetV2

<sub>Built for Advanced Machine Learning & AI (DX703), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026.</sub>
