# Cat Face Generation - DCGAN and DDPM

A comparative implementation of Deep Convolutional
Generative Adversarial Networks (DCGAN) and Denoising
Diffusion Probabilistic Models (DDPM) for realistic
cat face generation.

The project covers the complete experimental workflow,
including dataset inspection, preprocessing, model
implementation, GPU training, checkpoint evaluation,
hyperparameter optimization, exponential moving
average (EMA), image quality analysis, and independent
reproducibility verification.

![Python](https://img.shields.io/badge/Python-3.14-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-orange)
![CUDA](https://img.shields.io/badge/NVIDIA-CUDA-76B900)
![Diffusers](https://img.shields.io/badge/Hugging%20Face-Diffusers-yellow)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

## Explore the Project

- **[View the complete experimental notebook](cat_face_generation_dcgan_ddpm.ipynb)**
- [Complete experimental history](docs/experiment_history.md)
- [Model methodology](docs/methodology.md)
- [Independent reproducibility documentation](docs/reproducibility.md)
- [Dataset sources and attribution](data/README.md)

The notebook contains the complete implementation,
training experiments, generated images, and saved
evaluation results.

The saved outputs can be inspected without retraining.

## Table of Contents

- [Final Results](#final-results)
- [Project Highlights](#project-highlights)
- [Project Objectives](#project-objectives)
- [Datasets](#datasets)
- [Dataset Sources and Attribution](#dataset-sources-and-attribution)
- [Model Architectures](#model-architectures)
- [Experimental Progression](#experimental-progression)
- [Training Performance](#training-performance)
- [DDPM Color Stability Investigation](#ddpm-color-stability-investigation)
- [Independent Image Reproduction](#independent-image-reproduction)
- [Development Environment](#development-environment)
- [Repository Structure](#repository-structure)
- [Notebook](#notebook)
- [Model Resources](#model-resources)
- [Limitations](#limitations)
- [Academic Context](#academic-context)
- [References](#references)
- [Technical Documentation](#technical-documentation)

## Final Results

Both generative models produce a final 3 x 3 grid
of nine selected cat face images at a resolution
of 64 x 64 pixels.

![DCGAN and DDPM final comparison](outputs/comparison/dcgan_vs_ddpm_final_images.png)

The final images are unmodified model-generated
samples. No manual color correction or image
enhancement was applied.

## Project Highlights

| Metric | Result |
|---|---:|
| DCGAN training epochs | 100 |
| DDPM training epochs | 40 |
| DCGAN generator parameters | 3,576,704 |
| DDPM U-Net parameters | 63,151,235 |
| DCGAN training iterations | 12,400 |
| DDPM optimization iterations | 12,920 |
| DDPM EMA updates | 6,460 |
| Final approved images | 18 |
| Independently reproduced images | 18/18 |
| Verified dataset fingerprints | 21,400 |
| Preserved experimental artifacts | 1,141 |
| Portable inference bundle | 259.077 MiB |

## Project Objectives

- Implement and train DCGAN for cat face generation.
- Implement DDPM using an attention-based U-Net.
- Investigate the impact of extended training.
- Evaluate and select appropriate model checkpoints.
- Investigate diffusion model color instability.
- Improve diffusion training using learning-rate
  optimization and exponential moving average.
- Evaluate the visual quality of generated images.
- Compare the characteristics of both architectures.
- Verify independent model restoration and inference.

## Datasets

| Dataset | Purpose | Images |
|---|---|---:|
| Cat Faces | DCGAN training | 15,747 |
| AFHQ Cat Training | DDPM training | 5,153 |
| AFHQ Cat Validation | DDPM evaluation | 500 |

All training images were processed into RGB tensors
at a resolution of 64 x 64 pixels.

The original AFHQ images were resized from
512 x 512 pixels for computational efficiency.

The original training datasets are not redistributed
with this repository.

Dataset file identities are recorded in the
[dataset integrity manifest](verification/dataset_manifest.json).

## Dataset Sources and Attribution

| Dataset | Source | Usage |
|---|---|---|
| Cats Faces 64x64 | [Kaggle - spandan2](https://www.kaggle.com/datasets/spandan2/cats-faces-64x64-for-generative-models) | DCGAN training |
| Animal Faces-HQ | [Official StarGAN v2 project](https://github.com/clovaai/stargan-v2#animal-faces-hq-dataset-afhq) | DDPM training and validation |

The Kaggle dataset is a candidate source. Its exact
download identity and license have not been verified.

The original acquisition record identifies the official
AFHQ distribution and its CC BY-NC 4.0 license.

AFHQ attribution: NAVER Corporation; Choi et al.,
StarGAN v2: Diverse Image Synthesis for Multiple
Domains, CVPR 2020.

The original datasets are not redistributed.
See [Dataset Documentation](data/README.md) for
additional provenance and licensing information.

## Model Architectures

### DCGAN

The DCGAN implementation consists of a convolutional
generator and discriminator trained through
adversarial optimization.

| Component | Configuration |
|---|---|
| Latent dimension | 100 |
| Image resolution | 64 x 64 |
| Output channels | 3 |
| Generator parameters | 3,576,704 |
| Discriminator parameters | 2,765,568 |
| Training batch size | 128 |
| Completed epochs | 100 |
| Selected checkpoint | Epoch 90 |

The generator uses transposed convolutions,
batch normalization, ReLU activations, and a
final Tanh activation.

### DDPM

The diffusion model uses an attention-based U-Net
to predict the noise introduced during the
forward diffusion process.

The reverse diffusion process progressively
removes noise to generate new images.

| Component | Configuration |
|---|---|
| Model parameters | 63,151,235 |
| Image resolution | 64 x 64 |
| Training batch size | 16 |
| Training timesteps | 1,000 |
| Reverse diffusion steps | 1,000 |
| Beta schedule | Linear |
| Beta start | 0.001 |
| Beta end | 0.02 |
| Prediction target | Epsilon |
| Completed epochs | 40 |
| Selected checkpoint | Epoch 40 EMA |

## Experimental Progression

### Stage 1 - Environment and Dataset Preparation

- Configured a CUDA-enabled PyTorch environment.
- Verified NVIDIA GPU availability.
- Inspected dataset structure and image properties.
- Implemented image preprocessing and DataLoaders.

### Stage 2 - DCGAN Development

- Implemented the baseline generator and discriminator.
- Conducted initial adversarial training.
- Extended training through multiple experimental stages.
- Evaluated multiple saved checkpoints.
- Completed 100 cumulative training epochs.
- Selected Epoch 90 for final image generation.
- Generated 100 candidate images.
- Selected nine final images.

### Stage 3 - DDPM Development

- Implemented the forward diffusion process.
- Configured the U-Net noise prediction architecture.
- Implemented reverse diffusion sampling.
- Conducted baseline and extended training experiments.
- Investigated excessive image color saturation.

### Stage 4 - DDPM Optimization

- Adjusted the training learning rate.
- Incorporated exponential moving average.
- Continued training through Epoch 40.
- Evaluated validation noise prediction performance.
- Generated 200 final candidate images.
- Selected nine final images.

### Stage 5 - Comparative Evaluation

- Compared model architectures and training configurations.
- Evaluated generated image brightness, contrast,
  and color chroma.
- Compared the visual characteristics of selected outputs.
- Documented experimental limitations.

### Stage 6 - Independent Reproducibility

- Exported inference-only model weights.
- Preserved original sampling inputs and seeds.
- Reconstructed both model architectures independently.
- Verified strict model state dictionary restoration.
- Regenerated all 18 approved images.
- Confirmed exact pixel reproduction in the tested
  NVIDIA CUDA environment.

## Training Performance

The training histories document the optimization
process for both generative architectures.

DCGAN completed 100 cumulative training epochs,
while DDPM completed 40 cumulative training epochs.

### DCGAN - Extended V3

![DCGAN - Extended V3 training loss](outputs/dcgan/dcgan_extended_v3/v3_epoch_loss_curve.png)

### DCGAN - Extended V3

![DCGAN - Extended V3 training loss](outputs/dcgan/dcgan_extended_v3/v3_iteration_loss_curve.png)

### Training Configuration and Performance

![Training performance comparison](outputs/comparison/training_performance_comparison.png)

### Training Evidence

- [DCGAN baseline](outputs/dcgan/dcgan_baseline_v1/)
- [DCGAN extended training](outputs/dcgan/dcgan_extended_v3/)
- [DDPM baseline](outputs/ddpm/ddpm_baseline_v1/)
- [DDPM optimized training](outputs/ddpm/ddpm_optimized_v3/)
- [Comparative analysis](outputs/comparison/)

DCGAN adversarial losses and DDPM noise prediction
losses represent different training objectives.
Their numerical values should not be directly
compared as equivalent performance metrics.

## DDPM Color Stability Investigation

Excessive color saturation was identified during
the diffusion model evaluation.

The final selection was evaluated against the
original generated candidate collection and the
AFHQ validation images.

| Image collection | Mean chroma |
|---|---:|
| Real AFHQ validation images | 0.120947 |
| All 200 generated candidates | 0.314049 |
| Nine selected DDPM images | 0.170355 |

The selected collection achieved a 45.76% reduction
in mean chroma relative to the full generated
candidate collection.

This reduction reflects candidate selection,
not post-processing or a measured improvement
across the entire generative distribution.

## Independent Image Reproduction

### DCGAN - Epoch 90

![DCGAN independent reproduction](review_outputs/independent_20261127_221131_167617/dcgan_independent_reproduction.png)

### DDPM - Epoch 40 EMA

![DDPM independent reproduction](review_outputs/independent_20261127_221131_167617/ddpm_independent_reproduction.png)

| Reproducibility measurement | DCGAN | DDPM |
|---|---:|---:|
| Verified model state entries | 25/25 | 382/382 |
| Independently regenerated images | 9 | 9 |
| Exact RGB pixel matches | 9/9 | 9/9 |
| Mean pixel match | 100% | 100% |
| Maximum RGB pixel difference | 0 | 0 |
| Exact output tensor matches | Not measured | 9/9 |

Exact reproduction was demonstrated on the original
NVIDIA RTX 5070 Laptop GPU environment.

Identical numerical results are not guaranteed
across different GPU architectures or software versions.

## Development Environment

| Component | Original configuration |
|---|---|
| Operating system | Windows 11 |
| Python | 3.14.7 |
| PyTorch | 2.13.0+cu130 |
| Torchvision | 0.28.0+cu130 |
| CUDA | 13.0 |
| GPU | NVIDIA RTX 5070 Laptop GPU |
| GPU memory | 11.92 GiB |
| Diffusers | 0.43.0 |
| Accelerate | 1.16.0 |
| NumPy | 2.5.5 |
| Pillow | 13.0.0 |
| Matplotlib | 3.11.2 |

The complete historical package inventory is available
in [requirements-original.txt](requirements-original.txt).

## Repository Structure

    cat-face-generation-dcgan-ddpm/
    |
    |-- cat_face_generation_dcgan_ddpm.ipynb
    |-- README.md
    |-- requirements.txt
    |-- requirements-original.txt
    |-- data/
    |-- docs/
    |-- models/
    |   `-- inference_bundle/
    |-- outputs/
    |   |-- dcgan/
    |   |-- ddpm/
    |   `-- comparison/
    |-- review_outputs/
    `-- verification/

## Notebook

The repository contains one definitive notebook:

[Complete Experimental Notebook](cat_face_generation_dcgan_ddpm.ipynb)

This is the portfolio edition of the final academic submission, containing
the original implementation, training experiments,
saved figures, evaluation results, and conclusions.

The notebook is a privacy-sanitized portfolio
edition derived from the final academic submission.
The original experimental figures, generated images,
and quantitative results are preserved.

It can be inspected without repeating training.

Full execution requires the appropriate local
datasets, model checkpoints, original resource
directories, and a compatible CUDA environment.

This repository is an experimental archive,
not a fully self-contained Run All implementation.

## Model Resources

The original inference-only model bundle was
reduced from approximately 1,037.359 MiB of
training checkpoints to 259.077 MiB.

This represents a 75.03% reduction in storage
requirements while retaining the original trained
inference weights and essential sampling resources.

The repository includes model configurations,
sampling resources, approved reference images,
and integrity manifests.

The large trained weights are not stored in
regular Git history.

The complete inference bundle will be distributed
separately if publication permissions permit.

## Limitations

- Generated images have a resolution of 64 x 64.
- Some DDPM samples exhibit residual color saturation
  and softness.
- The two models use different training datasets.
- Final images were selected from larger candidate
  collections.
- Selected-image statistics are not representative
  of the entire generative distribution.
- Exact cross-hardware reproducibility has not
  been established.
- The archived notebook retains dependencies
  from the original experimental environment.

## Academic Context

Developed as Assignment 3 for a Generative AI
course at National Dong Hwa University.

The implementation was developed from course
reference materials and extended through
additional training, optimization, evaluation,
and reproducibility experiments.

## References

- Goodfellow et al. (2014).
  Generative Adversarial Nets.
  https://arxiv.org/abs/1406.2661

- Radford et al. (2015).
  Unsupervised Representation Learning with Deep
  Convolutional Generative Adversarial Networks.
  https://arxiv.org/abs/1511.06434

- Ho et al. (2020).
  Denoising Diffusion Probabilistic Models.
  https://arxiv.org/abs/2006.11239

- Choi et al. (2020).
  StarGAN v2: Diverse Image Synthesis for
  Multiple Domains.
  https://github.com/clovaai/stargan-v2

- PyTorch
  https://pytorch.org/

- Hugging Face Diffusers
  https://github.com/huggingface/diffusers

## Author

Mlandvo Welcome Nkambule

Computer Science and Information Engineering
National Dong Hwa University, Taiwan
## Technical Documentation

| Document | Description |
|---|---|
| [Experimental History](docs/experiment_history.md) | Complete experimental progression |
| [Methodology](docs/methodology.md) | Model architectures and evaluation |
| [Reproducibility](docs/reproducibility.md) | Independent model restoration and verification |
| [Development Environment](docs/environment.md) | Original software and GPU configuration |
| [Dataset Documentation](data/README.md) | Dataset preparation and integrity |
| [Model Resources](models/README.md) | Inference bundle and weight availability |
| [Verification Records](verification/README.md) | Historical verification reports |
