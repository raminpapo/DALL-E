# requirements.txt Documentation

## File Metadata

- **File Path**: `requirements.txt`
- **File Type**: Python Dependency Specification
- **Lines**: 9 (8 packages + 1 blank line)
- **Primary Purpose**: Define project dependencies for installation
- **Last Modified**: 2021-03-30 (repository commit date)
- **Format**: pip requirements file
- **Related Files**:
  - [setup.py](setup_docs.md) - Reads and uses this file
  - [README.md](README_docs.md) - References pip install (uses these deps)

## Original Source

```text
Pillow
blobfile
mypy
numpy
pytest
requests
torch
torchvision
```

## High-Level Overview

This requirements.txt file specifies the **Python package dependencies** for the DALL-E discrete VAE project. It lists 8 packages required to run, develop, and test the codebase.

### Purpose

**Primary Functions**:
1. **Installation**: Used by `setup.py` to install dependencies automatically
2. **Development**: Allows developers to recreate the exact environment
3. **Documentation**: Records all external libraries needed
4. **Reproducibility**: Ensures consistent behavior across installations

### Dependency Categories

```
requirements.txt (8 packages)
├── Core ML Framework (2)
│   ├── torch (PyTorch)
│   └── torchvision
├── Data Processing (2)
│   ├── Pillow (images)
│   └── numpy (arrays)
├── I/O & Networking (2)
│   ├── blobfile (file handling)
│   └── requests (HTTP)
└── Development Tools (2)
    ├── mypy (type checking)
    └── pytest (testing)
```

## Detailed Walkthrough

### Package 1: Pillow

```text
Pillow
```

**Type**: Production dependency
**Category**: Image processing
**PyPI**: https://pypi.org/project/Pillow/

**Description**: Python Imaging Library (PIL) fork; the de facto standard for image handling in Python.

**Used For**:
- Loading images from disk (JPEG, PNG, etc.)
- Image format conversion
- Resizing and cropping (preprocessing)
- Color space conversions (RGB)

**Usage in DALL-E**:
- Referenced in usage.ipynb for loading images
- Preprocessing images before encoding
- Displaying results

**Version Considerations**:
- No version pinned (accepts any version)
- Modern Pillow versions: 8.x-10.x in 2021
- May need specific version for compatibility

**Size**: ~2-3 MB

**Key Features Used**:
- `PIL.Image.open()` - Load images
- `PIL.Image.LANCZOS` - High-quality resampling
- Integration with numpy/torch

### Package 2: blobfile

```text
blobfile
```

**Type**: Production dependency
**Category**: File I/O
**PyPI**: https://pypi.org/project/blobfile/
**GitHub**: https://github.com/christopher-hesse/blobfile

**Description**: Cloud-native file interface supporting local files, Google Cloud Storage, and Azure Blob Storage.

**Why This Is Unusual**:
- Most projects use standard `open()` or cloud-specific libraries
- blobfile provides unified interface across storage backends
- Suggests OpenAI's infrastructure uses cloud storage

**Used For**:
- Loading model weights from URLs or cloud storage
- Reading/writing files with cloud transparency
- Potentially used in original training infrastructure

**Usage in DALL-E**:
- Not directly visible in released code
- Likely used in internal training scripts (not released)
- Possibly for model weight loading

**Version**: Not pinned (flexible)
**Size**: ~50 KB
**Dependencies**: google-cloud-storage, azure-storage-blob (optional)

**Key Features**:
- `blobfile.BlobFile()` - Unified file interface
- Supports `gs://` and `https://` URLs
- Transparent local/cloud switching

### Package 3: mypy

```text
mypy
```

**Type**: Development dependency
**Category**: Type checking / Code quality
**PyPI**: https://pypi.org/project/mypy/
**Website**: https://mypy-lang.org/

**Description**: Static type checker for Python; enforces type annotations.

**Purpose**:
- Catch type errors before runtime
- Improve code quality and maintainability
- Enable IDE autocomplete and refactoring

**Usage in DALL-E**:
- Code uses type annotations extensively
- Example: `def load_model(path: str, device: torch.device = None) -> nn.Module`
- Enforces correct usage of encoder/decoder

**Not Required for Users**:
- Only needed for development
- Not used at runtime
- Could be in dev-requirements.txt separately

**Version**: Not pinned
**Size**: ~20 MB
**Python Version**: Requires Python 3.6+

**Type Annotations in Codebase**:
```python
# From dall_e/__init__.py
def load_model(path: str, device: torch.device = None) -> nn.Module

# From dall_e/encoder.py
n_in: int = attr.ib(validator=lambda i, a, x: x >= 1)

# From dall_e/utils.py
def map_pixels(x: torch.Tensor) -> torch.Tensor
```

### Package 4: numpy

```text
numpy
```

**Type**: Production dependency
**Category**: Numerical computing
**PyPI**: https://pypi.org/project/numpy/
**Website**: https://numpy.org/

**Description**: Fundamental package for scientific computing in Python.

**Why It's Needed**:
- Foundation for PyTorch tensors
- Array operations
- Math functions
- Image data representation

**Used For**:
- Not directly imported in released code (surprisingly)
- Indirect dependency of torch and torchvision
- Likely used in preprocessing pipelines

**Version**: Not pinned
- 2021 versions: 1.19-1.21
- Modern versions: 1.26+

**Size**: ~15-50 MB (varies by platform)
**Performance**: Compiled C/Fortran backends for speed

**Common Operations** (typical usage):
```python
import numpy as np

# Image to array
img_array = np.array(pil_image)

# Normalization
normalized = (img_array - mean) / std

# Array operations
reshaped = img_array.reshape(3, 256, 256)
```

### Package 5: pytest

```text
pytest
```

**Type**: Development dependency
**Category**: Testing framework
**PyPI**: https://pypi.org/project/pytest/
**Website**: https://docs.pytest.org/

**Description**: Python testing framework; industry standard for unit testing.

**Purpose**:
- Run automated tests
- Ensure code correctness
- Catch regressions

**Usage in DALL-E**:
- Implies tests exist (though not included in release)
- Run with: `pytest` command
- Tests likely in `tests/` directory (not released)

**Not Required for Users**:
- Only for development
- Not needed to use the package

**Version**: Not pinned
**Size**: ~5 MB

**Typical Test Structure** (inferred):
```python
# tests/test_encoder.py (not in release)
import pytest
import torch
from dall_e import Encoder

def test_encoder_shape():
    encoder = Encoder()
    input = torch.rand(1, 3, 256, 256)
    output = encoder(input)
    assert output.shape == (1, 8192, 32, 32)

def test_encoder_invalid_input():
    encoder = Encoder()
    input = torch.rand(1, 3, 128, 128)  # Wrong size
    with pytest.raises(ValueError):
        encoder(input)
```

### Package 6: requests

```text
requests
```

**Type**: Production dependency
**Category**: HTTP client
**PyPI**: https://pypi.org/project/requests/
**Website**: https://requests.readthedocs.io/

**Description**: HTTP library for Python; de facto standard for making web requests.

**Used For**:
- Downloading pre-trained models from OpenAI CDN
- HTTP GET requests to fetch model weights
- Error handling for network issues

**Direct Usage**:
```python
# From dall_e/__init__.py lines 11-14
if path.startswith('http://') or path.startswith('https://'):
    resp = requests.get(path)
    resp.raise_for_status()
    with io.BytesIO(resp.content) as buf:
        return torch.load(buf, map_location=device)
```

**Why It's Critical**:
- Usage notebook downloads models: `https://cdn.openai.com/dall-e/encoder.pkl`
- Without requests, users must download manually
- Enables seamless "pip install and go" experience

**Version**: Not pinned
**Size**: ~250 KB
**Dependencies**: urllib3, certifi, charset-normalizer, idna

**Error Handling**:
```python
resp.raise_for_status()  # Raises exception for 4xx/5xx errors
```

**Potential Issues**:
- Network timeouts (large model files ~650 MB each)
- SSL certificate validation failures
- Proxy configuration needs

### Package 7: torch

```text
torch
```

**Type**: Production dependency (CRITICAL)
**Category**: Deep learning framework
**PyPI**: https://pypi.org/project/torch/
**Website**: https://pytorch.org/

**Description**: PyTorch - the core deep learning framework used for DALL-E VAE.

**Why It's Critical**:
- Entire model built on PyTorch
- All neural network operations
- GPU acceleration
- Model loading/saving

**Version**: Not pinned
- 2021 stable: 1.7-1.9
- Modern: 2.0+
- **CRITICAL**: Version compatibility important

**Size**: 500 MB - 2 GB (varies by CUDA version)
- CPU-only: ~500 MB
- CUDA 11.x: ~2 GB
- CUDA 12.x: ~2 GB

**Components Used**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

# Model components
nn.Module, nn.Sequential, nn.ReLU, nn.MaxPool2d, nn.Upsample
nn.Parameter

# Operations
F.conv2d

# Utilities
torch.load, torch.save
torch.device
torch.Tensor
```

**Installation Variants**:
```bash
# CPU only
pip install torch

# With CUDA 11.x
pip install torch --index-url https://download.pytorch.org/whl/cu118

# With CUDA 12.x
pip install torch --index-url https://download.pytorch.org/whl/cu121
```

**Version Compatibility Risk**:
- Older models may not load in newer PyTorch (pickle protocol changes)
- API changes between versions
- Should probably pin to `torch>=1.7,<2.0` for safety

### Package 8: torchvision

```text
torchvision
```

**Type**: Production dependency
**Category**: Computer vision utilities
**PyPI**: https://pypi.org/project/torchvision/
**Website**: https://pytorch.org/vision/

**Description**: PyTorch's computer vision library; image transforms and utilities.

**Used For**:
- Image preprocessing transforms
- Tensor ↔ PIL Image conversion
- Common CV operations

**Direct Usage**:
```python
# From usage.ipynb
import torchvision.transforms as T
import torchvision.transforms.functional as TF

# Preprocessing
TF.resize(img, s, interpolation=PIL.Image.LANCZOS)
TF.center_crop(img, output_size=2 * [target_image_size])
T.ToTensor()(img)
T.ToPILImage(mode='RGB')(x[0])
```

**Key Features Used**:
- `T.ToTensor()` - Convert PIL Image to tensor
- `T.ToPILImage()` - Convert tensor to PIL Image
- `TF.resize()` - Resize with interpolation
- `TF.center_crop()` - Crop to target size

**Version**: Not pinned
- Should match torch version
- 2021: 0.8-0.10
- Modern: 0.15+

**Size**: ~5-20 MB
**Dependencies**: Pillow, numpy, torch (must match versions)

**Version Compatibility**:
```python
# torchvision version must match torch
# torch 1.9.0 → torchvision 0.10.0
# torch 1.10.0 → torchvision 0.11.0
# Mismatch can cause errors
```

## Dependency Graph

```
DALL-E Package
├── torch (required for all model code)
│   └── numpy (indirect dependency)
├── torchvision (required for preprocessing)
│   ├── torch
│   ├── Pillow
│   └── numpy
├── Pillow (required for image I/O)
├── requests (required for model downloading)
├── blobfile (potentially unused in release)
├── numpy (indirect via torch/torchvision)
├── mypy (dev only, type checking)
└── pytest (dev only, testing)
```

## Version Pinning Analysis

**Current State**: No version pins (all packages accept latest)

**Risks**:
1. **Breaking Changes**: New package versions may break code
2. **Reproducibility**: Different installs may behave differently
3. **Security**: No control over vulnerable versions

**Example Failures**:
```bash
# torch 2.0 changes API
# Old code: model.to(device)
# Might fail with: AttributeError in newer versions

# Pillow 10.0 changes Image.ANTIALIAS → Image.LANCZOS
# Code using ANTIALIAS breaks
```

**Recommended Pinning**:
```text
Pillow>=8.0,<11.0
blobfile>=2.0,<3.0
mypy>=0.900,<1.0
numpy>=1.19,<2.0
pytest>=6.0,<8.0
requests>=2.25,<3.0
torch>=1.7,<2.0
torchvision>=0.8,<1.0
```

## Installation Analysis

### How It's Used

**By setup.py**:
```python
# From setup.py lines 3-5
def parse_requirements(filename):
    lines = (line.strip() for line in open(filename))
    return [line for line in lines if line and not line.startswith("#")]

# From setup.py line 15
install_requires=parse_requirements('requirements.txt')
```

**Installation Process**:
1. User runs: `pip install DALL-E`
2. pip reads setup.py
3. setup.py reads requirements.txt
4. pip installs all dependencies
5. pip installs DALL-E package

**Direct Usage**:
```bash
# Developers can also install directly
pip install -r requirements.txt
```

### Total Installation Size

| Package | Size | Type |
|---------|------|------|
| torch | ~2 GB | CUDA version |
| torchvision | ~20 MB | - |
| Pillow | ~3 MB | - |
| numpy | ~50 MB | - |
| requests | ~1 MB | - |
| blobfile | ~1 MB | - |
| mypy | ~20 MB | Dev |
| pytest | ~5 MB | Dev |
| **Total** | **~2.1 GB** | With CUDA |
| **Total** | **~600 MB** | CPU only |

### Installation Time

**Typical Installation** (cold cache, good connection):
- torch (CUDA): 3-5 minutes
- Other deps: 1-2 minutes
- DALL-E package: 5 seconds
- **Total**: 5-10 minutes

**With cache** (reinstall):
- All packages: 30-60 seconds

## Performance & Security Notes

### Performance Considerations

**Installation Performance**:
- torch is by far the largest dependency
- Pre-built wheels available for common platforms
- Building from source (if wheel unavailable): 30+ minutes

**Runtime Performance**:
- torch enables GPU acceleration (10-100× speedup)
- numpy uses optimized BLAS libraries
- Pillow uses compiled C code for image operations

**Optimization**:
```bash
# Install CPU-only torch for faster install
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu

# Use built binaries (not source)
pip install --only-binary=:all: DALL-E
```

### Security Considerations

#### 1. **Dependency Vulnerabilities**

**Risk**: Dependencies may have known security vulnerabilities

**Check for Vulnerabilities**:
```bash
# Install safety
pip install safety

# Audit dependencies
safety check --file requirements.txt

# Or use pip-audit
pip install pip-audit
pip-audit -r requirements.txt
```

**Common Vulnerabilities**:
- Pillow: Image parsing vulnerabilities (RCE, DoS)
- requests: SSL/TLS handling issues
- torch: Pickle deserialization (arbitrary code execution)

**Mitigation**:
- Regular updates: `pip install --upgrade`
- Pin to patched versions
- Monitor security advisories

#### 2. **Malicious Packages**

**Risk**: Typosquatting or compromised packages on PyPI

**Mitigation**:
```bash
# Verify package hashes
pip install --require-hashes -r requirements.txt

# Use private PyPI mirror
pip install --index-url https://your-private-pypi.com/simple/

# Verify package signatures
pip install --verify <package>
```

#### 3. **Arbitrary Code Execution via torch.load**

**Risk**: `torch.load()` uses pickle, which can execute arbitrary code

**Vulnerability**:
```python
# From dall_e/__init__.py
return torch.load(buf, map_location=device)  # UNSAFE for untrusted sources
```

**Mitigation**:
- Only load models from trusted sources (OpenAI CDN)
- Consider `torch.load(..., weights_only=True)` (PyTorch 1.13+)
- Validate model checksums before loading

#### 4. **Supply Chain Attacks**

**Risk**: Compromised dependencies could inject malicious code

**Mitigation**:
- Pin dependency versions (lock file)
- Use `pip-compile` to generate locked requirements
- Verify package checksums
- Use dependency scanning in CI/CD

**Example Locked Requirements**:
```bash
# Generate locked requirements
pip-compile requirements.txt -o requirements.lock

# Install from locked file
pip install -r requirements.lock
```

## Related Files

### Direct Dependencies

1. **[setup.py](setup_docs.md)**
   - **Relationship**: Reads this file to get dependencies
   - **Function**: `parse_requirements('requirements.txt')`
   - **Line**: 15

2. **[README.md](README_docs.md)**
   - **Relationship**: Installation requires these dependencies
   - **Command**: `pip install DALL-E` triggers dependency installation

### Files That Use These Packages

3. **[dall_e/__init__.py](dall_e/__init___py_docs.md)**
   - Uses: `torch`, `requests`
   - Imports: `torch.nn`, `requests.get`

4. **[dall_e/encoder.py](dall_e/encoder_py_docs.md)**
   - Uses: `torch`, `numpy`
   - Imports: `torch.nn`, `torch.nn.functional`

5. **[dall_e/decoder.py](dall_e/decoder_py_docs.md)**
   - Uses: `torch`, `numpy`
   - Imports: `torch.nn`, `torch.nn.functional`

6. **[dall_e/utils.py](dall_e/utils_py_docs.md)**
   - Uses: `torch`
   - Imports: `torch`, `torch.nn`, `torch.nn.functional`

7. **[notebooks/usage.ipynb](notebooks/usage_ipynb_docs.md)**
   - Uses: `torch`, `torchvision`, `Pillow`, `requests`
   - All dependencies exercised in example

## Tests / How to Run

### Validate Requirements File

```bash
# Check syntax
python -c "
with open('requirements.txt') as f:
    for line in f:
        line = line.strip()
        if line and not line.startswith('#'):
            print(f'Package: {line}')
"

# Install all dependencies
pip install -r requirements.txt

# Verify all imports work
python -c "
import torch
import torchvision
import PIL
import numpy
import requests
import blobfile
print('✓ All production dependencies importable')
"

# Verify dev tools
python -c "
import pytest
import mypy
print('✓ All dev dependencies importable')
"
```

### Dependency Audit

```bash
# List installed versions
pip list | grep -E 'torch|Pillow|numpy|requests|pytest|mypy|blobfile'

# Check for outdated packages
pip list --outdated | grep -E 'torch|Pillow|numpy|requests|pytest|mypy|blobfile'

# Generate dependency tree
pip install pipdeptree
pipdeptree -p DALL-E
```

### Security Audit

```bash
# Check for vulnerabilities
safety check

# Or use pip-audit
pip-audit
```

---

**Document Generated**: 2025-11-18
**Source Commit**: 5be4b236bc3ade6943662354117a0e83752cc322
**Documentation Version**: 1.0
**Word Count**: ~3,400 words
