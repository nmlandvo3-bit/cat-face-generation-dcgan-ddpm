# Datasets

The original training datasets are excluded from
this repository.

## Cats Faces 64x64

- Purpose: DCGAN training.
- Images used: 15,747.
- Resolution: 64 x 64 RGB.
- Candidate publisher account: spandan2.
- Source identity: candidate source.
- License: not independently verified.

Candidate dataset page:

https://www.kaggle.com/datasets/spandan2/cats-faces-64x64-for-generative-models

The exact external distribution has not been matched
against the original local dataset fingerprints.

## Animal Faces-HQ (AFHQ)

- Purpose: DDPM training and validation.
- Cat training images: 5,153.
- Cat validation images: 500.
- Original resolution: 512 x 512.
- Processed resolution: 64 x 64 RGB.

Official project:

https://github.com/clovaai/stargan-v2#animal-faces-hq-dataset-afhq

Original download URL recorded in the acquisition record:

https://www.dropbox.com/s/t9l9o3vsx2jai3z/afhq.zip?dl=0

License recorded in the acquisition record:

https://creativecommons.org/licenses/by-nc/4.0/

Attribution:

NAVER Corporation; Choi et al. (2020).
StarGAN v2: Diverse Image Synthesis for Multiple
Domains. CVPR 2020.

## Dataset Integrity

The local dataset verification recorded 21,400
file fingerprints:

| Dataset partition | Images |
|---|---:|
| DCGAN training | 15,747 |
| DDPM training | 5,153 |
| DDPM validation | 500 |
| Total | 21,400 |

See:

- [Dataset manifest](../verification/dataset_manifest.json)
- [Dataset verification reports](../review_outputs/dataset_verification/)

Local file integrity was verified. External download
identity was not independently established.

## Redistribution

Obtain the datasets separately through their
respective sources and applicable terms.

No permission to redistribute the original datasets,
dataset-derived materials, or trained model weights
is implied by this documentation.
