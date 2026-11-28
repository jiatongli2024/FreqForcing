<!--
 * @Author: error: error: git config user.name & please set dead value or install git && error: git config user.email & please set dead value or install git & please set dead value or install git
 * @Date: 2026-11-28 13:35:26
 * @LastEditors: error: error: git config user.name & please set dead value or install git && error: git config user.email & please set dead value or install git & please set dead value or install git
 * @LastEditTime: 2026-11-28 13:39:51
 * @FilePath: /AAAI-26/FreqForcing/README.md
 * @Description: 
 * 
 * Copyright (c) 2026 by ${git_name_email}, All Rights Reserved. 
-->
# FreqForcing: Autoregressive Long Video Generation via Spectral Self-Anchoring

[Jiatong Li](https://github.com/jiatongli2024), [Yulun Zhang](http://yulunzhang.com/), [Leo Liang](https://github.com/jiatongli2024/FreqForcing), and [Linghe Kong](https://www.cs.sjtu.edu.cn/~linghe.kong/)

"FreqForcing: Autoregressive Long Video Generation via Spectral Self-Anchoring", arXiv 2026

[![page](https://img.shields.io/badge/Project-Page-blue?logo=github)](https://github.com/jiatongli2024/FreqForcing)
[![arXiv](https://img.shields.io/badge/Paper-arXiv-red?logo=arxiv)](https://arxiv.org/abs/2607.27110)
[![supp](https://img.shields.io/badge/Supplementary_material-Paper-orange.svg)](https://github.com/jiatongli2024/FreqForcing/releases/download/v1/Supplementary_Material.pdf)
[![releases](https://img.shields.io/github/downloads/jiatongli2024/FreqForcing/total?color=green&style=flat)](https://github.com/jiatongli2024/FreqForcing/releases)
[![visitors](https://visitor-badge.laobi.icu/badge?page_id=jiatongli2024/FreqForcing)](https://github.com/jiatongli2024/FreqForcing)
[![GitHub Stars](https://img.shields.io/github/stars/jiatongli2024/FreqForcing?style=social)](https://github.com/jiatongli2024/FreqForcing/stargazers)

---

## 📚 Table of Contents

- [FreqForcing: Autoregressive Long Video Generation via Spectral Self-Anchoring](#freqforcing-autoregressive-long-video-generation-via-spectral-self-anchoring)
  - [📚 Table of Contents](#-table-of-contents)
  - [🔥 News](#-news)
  - [📘 Abstract](#-abstract)
  - [📝 Method Overview](#-method-overview)
  - [TODO List](#todo-list)
  - [📌 Citation ](#-citation)

---

## 🔥 News

- 🚩 **[2026-07-28]** This repo is released.

## 📘 Abstract

> Autoregressive video diffusion models enable real-time streaming video generation. However, errors introduced during self-rollout accumulate over long horizons, manifesting as color drift, motion stagnation, and eventual visual collapse. Existing training-free methods attribute error accumulation to the loss of historical context and use attention sink to compensate for this loss. However, we find that visual degradation primarily stems from erroneous historical tokens, whose key-value pairs distort attention outputs. Although attention sink partially alleviates this issue, visual degradation persists. Motivated by the above analysis, we propose **FreqForcing**, a training-free framework that rectifies attention outputs in long-video generation via Spectral Self-Anchoring (SSA). The proposed SSA leverages the low-frequency components of anchor attention to maintain long-horizon visual stability, while preserving recent changes through the high-frequency components of local attention. FreqForcing extends models pretrained on *5s* clips to minutes-long generation without finetuning. Extensive experiments show that FreqForcing outperforms existing training-free methods quantitatively and qualitatively.

## 📝 Method Overview

<p align="center">
  <img src="figs/method.jpg" width="800px">
</p>

## TODO List

- [ ] Release inference code

## 📌 Citation  

If you find the code helpful in your research or work, please cite the following paper(s).

```
@article{li2026freqforcing,
  title={FreqForcing: Autoregressive Long Video Generation via Spectral Self-Anchoring},
  author={Li, Jiatong and Zhang, Yulun and Liang, Leo and Kong, Linghe},
  journal={arXiv preprint arXiv:2607.27110},
  year={2026}
}
```


