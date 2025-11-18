# requirements.txt - Keyword Index

## Overview
Alphabetically organized keyword index for requirements.txt dependencies.

---

## B

### blobfile
**Type**: Package Dependency
**Category**: File I/O
**Definition**: Cloud-native file interface for local, GCS, and Azure storage.
**PyPI**: https://pypi.org/project/blobfile/
**Purpose**: Unified file handling across storage backends.
**References**: [requirements_docs.md - Package 2](requirements_docs.md#package-2-blobfile)

---

## D

### Dependencies
**Type**: Concept
**Definition**: External packages required for the project to function.
**Count**: 8 packages total (6 production, 2 development)
**References**: [requirements_docs.md - High-Level Overview](requirements_docs.md#high-level-overview)

---

## M

### mypy
**Type**: Package Dependency (Development)
**Category**: Type Checking
**Definition**: Static type checker for Python.
**Website**: https://mypy-lang.org/
**Purpose**: Enforce type annotations and catch type errors.
**References**: [requirements_docs.md - Package 3](requirements_docs.md#package-3-mypy)

---

## N

### numpy
**Type**: Package Dependency
**Category**: Numerical Computing
**Definition**: Fundamental package for scientific computing in Python.
**Website**: https://numpy.org/
**Purpose**: Array operations, math functions, numerical computing.
**References**: [requirements_docs.md - Package 4](requirements_docs.md#package-4-numpy)

---

## P

### Pillow
**Type**: Package Dependency
**Category**: Image Processing
**Definition**: Python Imaging Library (PIL) fork for image handling.
**PyPI**: https://pypi.org/project/Pillow/
**Purpose**: Load, process, and manipulate images.
**References**: [requirements_docs.md - Package 1](requirements_docs.md#package-1-pillow)

### pytest
**Type**: Package Dependency (Development)
**Category**: Testing
**Definition**: Python testing framework.
**Website**: https://docs.pytest.org/
**Purpose**: Run automated unit and integration tests.
**References**: [requirements_docs.md - Package 5](requirements_docs.md#package-5-pytest)

---

## R

### requests
**Type**: Package Dependency
**Category**: HTTP Client
**Definition**: HTTP library for making web requests.
**Website**: https://requests.readthedocs.io/
**Purpose**: Download pre-trained models from OpenAI CDN.
**References**: [requirements_docs.md - Package 6](requirements_docs.md#package-6-requests)

---

## T

### torch
**Type**: Package Dependency (Critical)
**Category**: Deep Learning Framework
**Definition**: PyTorch - core framework for neural network operations.
**Website**: https://pytorch.org/
**Purpose**: All model operations, GPU acceleration, training/inference.
**Size**: 500 MB - 2 GB
**References**: [requirements_docs.md - Package 7](requirements_docs.md#package-7-torch)

### torchvision
**Type**: Package Dependency
**Category**: Computer Vision Utilities
**Definition**: PyTorch's computer vision library.
**Website**: https://pytorch.org/vision/
**Purpose**: Image transforms, preprocessing, tensor conversions.
**References**: [requirements_docs.md - Package 8](requirements_docs.md#package-8-torchvision)

---

## Keyword Statistics

- **Total Keywords**: 8 packages
- **Production Dependencies**: 6
- **Development Dependencies**: 2
- **Critical Dependencies**: torch (framework), requests (model loading)

## Package Categories

### Core ML Framework
- **torch** - PyTorch framework
- **torchvision** - Computer vision utilities

### Data Processing
- **Pillow** - Image loading and processing
- **numpy** - Numerical computing

### I/O & Networking
- **blobfile** - Cloud-native file handling
- **requests** - HTTP requests for model downloading

### Development Tools
- **mypy** - Static type checking
- **pytest** - Testing framework

## Installation Size

| Package | Size | Required For |
|---------|------|--------------|
| torch | ~2 GB (CUDA) / ~500 MB (CPU) | Runtime |
| torchvision | ~20 MB | Runtime |
| Pillow | ~3 MB | Runtime |
| numpy | ~50 MB | Runtime (indirect) |
| requests | ~1 MB | Runtime |
| blobfile | ~1 MB | Runtime |
| mypy | ~20 MB | Development |
| pytest | ~5 MB | Development |
| **Total** | **~2.1 GB (CUDA) / ~600 MB (CPU)** | - |

## Critical Packages

1. **torch** - Absolutely required; entire model built on PyTorch
2. **requests** - Required to download pre-trained models from OpenAI CDN
3. **Pillow** - Required for image I/O in examples
4. **torchvision** - Required for preprocessing transforms

## Optional/Development Packages

1. **mypy** - Only needed for type checking during development
2. **pytest** - Only needed for running tests
3. **blobfile** - Possibly unused in released code
4. **numpy** - Indirect dependency (installed via torch/torchvision)

---

**Index Generated**: 2025-11-18
**Source File**: requirements.txt
**Total Entries**: 8
**Documentation Version**: 1.0
