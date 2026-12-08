# Awesome-TTT-in-Vision [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/Jasloft/Awesome-TTT-in-Vision)

A curated list of papers and resources on **Test-Time Training (TTT) in Computer Vision**.

This repository focuses on visual Test-Time Training, especially papers related to **ViT³: Unlocking Test-Time Training in Vision**, visual TTT backbones, and TTT-based applications in image, video, medical vision, and 3D vision.

Contributions are welcome. Please feel free to open an issue or pull request if you find missing papers or useful resources.

ViT³: [![Star](https://img.shields.io/github/stars/LeapLabTHU/ViTTT.svg?style=social\&label=Star)](https://github.com/LeapLabTHU/ViTTT) [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2512.01643)

TTT Layers: [![Star](https://img.shields.io/github/stars/test-time-training/ttt-lm-pytorch.svg?style=social\&label=Star)](https://github.com/test-time-training/ttt-lm-pytorch) [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2407.04620)

## Table of Contents

* [Core Paper](#core-paper)
* [Papers Citing ViT³](#papers-citing-vit³)
* [Related TTT in Vision](#related-ttt-in-vision)

  * [Vision Backbone](#vision-backbone)
  * [Visual Robustness and Adaptation](#visual-robustness-and-adaptation)
  * [Image Restoration](#image-restoration)
  * [Image Segmentation](#image-segmentation)
  * [Remote Sensing](#remote-sensing)
  * [Video Generation and Understanding](#video-generation-and-understanding)
  * [Medical Vision](#medical-vision)
  * [3D Vision and Reconstruction](#3d-vision-and-reconstruction)
  * [Vision-Language and Spatial Intelligence](#vision-language-and-spatial-intelligence)
* [Foundations](#foundations)

## Core Paper

| Title                                        | Venue / Year   | Code                                                                                                                              | Link                                                                                        |
| :------------------------------------------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| ViT³: Unlocking Test-Time Training in Vision | CVPR 2026 Oral | [![Star](https://img.shields.io/github/stars/LeapLabTHU/ViTTT.svg?style=social\&label=Star)](https://github.com/LeapLabTHU/ViTTT) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2512.01643) |

## Papers Citing ViT³

> This section collects papers that cite or closely follow **ViT³: Unlocking Test-Time Training in Vision**. The list is based on Google Scholar citation results and will be updated regularly.

| Title                                                                                       | Area                                  | Venue / Year | Code                                                                                                                                                        | Link                                                                                        |
| :------------------------------------------------------------------------------------------ | :------------------------------------ | :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| VGG-T³: Offline Feed-Forward 3D Reconstruction at Scale                                     | 3D Reconstruction                     | CVPR 2026    | [![Star](https://img.shields.io/github/stars/nv-dvl/vgg-ttt.svg?style=social\&label=Star)](https://github.com/nv-dvl/vgg-ttt)                               | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2602.23361) |
| Test-Time Training with KV Binding Is Secretly Linear Attention                             | TTT Theory / Linear Attention         | arXiv 2026   | [![Star](https://img.shields.io/github/stars/nv-tlabs/tttla.svg?style=social\&label=Star)](https://github.com/nv-tlabs/tttla)                               | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2602.21204) |
| Vision-TTT: Efficient and Expressive Visual Representation Learning with Test-Time Training | Vision Backbone                       | arXiv 2026   | N/A                                    | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2603.00518) |
| Linearizing Vision Transformer with Test-Time Training                                      | Vision Backbone / Efficient Attention | arXiv 2026   | [![Star](https://img.shields.io/github/stars/LeapLabTHU/Transformer-to-TTT.svg?style=social\&label=Star)](https://github.com/LeapLabTHU/Transformer-to-TTT) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2605.02772) |
| MiTA Attention: Efficient Fast-Weight Scaling via a Mixture of Top-k Activations            | Efficient Attention / Vision          | arXiv 2026   | [![Star](https://img.shields.io/github/stars/QishuaiWen/MiTA.svg?style=social\&label=Star)](https://github.com/QishuaiWen/MiTA)                             | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2602.01219) |
| U-TTT: Towards Generalizable PET Image Denoising via Test-Time Training                     | Medical Image Restoration             | arXiv 2026   | [![Star](https://img.shields.io/github/stars/Yaziwel/U-TTT.svg?style=social\&label=Star)](https://github.com/Yaziwel/U-TTT)                                 | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2606.11032) |
| Spectral-spatial vision test-time training for hyperspectral image classification | Hyperspectral Image Classification | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2611.02364) |
| ChangeT³: Evaluating Vision Test-Time Training for Remote Sensing Change Detection | Remote Sensing Change Detection | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.15813) |
| TTTIR: Unlocking Instance-Specific State Evolution via Test-Time Training for Image Restoration | Image Restoration | arXiv 2026 | [![Star](https://img.shields.io/github/stars/Elysiaaaaaaaa/TTTIR.svg?style=social\&label=Star)](https://github.com/Elysiaaaaaaaa/TTTIR) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2609.26151) |
| Efficient Multi-modal Video Fusion Network with Dynamic Region-Guided Temporal Interaction | Multi-modal Video Fusion | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.34765) |
| TTT in VLA Models: Exploring Training with Human Demonstrations | Vision-Language-Action | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.32094) |
| RoboTTT: Context Scaling for Robot Policies | Vision-Language-Action | arXiv 2026 | [Project](https://research.nvidia.com/labs/gear/robottt/) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2607.15275) |

## Related TTT in Vision

### Vision Backbone

| Title                                                                                       | Venue / Year   | Code                                                                                                                                                        | Link                                                                                        |
| :------------------------------------------------------------------------------------------ | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| ViT³: Unlocking Test-Time Training in Vision                                                | CVPR 2026 Oral | [![Star](https://img.shields.io/github/stars/LeapLabTHU/ViTTT.svg?style=social\&label=Star)](https://github.com/LeapLabTHU/ViTTT)                           | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2512.01643) |
| Vision-TTT: Efficient and Expressive Visual Representation Learning with Test-Time Training | arXiv 2026     | N/A                                  | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2603.00518) |
| Linearizing Vision Transformer with Test-Time Training                                      | arXiv 2026     | [![Star](https://img.shields.io/github/stars/LeapLabTHU/Transformer-to-TTT.svg?style=social\&label=Star)](https://github.com/LeapLabTHU/Transformer-to-TTT) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2605.02772) |
| AU-TTT: Vision Test-Time Training model for Facial Action Unit Detection                    | ICME 2025      | N/A                                                                                                                                                         | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2503.23450) |

### Visual Robustness and Adaptation

| Title                                       | Venue / Year | Code                                                                                                                                                                          | Link                                                                                        |
| :------------------------------------------ | :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| Test-Time Training with Masked Autoencoders | NeurIPS 2022 | [![Star](https://img.shields.io/github/stars/yossigandelsman/test_time_training_mae.svg?style=social\&label=Star)](https://github.com/yossigandelsman/test_time_training_mae) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2209.07522) |

### Image Restoration

| Title                                                                                    | Venue / Year | Code                                                                                                                                        | Link                                                                                                                                                                                                  |
| :--------------------------------------------------------------------------------------- | :----------- | :------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TTT-MIM: Test-Time Training with Masked Image Modeling for Denoising Distribution Shifts | ECCV 2024    | [![Star](https://img.shields.io/github/stars/MLI-lab/TTT_Denoising.svg?style=social\&label=Star)](https://github.com/MLI-lab/TTT_Denoising) | [![PDF](https://img.shields.io/badge/PDF-ECCV-blue)](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/01921.pdf)                                                                              |
| Towards Multi-Domain Single Image Dehazing via Test-Time Training                        | CVPR 2022    | N/A                                                                                                                                         | [![PDF](https://img.shields.io/badge/PDF-CVPR-blue)](https://openaccess.thecvf.com/content/CVPR2022/papers/Liu_Towards_Multi-Domain_Single_Image_Dehazing_via_Test-Time_Training_CVPR_2022_paper.pdf) |
| TTTIR: Unlocking Instance-Specific State Evolution via Test-Time Training for Image Restoration | arXiv 2026 | [![Star](https://img.shields.io/github/stars/Elysiaaaaaaaa/TTTIR.svg?style=social\&label=Star)](https://github.com/Elysiaaaaaaaa/TTTIR) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2609.26151) |

### Image Segmentation

| Title                                                                                                                       | Venue / Year | Code                                                                                                                                  | Link                                                                                        |
| :-------------------------------------------------------------------------------------------------------------------------- | :----------- | :------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------ |
| SAM-TTT: Segment Anything Model via Reverse Parameter Configuration and Test-Time Training for Camouflaged Object Detection | arXiv 2025   | [![Star](https://img.shields.io/github/stars/guobaoxiao/SAM-TTT.svg?style=social\&label=Star)](https://github.com/guobaoxiao/SAM-TTT) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2509.11884) |
| Depth-aware Test-Time Training for Zero-shot Video Object Segmentation                                                      | CVPR 2024    | [![Star](https://img.shields.io/github/stars/NiFangBaAGe/DATTT.svg?style=social\&label=Star)](https://github.com/NiFangBaAGe/DATTT)   | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2403.04258) |

### Remote Sensing

| Title | Venue / Year | Code | Link |
| :---- | :----------- | :--- | :--- |
| Spectral-spatial vision test-time training for hyperspectral image classification | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2611.02364) |
| ChangeT³: Evaluating Vision Test-Time Training for Remote Sensing Change Detection | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.15813) |
| MMEarth-Bench: Global Model Adaptation via Multimodal Test-Time Training | ECCV 2026 | [![Star](https://img.shields.io/github/stars/lgordon99/mmearth-bench.svg?style=social\&label=Star)](https://github.com/lgordon99/mmearth-bench) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2602.06285) |

### Video Generation and Understanding

| Title                                                                               | Venue / Year | Code                                                                                                                                                              | Link                                                                                        |
| :---------------------------------------------------------------------------------- | :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| One-Minute Video Generation with Test-Time Training                                 | CVPR 2025    | [![Star](https://img.shields.io/github/stars/test-time-training/ttt-video-dit.svg?style=social\&label=Star)](https://github.com/test-time-training/ttt-video-dit) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2504.05298) |
| Test-Time Training on Video Streams                                                 | JMLR 2025    | [![Star](https://img.shields.io/github/stars/test-time-training/ttt-video.svg?style=social\&label=Star)](https://github.com/test-time-training/ttt-video)         | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2307.05014) |
| CustomTTT: Motion and Appearance Customized Video Generation via Test-Time Training | AAAI 2025    | [![Star](https://img.shields.io/github/stars/rongpiking/customttt.svg?style=social\&label=Star)](https://github.com/rongpiking/customttt)                         | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2412.15646) |
| Efficient Multi-modal Video Fusion Network with Dynamic Region-Guided Temporal Interaction | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.34765) |
| Memory Internalization via Test-Time Training for Long-Video Understanding | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.26910) |
| World-T3: Test-Time Training as Persistent Memory for Real-Time Video World Models | arXiv 2026 | [Project](https://adreamwu.github.io/World-T3/) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.17434) |
| LongVU-TTT: Causal Test-Time Training for Visual Resampling in Long Video Understanding | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2608.25729) |
| Forget, Anticipate and Adapt: Test Time Training for Long Videos | ECCV 2026 | [![Star](https://img.shields.io/github/stars/rajatmodi62/ffn.svg?style=social\&label=Star)](https://github.com/rajatmodi62/ffn) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2606.26515) |

### Medical Vision

| Title                                                                                      | Venue / Year | Code                                                                                                                                          | Link                                                                                        |
| :----------------------------------------------------------------------------------------- | :----------- | :-------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| Med-TTT: Vision Test-Time Training model for Medical Image Segmentation                    | arXiv 2024   | [![Star](https://img.shields.io/github/stars/Jiashu-Xu/Med-TTT.svg?style=social\&label=Star)](https://github.com/Jiashu-Xu/Med-TTT)           | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2410.02523) |
| TTT-UNet: Enhancing U-Net with Test-Time Training Layers for Biomedical Image Segmentation | arXiv 2024   | [![Star](https://img.shields.io/github/stars/rongzhou7/TTT-Unet.svg?style=social\&label=Star)](https://github.com/rongzhou7/TTT-Unet)         | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2409.11299) |
| Test Time Training for 4D Medical Image Interpolation                                      | arXiv 2025   | [![Star](https://img.shields.io/github/stars/ChaosTheProducer/TTT4D.svg?style=social\&label=Star)](https://github.com/ChaosTheProducer/TTT4D) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2502.02341) |
| U-TTT: Towards Generalizable PET Image Denoising via Test-Time Training                    | arXiv 2026   | [![Star](https://img.shields.io/github/stars/Yaziwel/U-TTT.svg?style=social\&label=Star)](https://github.com/Yaziwel/U-TTT)                   | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2606.11032) |
| LeCor: Learning to Be Corrected by Meta-Learned Test-Time Training for Interactive 3D Lung-Tumour Segmentation | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2609.09477) |

### 3D Vision and Reconstruction

| Title                                                                            | Venue / Year        | Code                                                                                                                                | Link                                                                                        |
| :------------------------------------------------------------------------------- | :------------------ | :---------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| VGG-T³: Offline Feed-Forward 3D Reconstruction at Scale                          | CVPR 2026           | [![Star](https://img.shields.io/github/stars/nv-dvl/vgg-ttt.svg?style=social\&label=Star)](https://github.com/nv-dvl/vgg-ttt)       | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2602.23361) |
| TTT3R: 3D Reconstruction as Test-Time Training                                   | ICLR 2026          | [![Star](https://img.shields.io/github/stars/Inception3D/TTT3R.svg?style=social\&label=Star)](https://github.com/Inception3D/TTT3R) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2509.26645) |
| Scal3R: Scalable Test-Time Training for Large-Scale 3D Reconstruction            | CVPR 2026           | [![Star](https://img.shields.io/github/stars/zju3dv/Scal3R.svg?style=social\&label=Star)](https://github.com/zju3dv/Scal3R)         | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2604.08542) |
| ZipMap: Linear-Time Stateful 3D Reconstruction via Test-Time Training            | CVPR 2026           | [![Star](https://img.shields.io/github/stars/Haian-Jin/ZipMap.svg?style=social\&label=Star)](https://github.com/Haian-Jin/ZipMap)   | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2603.04385) |
| tttLRM: Test-Time Training for Long Context and Autoregressive 3D Reconstruction | CVPR 2026 Highlight | [![Star](https://img.shields.io/github/stars/cwchenwang/tttLRM.svg?style=social\&label=Star)](https://github.com/cwchenwang/tttLRM) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2602.20160) |
| MATE: Masked Autoencoders are Online 3D Test-Time Learners                       | ICCV 2023           | [![Star](https://img.shields.io/github/stars/jmiemirza/MATE.svg?style=social\&label=Star)](https://github.com/jmiemirza/MATE)       | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2211.11432) |
| Info3R: Information-Adaptive Test-Time Training for 3D Reconstruction | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2609.21938) |
| Fast Spatial Memory with Elastic Test-Time Training | ECCV 2026 | [![Star](https://img.shields.io/github/stars/Mars-tin/fast-spatial-mem.svg?style=social\&label=Star)](https://github.com/Mars-tin/fast-spatial-mem) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2604.07350) |
| LoGeR: Long-Context Geometric Reconstruction with Hybrid Memory | ECCV 2026 | [Reimplementation](https://github.com/Junyi42/LoGeR) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2603.03269) |
| SplatPainter: Interactive Authoring of 3D Gaussians from 2D Edits via Test-Time Training | ECCV 2026 | [Project](https://y-zheng18.github.io/SplatPainter/) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2512.05354) |
| Test-Time Self-Supervised Learning for Motion Diffusion from Occluded Videos | arXiv 2026 | [![Star](https://img.shields.io/github/stars/zihaowu25/MotionTTT.svg?style=social\&label=Star)](https://github.com/zihaowu25/MotionTTT) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2612.03722) |

### Vision-Language and Spatial Intelligence

| Title | Venue / Year | Code | Link |
| :---- | :----------- | :--- | :--- |
| Spatial-TTT: Streaming Visual-based Spatial Intelligence with Test-Time Training | arXiv 2026 | [![Star](https://img.shields.io/github/stars/THU-SI/Spatial-TTT.svg?style=social\&label=Star)](https://github.com/THU-SI/Spatial-TTT) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2603.12255) |
| Test-Time Training for Visual Foresight Vision-Language-Action Models | arXiv 2026 | [![Star](https://img.shields.io/github/stars/sangwu99/T3VF.svg?style=social\&label=Star)](https://github.com/sangwu99/T3VF) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2605.08215) |
| EVOLVE-VLA: Test-Time Training from Environment Feedback for Vision-Language-Action Models | arXiv 2025 | [Project](https://github.com/showlab/EVOLVE-VLA) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2512.14666) |
| Test-Time Perturbation Tuning with Delayed Feedback for Vision-Language-Action Models | CVPR 2026 | [![Star](https://img.shields.io/github/stars/zhoujiahuan1991/CVPR2026-PDF.svg?style=social\&label=Star)](https://github.com/zhoujiahuan1991/CVPR2026-PDF) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2604.18107) |
| LoRA-TTT: Low-Rank Test-Time Training for Vision-Language Models | arXiv 2025 | [![Star](https://img.shields.io/github/stars/ykojima4020/LoRA-TTT.svg?style=social\&label=Star)](https://github.com/ykojima4020/LoRA-TTT) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2502.02069) |
| TTT in VLA Models: Exploring Training with Human Demonstrations | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.32094) |
| Test-Time Training as Residual Memory for Robot Policies | arXiv 2026 | [Project](https://hatchetproject.github.io/tttrm/) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2610.04701) |
| Position Aware Layer Queries for Test Time Training in Vision Language Models | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2609.34021) |
| VANE: Reliable Test-Time Training for Vision-Language-Action Models via Future Visual Representation Prediction | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2608.09448) |
| Test-Time Training for Modality Order Consistency in Vision-Language Models | arXiv 2026 | [![Star](https://img.shields.io/github/stars/aditiii12/modality-ordering.svg?style=social\&label=Star)](https://github.com/aditiii12/modality-ordering) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2607.20351) |
| RoboTTT: Context Scaling for Robot Policies | arXiv 2026 | [Project](https://research.nvidia.com/labs/gear/robottt/) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2607.15275) |
| TTT-VLA: Test-Time Latent Prompt Optimization for Vision-Language-Action Models | arXiv 2026 | N/A | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2606.03127) |

## Foundations

| Title                                                                                 | Venue / Year | Code                                                                                                                                                                          | Link                                                                                                                                                           |
| :------------------------------------------------------------------------------------ | :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test-Time Training with Self-Supervision for Generalization under Distribution Shifts | ICML 2020    | [![Star](https://img.shields.io/github/stars/yueatsprograms/ttt_imagenet_release.svg?style=social\&label=Star)](https://github.com/yueatsprograms/ttt_imagenet_release)       | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/1909.13231)                                                                    |
| TTT++: When Does Self-Supervised Test-Time Training Fail or Thrive?                   | NeurIPS 2021 | [![Star](https://img.shields.io/github/stars/vita-epfl/ttt-plus-plus.svg?style=social\&label=Star)](https://github.com/vita-epfl/ttt-plus-plus)                               | [![PDF](https://img.shields.io/badge/PDF-NeurIPS-blue)](https://proceedings.neurips.cc/paper_files/paper/2021/file/b618c3210e934362ac261db280128c22-Paper.pdf) |
| Test-Time Training with Masked Autoencoders                                           | NeurIPS 2022 | [![Star](https://img.shields.io/github/stars/yossigandelsman/test_time_training_mae.svg?style=social\&label=Star)](https://github.com/yossigandelsman/test_time_training_mae) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2209.07522)                                                                    |
| Learning to (Learn at Test Time): RNNs with Expressive Hidden States                  | ICML 2024    | [![Star](https://img.shields.io/github/stars/test-time-training/ttt-lm-pytorch.svg?style=social\&label=Star)](https://github.com/test-time-training/ttt-lm-pytorch)           | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2407.04620)                                                                    |
| Test-Time Training with KV Binding Is Secretly Linear Attention                       | arXiv 2026   | [![Star](https://img.shields.io/github/stars/nv-tlabs/tttla.svg?style=social\&label=Star)](https://github.com/nv-tlabs/tttla)                                                 | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2602.21204)                                                                    |
| Test-Time Training Done Right | ICLR 2026 | [![Star](https://img.shields.io/github/stars/a1600012888/LaCT.svg?style=social\&label=Star)](https://github.com/a1600012888/LaCT) | [![arXiv](https://img.shields.io/badge/arXiv-b31b1b.svg)](https://arxiv.org/abs/2505.23884) |
