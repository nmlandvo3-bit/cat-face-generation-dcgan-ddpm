# Development Environment

## Original Tested Configuration

| Component | Version |
|---|---|
| Operating system | Windows 11 |
| Python | 3.14.7 |
| GPU | NVIDIA RTX 5070 Laptop GPU |
| GPU memory | 11.92 GiB |
| PyTorch | 2.13.0+cu130 |
| Torchvision | 0.28.0+cu130 |
| CUDA build | 13.0 |
| Diffusers | 0.43.0 |
| Accelerate | 1.16.0 |
| NumPy | 2.5.5 |
| Pillow | 13.0.0 |
| Matplotlib | 3.11.2 |

## Environment Records

The full original package inventory is preserved in:

[requirements-original.txt](../requirements-original.txt)

The smaller requirements.txt file lists the main
non-PyTorch notebook dependencies.

## Environment Preparation

Create an isolated Python environment:

    python -m venv .venv

Activate it on Windows PowerShell:

    .\.venv\Scripts\Activate.ps1

Install PyTorch and Torchvision using the official
installation guidance appropriate for the target GPU,
operating system, Python version, and CUDA support.

https://pytorch.org/get-started/locally/

Install the listed notebook dependencies:

    python -m pip install -r requirements.txt

Register a Jupyter kernel:

    python -m ipykernel install --user --name catgen

Verify CUDA availability:

    python -c "import torch; print(torch.__version__); print(torch.cuda.is_available())"

## Important

These instructions are environment preparation
guidance, not a validated fresh installation procedure.

The original experimental notebook retains local
dataset and checkpoint dependencies.

Opening its saved results does not require
repeating model training.