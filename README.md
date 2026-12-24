<div align="center">

# MoMaScale

### Unifying Next-Scale and Masked Autoregression for Text-to-Motion Generation

**Accepted to AAAI 2027**

<p>
  <a href="https://www.cup.edu.cn/cupai/szdw/jsml/08ceb4581fbf4ae39e34cbc88ab1e183.htm">Liping Zhu</a><sup>1</sup>,
  <a href="https://yichen-ge.github.io/">Yichen Ge</a><sup>1,*,†</sup>,
  <a href="https://www.cup.edu.cn/cupai/szdw/jsml/1f31d6059517408aad81992a92a03279.htm">Chengyang Li</a><sup>1,*,†</sup>,
  Jian Gao<sup>1</sup>,
  Hao Li<sup>2</sup>,
  Xu Liu<sup>1</sup>,
  Boqiang Liang<sup>1</sup>,
  Xiaojie Lin<sup>1</sup>,
  Heng Zhou<sup>3</sup>
</p>

<p>
  <sup>1</sup> China University of Petroleum (Beijing) &nbsp;·&nbsp;
  <sup>2</sup> Xidian University &nbsp;·&nbsp;
  <sup>3</sup> Jiangnan University
  <br>
  <sup>*</sup> Equal contribution &nbsp;·&nbsp; <sup>†</sup> Corresponding authors
</p>

<p>
  <img src="https://img.shields.io/badge/Venue-AAAI%202027-blue" alt="Venue: AAAI 2027">
  <a href="https://yichen-ge.github.io/MoMaScale/"><img src="https://img.shields.io/badge/Project-Page-green" alt="Project Page"></a>
  <a href="https://github.com/yichen-ge/MotionRender"><img src="https://img.shields.io/badge/Visualization-MotionRender-purple" alt="Visualization: MotionRender"></a>
  <a href="https://yichen-ge.github.io/MoMaScale/assets/MoMaScale_AAAI2027.pdf"><img src="https://img.shields.io/badge/Paper-PDF-red" alt="Paper PDF"></a>
  <img src="https://img.shields.io/badge/Appendix-Coming%20Soon-orange" alt="Appendix: Coming Soon">
</p>

</div>

> [!IMPORTANT]
> **Code Coming Soon:** We are currently organizing and cleaning the codebase, pretrained checkpoints, and reproduction instructions for public release. Please **Star** or **Watch** this repository for updates, and visit our [Project Page](https://yichen-ge.github.io/MoMaScale/) to explore generated motion demos and qualitative comparisons.

---

## News

- **MoMaScale** has been accepted to **AAAI 2027**!
- The [Paper (PDF)](https://yichen-ge.github.io/MoMaScale/assets/MoMaScale_AAAI2027.pdf) is now available!
- Our [Project Page](https://yichen-ge.github.io/MoMaScale/) is live with motion galleries and side-by-side comparisons on HumanML3D and SnapMoGen.
- Our standalone motion visualization toolkit [MotionRender](https://github.com/yichen-ge/MotionRender) (used for the motion visualizations in the paper and project page) is now open-sourced!
- Code and pretrained weights are under active preparation and will be released here soon.

## Release Plan

- [x] Project page with generated motion gallery and comparisons ([Project Page](https://yichen-ge.github.io/MoMaScale/))
- [x] Motion visualization & rendering toolkit ([MotionRender](https://github.com/yichen-ge/MotionRender))
- [x] Paper ([PDF](https://yichen-ge.github.io/MoMaScale/assets/MoMaScale_AAAI2027.pdf))
- [ ] Multi-scale motion tokenizer training & evaluation code (HumanML3D & SnapMoGen)
- [ ] MoMaScale unified Transformer training & evaluation code
- [ ] Text-to-motion inference
- [ ] Pretrained checkpoints for HumanML3D and SnapMoGen

## Visualization

All motion visualizations in our paper and project page are rendered using [MotionRender](https://github.com/yichen-ge/MotionRender), a standalone motion renderer we released for **HumanML3D** and **SnapMoGen** supporting ball-stick skeletons, SMPL meshes, and video/image export.

## Citation

If you find MoMaScale useful in your research, please consider citing our paper:

```bibtex
@inproceedings{momascale2027,
  title     = {Unifying Next-Scale and Masked Autoregression for Text-to-Motion Generation},
  author    = {Zhu, Liping and Ge, Yichen and Li, Chengyang and Gao, Jian and Li, Hao and Liu, Xu and Liang, Boqiang and Lin, Xiaojie and Zhou, Heng},
  booktitle = {Proceedings of the 41st AAAI Conference on Artificial Intelligence},
  year      = {2027},
  note      = {To appear}
}
```

## Acknowledgements

This work builds upon [SnapMoGen / MoMask++](https://github.com/snap-research/SnapMoGen), [MoMask](https://github.com/EricGuo5513/momask-codes), [MoScale](https://github.com/zhiwei-zzz/MoScale), [VAR](https://github.com/FoundationVision/VAR), [T2M-GPT](https://github.com/Mael-zys/T2M-GPT), [MDM](https://github.com/GuyTevet/motion-diffusion-model), and [MLD](https://github.com/ChenFengYe/motion-latent-diffusion). We thank the authors for their open-source contributions.

Licensing details will be included with the upcoming code release.
