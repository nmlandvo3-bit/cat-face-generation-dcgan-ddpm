# Experimental History

This document records the experimental progression
of the cat face generation project.

The repository was prepared after completion of
the original experiments. Its Git commit history
does not represent the original training dates.

## Phase 1 - Environment and Data Preparation

- Configured Python and CUDA-enabled PyTorch.
- Verified NVIDIA RTX 5070 Laptop GPU availability.
- Inspected Cat Faces and AFHQ datasets.
- Configured RGB preprocessing at 64 x 64 resolution.
- Created training and validation DataLoaders.

## Phase 2 - DCGAN Baseline V1

Implemented the initial generator, discriminator,
adversarial training loop, loss tracking, and
generated image visualization.

Evidence:
[Baseline V1](../outputs/dcgan/dcgan_baseline_v1/)

## Phase 3 - DCGAN Extended V2

Continued training from the baseline experiments
to investigate the effect of additional optimization
on image quality.

Evidence:
[Extended V2](../outputs/dcgan/dcgan_extended_v2/)

## Phase 4 - DCGAN Extended V3

Completed 100 cumulative training epochs.

Evaluated multiple saved checkpoints rather than
automatically selecting the final training epoch.

Evidence:
[Extended V3](../outputs/dcgan/dcgan_extended_v3/)

## Phase 5 - DCGAN Checkpoint Evaluation

Selected Epoch 90 for the final experiment.

Generated 100 candidate images and selected nine
images based on visual quality and facial structure.

Final sample IDs:

004, 008, 034, 079, 033, 069, 081, 075, 090.

Evidence:

- [Checkpoint evaluation](../outputs/dcgan/dcgan_checkpoint_evaluation/)
- [Final experiment](../outputs/dcgan/dcgan_final/)

## Phase 6 - DDPM Baseline V1

Implemented the diffusion training procedure using
an attention-based U-Net and epsilon prediction.

Configured a linear noise schedule with 1,000
diffusion timesteps.

Evidence:
[Baseline V1](../outputs/ddpm/ddpm_baseline_v1/)

## Phase 7 - DDPM Extended V2

Extended diffusion model training and investigated
the visual characteristics of generated images.

Identified excessive color saturation as a
remaining image quality limitation.

Evidence:
[Extended V2](../outputs/ddpm/ddpm_extended_v2/)

## Phase 8 - DDPM Optimized V3

Introduced learning-rate optimization and
exponential moving average.

Completed 40 cumulative training epochs and
12,920 optimization iterations, including
6,460 EMA updates.

Selected the Epoch 40 EMA checkpoint.

Evidence:
[Optimized V3](../outputs/ddpm/ddpm_optimized_v3/)

## Phase 9 - Final DDPM Image Selection

Generated 200 candidate images.

Selected nine final images without manual
color correction or image enhancement.

Final sample IDs:

109, 136, 179, 112, 115, 148, 057, 124, 184.

Mean chroma decreased from 0.314049 across
all generated candidates to 0.170355 across
the selected images.

This represents a 45.76% reduction attributable
to candidate selection.

## Phase 10 - Comparative Evaluation

Compared both architectures using:

- Training configurations.
- Model parameter counts.
- Training histories.
- Final generated images.
- Brightness measurements.
- Contrast measurements.
- Color chroma measurements.

Evidence:
[Comparative analysis](../outputs/comparison/)

## Phase 11 - Independent Reproducibility

Exported inference-only model resources.

Preserved original model configurations,
sampling inputs, seeds, and reference images.

Independently restored both trained models and
regenerated the 18 approved final images.

All 18 regenerated images achieved exact RGB
pixel matches in the tested CUDA environment.

Evidence:
[Independent verification](../review_outputs/)

## Phase 12 - Final Academic Submission

Prepared a definitive notebook containing the
complete implementation, saved experimental outputs,
comparative analysis, and verification results.

Added a final results overview without modifying
the original generated images.

[Portfolio edition of the final submitted notebook](../cat_face_generation_dcgan_ddpm.ipynb)