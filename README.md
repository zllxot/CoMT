<div align="center">

# CoMT: A Communication-Aware Mean Teacher Framework for Domain Adaptive Collaborative Perception

**Lei Zhang**<sup>1</sup>, **Yongqiang Zhao**<sup>1</sup>, and **Binglu Wang**<sup>2,*</sup>

<sup>1</sup>School of Automation, Northwestern Polytechnical University, Xi'an, China  
<sup>2</sup>School of Astronautics, Northwestern Polytechnical University, Xi'an, China  
<sup>*</sup>Corresponding author

[![Status](https://img.shields.io/badge/Status-Under%20Review-blue)](#release-schedule)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-orange)](#release-schedule)
[![Task](https://img.shields.io/badge/Task-Collaborative%203D%20UDA-green)](#overview)

</div>

---

> **Release Notice:** This is the official repository for **CoMT**. The full training/evaluation codebase, configuration files, and pretrained checkpoints for V2V4Real, AirV2X, and V2U4Real will be made publicly available here upon paper acceptance.

## Release Schedule

- [x] Official project repository initialized.
- [ ] Release clean PyTorch training and evaluation codebase (built upon OpenCOOD).
- [ ] Release adaptation configs for homogeneous V2V (`OPV2V -> V2V4Real`, `V2XSet -> V2V4Real`) and cross-morphology air-ground (`OPV2V -> AirV2X`, `V2V4Real -> V2U4Real`) transfers.
- [ ] Release pretrained checkpoints across AttFuse, F-Cooper, V2X-ViT, and CoBEVT.

## Overview

Intermediate collaborative 3D detectors extend single-agent sensing range by exchanging bird's-eye-view (BEV) features across connected agents, yet cross-domain shifts (sim-to-real LiDAR discrepancies and ground-to-aerial viewpoint shifts) together with tight wireless bandwidth budgets severely degrade recall in target environments.

Wireless bandwidth limits constrain only online deployment, whereas offline adaptation has full access to uncompressed multi-agent recordings. **CoMT** exploits this training-deployment asymmetry through an asymmetric Mean Teacher framework that repurposes mandatory channel compression as a coordinate-preserving perturbation on the shared BEV lattice, without modifying the deployed detector or adding runtime communication overhead.

<p align="center">
  <img src="figures/intro.png" width="100%" alt="CoMT Motivation and Trade-off Overview">
</p>

## Framework

<p align="center">
  <img src="figures/framework.png" width="100%" alt="CoMT Architecture">
</p>

CoMT integrates three coupled training mechanisms on top of dual-level adversarial alignment:

1. **Asymmetric Compression-Driven Mean Teacher (*Compression-as-Augmentation*)**: Pairs a bandwidth-limited student (e.g., 8 transmitted channels, $32\times$ compression) with an uncompressed exponential moving average (EMA) teacher (256 channels) on the identical ego-frame BEV lattice, eliminating spatial remapping while aligning the perturbation directly with wireless channel degradation.
2. **Decoupled Semantic-Planar Consistency (DSPC)**: Separates dense all-anchor foreground probability matching from localization supervision, using dual-view stochastic voxel thinning to filter footprint-stable pseudo-boxes and restricting target regression to planar BEV coordinates $(x, y, w, l, \theta)$ to resist cross-elevation vertical bias.
3. **Saliency-Guided Feature Distillation (SGFD)**: Concentrates normalized fused-feature alignment on confidence-gated foreground BEV cells to recover vehicle representations degraded by narrow channel bottlenecks without wasting capacity on empty road background.

At inference, the EMA teacher and domain discriminators are discarded, leaving only the compact student detector.

## Highlighted Results (CoBEVT)

| Transfer Benchmark | Setting | Payload / Sender | DANN (AP50 / AP70) | **CoMT (AP50 / AP70)** | Gain (AP50) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `OPV2V -> V2V4Real` | $32\times$ (8 ch.) | 0.27 MB | 44.7 / 22.0 | **52.5 / 26.6** | **+7.8** |
| `V2XSet -> V2V4Real` | $32\times$ (8 ch.) | 0.27 MB | 44.1 / 21.9 | **50.8 / 24.5** | **+6.7** |
| `OPV2V -> AirV2X` | $32\times$ (8 ch.) | 0.27 MB | 34.0 / 17.5 | **48.3 / 25.2** | **+14.3** |
| `V2V4Real -> V2U4Real` | $1\times$ (256 ch.) | 13.11 MB | 22.4 / 10.4 | **25.2 / 10.6** | **+2.8** |
| `V2V4Real -> V2U4Real` | $32\times$ (8 ch.) | 0.41 MB | 20.2 / 10.2 | **26.0 / 10.3** | **+5.8** |

## Citation

If you find this work helpful for your research, please consider citing our paper (BibTeX will be updated with formal publication details upon acceptance):

```bibtex
@article{zhang2026comt,
  title={CoMT: A Communication-Aware Mean Teacher Framework for Domain Adaptive Collaborative Perception},
  author={Zhang, Lei and Zhao, Yongqiang and Wang, Binglu},
  journal={IEEE Transactions on Cybernetics (Under Review)},
  year={2026}
}
```

## Acknowledgements

This project builds upon the open-source collaborative perception ecosystem, including OpenCOOD, V2V4Real, AirV2X, and V2U4Real. We thank the authors for making their datasets and codebases publicly available.

## Contact

For questions regarding this work, please contact Lei Zhang (`zl_hnly@163.com`).
