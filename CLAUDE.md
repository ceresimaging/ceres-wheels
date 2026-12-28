# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

Builds ARM64 Linux wheels for Python packages not available on PyPI, primarily for AWS Graviton/Ubuntu 24.04 deployments.

## Workflows

### Generic Wheel Builder (`.github/workflows/build-wheel.yml`)
- Builds any package for ARM64
- Inputs: package (e.g., `rasterio==1.3.9`), python_version, system_deps, publish
- Uses `pip wheel --no-binary :all:` + `auditwheel repair`
- Produces `manylinux_2_39_aarch64` wheels

### Rasterio-Specific (`.github/workflows/build-rasterio-wheels.yml`)
- Only rasterio itself is built from source (`--no-binary rasterio`); the generic
  workflow uses `--no-binary :all:`, so it compiles dependencies too
- Installs `numpy<2` before the import test for rasterio 1.3.x

### In-Base-Image Builder (`.github/workflows/build-wheel-in-base-image.yml`)
- Builds inside the consumer's own image (`container:`) and skips `auditwheel`
- Inputs: package, container_image, base_label, build_constraints, publish
- Produces a plain `linux_aarch64` wheel that links the base image's system libs
- Use when the consumer image already ships the native library (a second
  vendored copy in-process is undesirable), or when its glibc predates the
  `manylinux_2_39` tag the other workflows emit
- The wheel is valid ONLY in that image; rebuild when the image's Python or
  native libraries change

### PyTorch (Manual)
- Requires EC2 m8g.8xlarge + Ubuntu 22.04
- See `pytorch/README.md` and `pytorch/setup-ec2.sh`

## Common Packages

| Package | System Deps | Notes |
|---------|-------------|-------|
| `rasterio==1.3.9` | `libgdal-dev` | needs `numpy<2`; `setup.py` imports `pkg_resources`, so cap `setuptools<82` (only the in-base-image workflow has an input for this) |
| `fiona==1.10.1` | `libgdal-dev` | |
| `timezonefinder==8.1.0` | (none) | |
| `numcodecs==0.13.1` | (none) | no cp310 aarch64 wheel on PyPI |

## Build Commands

```bash
# What the workflow does:
apt-get install -y libgdal-dev  # if needed
pip wheel package==version --no-binary :all: -w /tmp/wheels/
auditwheel repair wheel.whl -w dist/ --plat manylinux_2_39_aarch64
```

## Key Details

- Runner: `ubuntu-24.04-arm` (native ARM64)
- Target: glibc 2.39+ (Ubuntu 24.04+); the PyTorch wheel is glibc 2.35, cp310 only
- Python: 3.10, 3.11, 3.12
- `auditwheel repair` vendors native libs into the wheel (the published rasterio
  1.3.9 and fiona 1.10.1 wheels bundle GDAL 3.8.4 in `<package>.libs/`). Only
  wheels that skip it (in-base-image, the old `rasterio-1.4.3-arm64` release)
  link the target's system libs
- All workflows are `workflow_dispatch` only; `publish: true` creates a GitHub
  Release tagged `<package>-<version>-py<python>-arm64` (in-base-image:
  `<package>-<version>-<python_tag>-<base_label>-arm64`)
- Actions are pinned to commit SHAs with a version comment; Dependabot bumps them
