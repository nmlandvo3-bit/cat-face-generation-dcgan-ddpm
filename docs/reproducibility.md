# Reproducibility

## Historical Reproducibility Experiment

Both trained models were restored independently
using exported inference-only resources.

The independent experiment did not require the
original training datasets or full training
checkpoints.

## DCGAN

- Selected checkpoint: Epoch 90.
- Verified model state entries: 25/25.
- Final regenerated images: 9.
- Exact RGB pixel matches: 9/9.
- Maximum RGB pixel difference: 0.

Exact floating-point output tensor equivalence
was not established for DCGAN.

## DDPM

- Selected checkpoint: Epoch 40 EMA.
- Verified model state entries: 382/382.
- Original sampling batches restored: 8.
- Final regenerated images: 9.
- Exact output tensor matches: 9/9.
- Exact RGB pixel matches: 9/9.
- Maximum RGB pixel difference: 0.

## Independent Verification Evidence

[Independent inference report](../review_outputs/independent_20261127_221131_167617/independent_inference_report.json)

[Model restoration report](../review_outputs/independent_20261127_221131_167617/restoration_report.json)

## Dataset Integrity

The original dataset identity verification
confirmed 21,400 file fingerprints.

[Dataset manifest](../verification/dataset_manifest.json)

[Dataset verification results](../review_outputs/dataset_verification/)

## Notebook Integrity

The published notebook is a privacy-sanitized edition
derived from the final academic submission.

Portfolio notebook:

[cat_face_generation_dcgan_ddpm.ipynb](../cat_face_generation_dcgan_ddpm.ipynb)

SHA-256:

6ced0494c824987d081af916a1f6d823dfbda1b2652537b2cac5baec2e9414af

The sanitization preserved 208 notebook cells,
105 code cells, 104 experimental image outputs,
and two overview image attachments.

The original academic submission remains unchanged
in the local project.

The historical assignment verification report predates
the portfolio changes and does not certify the current
portfolio notebook fingerprint.

## Current Repository Limitations

The large trained model weights are intentionally
excluded from regular Git history.

Consequently, the inference bundle stored in this
repository is incomplete until the missing weights
are restored.

The independent inference notebook is not
distributed in this repository.

The saved independent verification results are
historical experimental evidence, not an executable
standalone verification workflow.

Exact reproduction was demonstrated in the original
tested hardware and software environment. Identical
results across different environments are not guaranteed.