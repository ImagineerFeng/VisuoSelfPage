# VisuoSelf — Project Page

<p align="center">
  <a href="https://imagineerfeng.github.io/VisuoSelfPage/"><img src="https://img.shields.io/badge/Project-Page-2563EB?style=flat-square" alt="Project Page"></a>
  <a href="https://imagineerfeng.github.io/VisuoSelfPage/assets/pdf/visuoself-paper.pdf"><img src="https://img.shields.io/badge/Paper-PDF-B31B1B?style=flat-square" alt="Paper PDF"></a>
  <a href="https://github.com/ImagineerFeng/VisuoSelf"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=flat-square" alt="Code Repository"></a>
  <a href="https://huggingface.co/datasets/ImagineerFeng/VisuoSelf"><img src="https://img.shields.io/badge/Hugging%20Face-Dataset-FFD21E?style=flat-square" alt="Hugging Face Dataset"></a>
</p>

This repository hosts the static project website for **VisuoSelf: Embodied Self-Recognition via Visuomotor Contingencies**, featuring all paper figures, interactive simulation and physical UR5 evidence browsers, and the full 14-MLLM leaderboard.

<p align="center">
  <a href="https://imagineerfeng.github.io/VisuoSelfPage/">
    <img src="assets/images/fig1-teaser.webp" width="72%" alt="VisuoSelf teaser: relative selection does not guarantee independent self-attribution">
  </a>
</p>

## Resources

- **Project Page:** https://imagineerfeng.github.io/VisuoSelfPage/
- **Code & Offline Reproduction:** https://github.com/ImagineerFeng/VisuoSelf
- **Frozen Datasets & Saved Responses:** https://huggingface.co/datasets/ImagineerFeng/VisuoSelf
- **Paper PDF:** [`assets/pdf/visuoself-paper.pdf`](assets/pdf/visuoself-paper.pdf)

For installation, offline table reproduction, VLM evaluation, and dataset validation instructions, please refer to the main code repository at [`ImagineerFeng/VisuoSelf`](https://github.com/ImagineerFeng/VisuoSelf).

## Local Preview

```shell
git clone https://github.com/ImagineerFeng/VisuoSelfPage.git
cd VisuoSelfPage
python3 -m http.server 8000
# Open http://localhost:8000
```

## Citation

If you find VisuoSelf useful in your research, please cite:

```bibtex
@misc{feng2026visuoself,
  title   = {VisuoSelf: Embodied Self-Recognition via Visuomotor Contingencies},
  author  = {Feng, Yunfei and Li, Chunyi and Guo, Shengyu and Qing, Rui and Zhang, Jianbo and Zhang, Zicheng and Liu, Xiaohong},
  year    = {2026},
  note    = {Preprint}
}
```

## Notices

See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for bundled font and asset attributions.
