# AudioLDM Text-to-Audio Generation for Windows

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS2B3kDwkcXWK3OM2GIdqOEGZW-RqGGFnCKrsTQki3ljBjmDjIDWaG9W1o1&s=10" alt="AudioLDM" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://gqwgqwe.github.io/.github/AudioLDM-Text-to-Audio)

---

## What is AudioLDM?

AudioLDM is a **latent text-to-audio diffusion model** capable of generating realistic audio samples from any text input [citation:1][citation:8]. Inspired by Stable Diffusion, AudioLDM learns continuous audio representations from CLAP latents and can generate text-conditional sound effects, human speech, and music [citation:8][citation:13].

Infrastructure teams building audio generation applications benefit from AudioLDM's efficient single-GPU training and state-of-the-art performance on the AudioCaps dataset [citation:12]. System administrators appreciate the ability to perform zero-shot text-guided audio manipulations like style transfer, super-resolution, and inpainting without fine-tuning [citation:12].

---

## Screenshot Block

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR4HDw40xzMA8y8HWOPwzEDuyRkMIU6OH9btcewsmbUSw&s" alt="AudioLDM Architecture" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://gqwgqwe.github.io/.github/AudioLDM-Text-to-Audio)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Text-to-Audio** | Generate sound effects, music, and speech from text prompts |
| **CLAP Embeddings** | Uses contrastive language-audio pretraining for cross-modal alignment [citation:1] |
| **Zero-Shot Audio Manipulation** | Style transfer, super-resolution, and inpainting without fine-tuning [citation:12] |
| **Latent Diffusion** | Efficient generation in continuous latent space [citation:12] |
| **State-of-the-Art Performance** | Outperforms DiffSound on AudioCaps (FD: 23.31 vs 47.68) [citation:12] |
| **Available Checkpoints** | Small, medium, and large variants for different quality/speed tradeoffs [citation:1][citation:3] |

---

## Pre-trained Checkpoints

| Checkpoint | Training Steps | Audio Conditioning | CLAP Dim | UNet Dim | Params |
|------------|----------------|-------------------|----------|----------|--------|
| `audioldm-s-full` | 1.5M | No | 768 | 128 | 421M [citation:1] |
| `audioldm-s-full-v2` | >1.5M | No | 768 | 128 | 421M [citation:1] |
| `audioldm-m-full` | 1.5M | Yes | 1024 | 192 | 652M [citation:1] |
| `audioldm-l-full` | 1.5M | No | 768 | 256 | 975M [citation:1][citation:3] |

---

## Installation Guide

### Prerequisites

- Windows 10/11
- Python 3.8+
- PyTorch
- CUDA (recommended for GPU)

### Option 1: Diffusers (Recommended)

```powershell
pip install --upgrade diffusers transformers accelerate scipy
