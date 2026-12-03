# Model Resources

The original inference bundle was designed to
restore the selected trained models without
requiring full training checkpoints.

## Included Resources

- DCGAN architecture configuration.
- DDPM U-Net configuration.
- DDPM scheduler configuration.
- DDPM generation configuration.
- Original sampling resources.
- Approved generated reference images.
- Model and image integrity manifests.

## Excluded Trained Weights

The following files are intentionally excluded
from regular Git history:

- inference_bundle/dcgan_generator.pt
- inference_bundle/ddpm_ema.pt

The complete original inference bundle measured
259.077 MiB.

The bundle stored here is intentionally incomplete
until the two weight files are restored.

A complete downloadable release may be provided
after publication and redistribution permissions
have been confirmed.

## Integrity

The original model manifest describes the complete
inference bundle, including the excluded weights.

It must not be interpreted as evidence that every
listed model resource is present in this repository.

[Model manifest](inference_bundle/model_manifest.json)
## Publication Note

The model manifest has been sanitized to remove
personal academic identifiers.

Its original resource fingerprints refer to the
historical inference bundle. The manifest document
itself has a different fingerprint after sanitization.
