# Chroma

**Chroma** is a tracker for UAV multispectral video object tracking.

<p align="center">
  <img src="assets/gif/must_LR-Person-005.gif" width="19%">
  <img src="assets/gif/must_SV-Person-007.gif" width="19%">
  <img src="assets/gif/must_FOC-Ball-001.gif" width="19%">
  <img src="assets/gif/must_SOB-Person-008.gif" width="19%">
  <img src="assets/gif/must_MB-Bicycle-001.gif" width="19%">
</p>
<p align="center">
  <img src="assets/gif/must_FOC-Motorcycle-003.gif" width="19%">
  <img src="assets/gif/must_IV-Person-002.gif" width="19%">
  <img src="assets/gif/must_MB-Person-001.gif" width="19%">
  <img src="assets/gif/must_SC-Bicycle-001.gif" width="19%">
  <img src="assets/gif/must_OV-Ball-001.gif" width="19%">
</p>
<p align="center"><img src="assets/gif/legend_must.png" width="96%"></p>
<p align="center"><em>Tracking results on MUST sequences. Each view shows the full frame, and the inset enlarges the region around the target.</em></p>

<p align="center">
  <img src="assets/gif/ground_IMEC25_doublecar.gif" width="19%">
  <img src="assets/gif/ground_IMEC25_boat10.gif" width="19%">
  <img src="assets/gif/ground_MSSOT_electriccar-6.gif" width="19%">
  <img src="assets/gif/ground_MSSOT_car-16.gif" width="19%">
  <img src="assets/gif/ground_NIR23_pedestrian7.gif" width="19%">
</p>
<p align="center">
  <img src="assets/gif/ground_VIS23_dice2.gif" width="19%">
  <img src="assets/gif/ground_RedNIR23_pool11.gif" width="19%">
  <img src="assets/gif/ground_NIR24_car67.gif" width="19%">
  <img src="assets/gif/ground_RedNIR24_duck4.gif" width="19%">
  <img src="assets/gif/ground_VIS24_L_basketball2.gif" width="19%">
</p>
<p align="center"><img src="assets/gif/legend_ground.png" width="96%"></p>
<p align="center"><em>Tracking results on ground-based hyperspectral sequences from IMEC25, MSSOT, HOTC23, and HOTC24. Each view shows nearly the full frame, and the inset enlarges the region around the target.</em></p>

<p align="center">
  <img src="assets/gif/attention_SOB-Person-007.gif" width="100%">
  <img src="assets/gif/attention_FM-Car-001.gif" width="100%">
  <img src="assets/gif/attention_MB-Car-008.gif" width="100%">
  <img src="assets/gif/attention_POC-Person-014.gif" width="100%">
</p>
<p align="center"><em>Attention evolution on MUST sequences. Columns show the full frame with an enlarged inset, the search region with the ground truth (green) and Chroma (red), and template-to-search attention at Transformer depths 1, 10, 15, and 20.</em></p>

## Benchmarks and Metrics

Chroma is evaluated on the UAV multispectral benchmark **MUST** and four ground-based benchmarks, **IMEC25**, **MSSOT**, **HOTC23**, and **HOTC24** ([hsitracking.com](https://www.hsitracking.com/)). All trackers follow the one-pass evaluation (OPE) protocol. **Pre** is the precision at a 20-pixel center-error threshold, and **Suc** is the area under the success plot.

## Results on MUST

### RGB Trackers

| Tracker | Venue | Backbone/Tag | Pre | Suc |
| :--- | :--- | :--- | :---: | :---: |
| SiamRPN++ | CVPR 2019 | ResNet-50/Default | 0.595 | 0.421 |
| SiamBAN | CVPR 2020 | ResNet-50/OTB | 0.600 | 0.417 |
| LightTrack | CVPR 2021 | Custom/Mobile | 0.620 | 0.432 |
| STARK | ICCV 2021 | ResNet-50/ST50 | 0.712 | 0.516 |
| SiamCAR | IJCV 2022 | ResNet-50/Default | 0.651 | 0.468 |
| OSTrack | ECCV 2022 | ViT-Base/256-Default | 0.743 | 0.532 |
| SimTrack | ECCV 2022 | ViT-Base/16 | 0.742 | 0.505 |
| GRM | CVPR 2023 | ViT-Large/320 | 0.752 | 0.530 |
| SeqTrack | CVPR 2023 | ViT-Large/384 | 0.712 | 0.504 |
| EVPTrack | AAAI 2024 | HiViT-Base/384-Default | 0.799 | 0.581 |
| ARTrackV2 | CVPR 2024 | ViT-Base/256-Default | 0.799 | 0.561 |
| AVTrack | ICML 2024 | ViT-Tiny/224-Distilled | 0.696 | 0.488 |
| MCITrack | AAAI 2025 | Fast-iTPN-S/224-Default | 0.750 | 0.558 |
| AsymTrack | AAAI 2025 | EfficientMod-B/384 | 0.712 | 0.497 |
| SGLATrack | CVPR 2025 | DeiT-Tiny/256 | 0.695 | 0.489 |
| ORTrack | CVPR 2025 | DeiT-Tiny/256-Distilled | 0.663 | 0.465 |
| MambaLCT | AAAI 2025 | HiViT-Base/384-Full | 0.828 | 0.573 |
| LETrack | CVPR 2026 | DeiT-Tiny/LETL | 0.707 | 0.496 |
| SpikeTrack | CVPR 2026 | SDTV3-Base/384-T3 | 0.704 | 0.518 |
| FARTrack | ICLR 2026 | ViT-Tiny/224-Sparse | 0.746 | 0.526 |
| Chroma | Ours | HiViT-Base/256-Default | **0.864** | **0.688** |

<p align="justify">Backbone/Tag specifies the backbone and evaluation setup. RGB trackers use false-color input and Chroma uses multispectral input.</p>

### Hyperspectral and Multispectral Trackers

| Tracker | Venue | Arch/Feat/Dev | Pre | Suc |
| :--- | :--- | :--- | :---: | :---: |
| MHT | TIP 2020 | BACF/HF/CPU | 0.534 | 0.368 |
| BAE-Net | ICIP 2020 | VITAL/DF/GPU | 0.519 | 0.365 |
| TSCFW | TGRS 2022 | Tensor CF/HF/CPU | 0.375 | 0.265 |
| ViPT\* | CVPR 2023 | OSTrack/DF/GPU | 0.723 | 0.510 |
| SEE-Net | TIP 2023 | SiamBAN/DF/GPU | 0.549 | 0.378 |
| SiamBAG | TGRS 2023 | SiamRPN/DF/GPU | 0.559 | 0.400 |
| BABS | GRSL 2023 | VITAL/DF/GPU | 0.490 | 0.337 |
| SPIRIT | TGRS 2024 | CNN-Transf/DF/GPU | 0.743 | 0.538 |
| MMF-Net | TGRS 2024 | STMTrack/DF/GPU | 0.620 | 0.469 |
| SENSE | IF 2024 | SiamCAR/DF/GPU | 0.603 | 0.427 |
| PHTrack | TGRS 2024 | SiamCAR/DF/GPU | 0.619 | 0.431 |
| HA-Net | TGRS 2024 | Siamese/DF/GPU | 0.757 | 0.537 |
| SSTtrack | IF 2025 | HiViT/DF/GPU | 0.797 | 0.602 |
| DaSSP-Net | PR 2025 | ViPT/DF/GPU | 0.751 | 0.541 |
| SpectralTrack+ | TIP 2025 | Transf/DF/GPU | 0.784 | 0.572 |
| ProFiT | ISPRS 2025 | HiViT/DF/GPU | 0.789 | 0.578 |
| UNTrack | CVPR 2025 | ViT-Base/DF/GPU | 0.839 | 0.636 |
| CASS | TCSVT 2026 | HiViT/DF/GPU | 0.854 | 0.682 |
| HucrTrack | TIP 2026 | HiViT/DF/GPU | 0.821 | 0.655 |
| CSSTrack | PR 2026 | HiViT/DF/GPU | 0.802 | 0.624 |
| DRSST-Net | ISPRS 2026 | Fast-iTPN/DF/GPU | 0.773 | 0.619 |
| Chroma | Ours | HiViT/DF/GPU | **0.864** | **0.688** |

<p align="justify">Arch, Feat, and Dev denote architecture or backbone, feature type, and device. HF and DF denote handcrafted and deep features. CF and Transf denote correlation filter and Transformer. ViPT* uses multispectral input.</p>

<p align="justify">The <code>results/MUST</code> folder holds the tracking results of all 90 MUST test sequences, with one text file per sequence and one <code>x,y,w,h</code> box per frame.</p>

<p align="center"><img src="assets/fig/must_rgb_curves.png" width="95%"></p>
<p align="center"><em>Precision and success plots of RGB trackers on MUST.</em></p>

<p align="center"><img src="assets/fig/must_spectral_curves.png" width="95%"></p>
<p align="center"><em>Precision and success plots of hyperspectral and multispectral trackers on MUST.</em></p>

<p align="center"><img src="assets/fig/must_attribute_radar.png" width="95%"></p>
<p align="center"><em>Attribute-wise (a) Pre and (b) Suc on MUST.</em></p>

<p align="center"><img src="assets/fig/must_accuracy_speed.png" width="95%"></p>
<p align="center"><em>Accuracy and speed of hyperspectral and multispectral trackers on MUST, with Pre on the left and Suc on the right.</em></p>

## Results on Ground-Based Benchmarks

<p align="center"><img src="assets/fig/imec25_curves.png" width="95%"></p>
<p align="center"><em>Precision and success plots on IMEC25.</em></p>

<p align="center"><img src="assets/fig/mssot_curves.png" width="95%"></p>
<p align="center"><em>Precision and success plots on MSSOT.</em></p>

## Environment

<p align="justify">Run the following commands from the repository root:</p>

```bash
conda create -n chroma python=3.10 -y
conda activate chroma

pip install -r requirements.txt
```

## Data

<p align="justify">Download <a href="https://github.com/q2479036243/MUST-Multispectral-UAV-Single-Object-Tracking">MUST</a> and arrange the training and test sequences as follows, with each eight-band frame stored as an H&times;W&times;8 array:</p>

```text
data/
└── MUST/
    ├── train/
    │   └── <sequence>/
    │       ├── 0001.npy
    │       ├── ...
    │       └── groundtruth_rect.txt
    └── test/
        └── <sequence>/
            ├── 0001.npy
            ├── ...
            └── groundtruth_rect.txt
```

<p align="justify">Chroma is trained on the 160 training sequences of MUST and tested on its 90 test sequences. For custom paths, update <code>lib/train/admin/local.py</code> and <code>lib/test/evaluation/local.py</code>.</p>

## Weights

<p align="justify">Download <a href="https://drive.google.com/file/d/1vuCxHgmruEWphiiEZ5ptJi6uiWRWRbo6/view?usp=sharing">Chroma_weights.zip</a> from Google Drive and extract it in the repository root. The following files are then in <code>modelweight/</code>:</p>

| File | Use |
| :--- | :--- |
| `pretrainedmodel.pth` | Starting point of training: HiViT-Base tracking weights pretrained on GOT-10k, TrackingNet, LaSOT, and COCO |
| `final_model.tar` | Final Chroma model for testing |

## Training

```bash
python tracking/train.py --config chroma --save_dir ./output
```

## Testing

```bash
python tracking/test.py --checkpoint modelweight/final_model.tar
```

<p align="justify">Results are saved to <code>output/results/MUST/</code>, and sequences that already have a result file are skipped.</p>

| Option | Meaning |
| :--- | :--- |
| `--sequence <name>` | Run one or more sequences |
| `--threads 3` | Run sequences in parallel processes |

## Evaluation

<p align="justify">The following command evaluates the results in this repository and reproduces the MUST results above:</p>

```bash
python tracking/evaluate.py --results_dir results/MUST
```

## Acknowledgements

<p align="justify"><b>Base model.</b> Chroma builds on <a href="https://github.com/zhangxiaosong18/hivit">HiViT</a>, and its backbone is initialized from HiViT-Base tracking weights pretrained on GOT-10k, TrackingNet, LaSOT, and COCO.</p>

<p align="justify"><b>Compared trackers.</b> We thank the authors of the trackers compared in this work. The RGB trackers are SiamRPN++, SiamBAN, LightTrack, STARK, SiamCAR, OSTrack, SimTrack, GRM, SeqTrack, EVPTrack, ARTrackV2, AVTrack, MCITrack, AsymTrack, SGLATrack, ORTrack, MambaLCT, LETrack, SpikeTrack, and FARTrack. The hyperspectral and multispectral trackers are MHT, BAE-Net, TSCFW, ViPT, SEE-Net, SiamBAG, BABS, SPIRIT, MMF-Net, SENSE, PHTrack, HA-Net, SSTtrack, DaSSP-Net, SpectralTrack+, ProFiT, UNTrack, CASS, HucrTrack, CSSTrack, and DRSST-Net.</p>

<p align="justify"><b>Benchmarks.</b> We thank the creators of <a href="https://github.com/q2479036243/MUST-Multispectral-UAV-Single-Object-Tracking">MUST</a>, <a href="https://doi.org/10.1016/j.isprsjprs.2021.10.018">IMEC25</a>, <a href="https://doi.org/10.1016/j.isprsjprs.2023.09.015">MSSOT</a>, and <a href="https://www.hsitracking.com/">HOTC23 and HOTC24</a> for providing the benchmarks and their evaluation toolkits.</p>
