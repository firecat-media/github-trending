GNM: Generative aNthropometric Model and Ecosystem 

  [  🌐 Project Webpage  ]

Welcome to the **GNM Ecosystem** repository. GNM - pronounced as genome
(/ˈdʒiː.noʊm/) in reference to the human genome - strives to be the most
accurate and complete 3D parametric human model.

3D Morphable Models (3DMMs) are widely used across computer vision, computer
graphics, and generative AI for representing human geometry and appearance. GNM
introduces a state-of-the-art family of parametric statistical human models and
its associated perception stack.

Our roadmap includes releasing a comprehensive suite of statistical models
complemented by perception and analysis technology. Our open-source release
currently includes **GNM Head**, our high-fidelity statistical 3D model of the
human head, and **GNM Prediction**, our monocular inference and fitting suite.

The ecosystem is released under the Apache 2.0 permissive license suitable for
both non-commercial and commercial applications.

## News

  - [2026-12-17]: ❄️🎄 The GNM Ecosystem keeps growing just in time for the holidays! Say hello to [GNM Prediction](gnm/prediction/README.md), the very first release in our perception stack — explore it and more on our [webpage](https://google.github.io/GNM/)!
  - [2026-07-28]: Official [technical report](https://arxiv.org/abs/2607.23687) for the GNM Head released! 🚀🚀🚀

## GNM Ecosystem Packages

Here we list all the available GNM packages:

| Package | Description | Status | Teaser |
| :---: | :--- | :---: | :---: |
| **[GNM Head](gnm/shape/README.md)**  | Parametric 3D statistical human head and face geometry model providing fine-grained, disentangled control over identity, expressions, and head pose. The model contains controllable internal anatomy including eyeballs, teeth and tongue. Includes multi-framework backend support for **NumPy**, **JAX**, **PyTorch**, and **TensorFlow**, along with semantic parameter sampling.   *Technical report*: [GNM Head: A Generative aNthropometric Model of the human head](https://arxiv.org/abs/2607.23687) | [ ](https://github.com/google/gnm/actions/workflows/ci-shape-linux.yml) [ ](https://github.com/google/gnm/actions/workflows/ci-shape-macos.yml) [ ](https://github.com/google/gnm/actions/workflows/ci-shape-windows.yml) [ ](https://github.com/google/gnm/actions/workflows/lint.yml) |     |
| **[GNM Prediction](gnm/prediction/README.md)** | Inference and optimization suite for the GNM Ecosystem, which converts unconstrained RGB images and monocular video into expressive 3D GNM Head meshes. | [ ](https://github.com/google/gnm/actions/workflows/ci-prediction-linux.yml) [ ](https://github.com/google/gnm/actions/workflows/ci-prediction-macos.yml) [ ](https://github.com/google/gnm/actions/workflows/ci-prediction-windows.yml) [ ](https://github.com/google/gnm/actions/workflows/lint.yml) |   |

## Repository Structure

```text
gnm/
├── gnm/
│   ├── prediction/         # GNM Prediction inference and optimization suite
│   └── shape/             
