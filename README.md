<h1 align="center">RefocusCraft: Unified Video Refocusing<br>via CoC-Guided State Transitions</h1>

<p align="center">
  <a href="https://refocuscraft.github.io/"><strong>Project Page</strong></a>
</p>

## Teaser

<p align="center">
  <a href="https://refocuscraft.github.io/#visual-results">
    <img src="assets/refocusing-preview.gif" alt="Animated comparison of a source video and the RefocusCraft refocusing result" width="900">
  </a>
</p>

## Abstract

Post-capture video refocusing enables flexible control over focus and depth of field. However, image-based methods struggle to maintain temporal consistency when applied frame by frame, while two-stage video pipelines can introduce redundant restoration and propagate errors through an all-in-focus intermediate. We propose RefocusCraft, a unified one-step framework for efficient and temporally coherent video refocusing. Our key idea is to model refocusing as local transitions between source and target defocus states, jointly supporting detail recovery, blur synthesis, and appearance preservation within the same video. Guided by signed source and target circle-of-confusion (CoC) maps, our framework adapts a pretrained video diffusion model to directly generate the refocused video without explicit all-in-focus reconstruction. To align feature interactions with these transitions, we introduce two complementary attention mechanisms. Transition-compatible self-attention aggregates generation features with similar source and target defocus states, while defocus-compatible cross-attention selectively reuses source features to support the desired defocus transitions. Source-conditioned decoding further incorporates fine-grained input features to preserve textures and object boundaries. Experiments on our synthetic and real-world datasets demonstrate strong visual fidelity and temporal coherence across bokeh rendering, defocus deblurring, and refocusing.

## Method Overview

<p align="center">
  <img src="assets/method-overview.webp" alt="RefocusCraft framework with CoC-guided state transitions, transition-compatible self-attention, defocus-compatible cross-attention, and source-conditioned decoding" width="1000">
</p>

## Code and Data

Code, pretrained models, and datasets: **Coming soon.**
