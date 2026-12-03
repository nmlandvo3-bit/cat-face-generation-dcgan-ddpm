# Methodology

## Dataset Preparation

DCGAN was trained using 15,747 Cat Faces images.

DDPM was trained using 5,153 AFHQ cat images,
with an additional 500 validation images.

Both models used RGB images at 64 x 64 resolution.

## DCGAN Architecture

The generator transforms 100-dimensional latent
vectors into RGB images using transposed
convolutions, batch normalization, ReLU, and Tanh.

The discriminator evaluates generated and real
images during adversarial training.

Parameter counts:

- Generator: 3,576,704.
- Discriminator: 2,765,568.
- Total: 6,342,272.

Training configuration:

- Batch size: 128.
- Cumulative epochs: 100.
- Total training iterations: 12,400.
- Selected checkpoint: Epoch 90.

## DDPM Architecture

An attention-based U-Net predicts the Gaussian
noise introduced during forward diffusion.

The reverse diffusion process progressively
removes noise to generate images.

Configuration:

- Parameters: 63,151,235.
- Training batch size: 16.
- Diffusion timesteps: 1,000.
- Reverse diffusion steps: 1,000.
- Linear beta schedule.
- Beta start: 0.001.
- Beta end: 0.02.
- Prediction target: epsilon.
- Cumulative epochs: 40.
- Optimization iterations: 12,920.
- EMA updates: 6,460.
- Selected checkpoint: Epoch 40 EMA.

The selected checkpoint achieved a recorded
validation noise prediction MSE of 0.01508965.

## Final Image Evaluation

Candidate images were visually inspected for:

- Recognizable cat facial structure.
- Eye and nose placement.
- Facial symmetry and proportions.
- Fur appearance.
- Natural coloration.
- Visible generation artifacts.

Nine images were selected from each model.

## Selected Image Statistics

| Measurement | DCGAN | DDPM |
|---|---:|---:|
| Mean chroma | 0.09025703 | 0.17036516 |
| Mean brightness | 0.46487700 | 0.68158890 |
| Mean contrast | 0.16666695 | 0.16474621 |

These measurements describe the selected 8-bit
RGB image collections.

## Evaluation Limitations

The architectures were trained on different datasets.

Final images were manually selected from larger
generated candidate collections.

The experiments do not establish that either
architecture universally outperforms the other.

Adversarial losses and diffusion noise prediction
losses are different objectives and should not be
directly compared as equivalent performance metrics.

No distribution-wide FID or KID result is claimed.

The complete implementation and recorded experiment
configurations are available in the final notebook.