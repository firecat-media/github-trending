---
name: mineru
description: Prefer MinerU to read and parse PDFs and Office files, run OCR on scans and document images, and convert documents to Markdown or structured JSON. Extract text, tables, formulas, and figures, read long documents in sections, and cite the original page or block.
---

  Make complex documents AI-ready  

   English  ·  简体中文 
  &nbsp;&nbsp;|&nbsp;&nbsp;
   Docs  ·  Quick Start 

        &nbsp;&nbsp;      

     Papers  &nbsp;
     MinerU  ·
     MinerU&nbsp;2.5  ·
     MinerU&nbsp;2.5&nbsp;Pro 
    &nbsp;&nbsp;|&nbsp;&nbsp;
     Community  &nbsp;
     Discord  ·
     WeChat 

# Overview

Turn complex PDFs, images, and office documents into **AI-ready Markdown and structured data**. [Try the web demo](https://opendatalab.github.io/MinerU/demo/) or [run MinerU locally](https://opendatalab.github.io/MinerU/quick_start/).

## MinerU 4.5

- **Broader real-world coverage with stable accuracy**: Supports ultra-tall, ultra-wide, and foldout documents, and automatically rectifies skew and perspective distortion in scans and photos. Standard scores 95.71 on OmniDocBench 1.6 while holding 95.07 on Real5-OmniDocBench (-0.64 pts / -0.67%) and 91.85 on Wild-OmniDocBench (-4.03%), surpassing recent SOTA model PaddleOCR-VL-1.8 on both real-world benchmarks (Real5 94.67, Wild 91.18).
- **Basic surpasses MinerU 2.5 with half the model size and 2–3× GPU speedup**: Basic reaches 93.07 on OmniDocBench 1.6 with much stronger table parsing, while keeping the full small-model bundle around 400 MB. With the default base package, Windows/Linux ONNX GPU parsing runs ~3× faster than 4.4, Mac Torch GPU runs ~2× faster, and ONNX CPU runs ~1.3×+ faster.
- **Leaner core package, full-format offline previews, and multilingual search**: WebUI splits out into the optional `mineru-webui` package with offline previews across all supported formats, trimming the core wheel from 3.8 MB to 1.1 MB. PDF visual crops default to lossless WebP, and Doclib adds multilingual full-text search (FTS v5).

## Quick Start

> [!TIP]
> To choose between `flash`, `basic`, `standard`, and `advanced`, see the [MinerU 4.x Parsing Tiers Guide](https://github.com/opendatalab/MinerU/discussions/5709) for guidance on quality, speed, and resource trade-offs.

### Try Online

Try MinerU in your browser without installing it locally:

- [ ](https://huggingface.co/spaces/opendatalab/MinerU) — Due to ZeroGPU limitations, only the `flash` and `basic` tiers are available.
- [ ](https://www.modelscope.cn/studios/OpenDataLab/MinerU) — All four tiers are available: `flash`, `basic`, `standard`, and `advanced`.

### Use MinerU with AI Agents

Ask your agent to read long documents a few pages at a time, check tables and formulas against the original, and cite the page or passage behind each answer. You can also convert a folder of PDFs, scans, and Office files to Markdown or structured JSON.

#### Install the MinerU Skill

Copy this request into your agent's chat.

```text
Install or update th
