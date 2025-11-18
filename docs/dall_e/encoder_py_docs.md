# dall_e/encoder.py Documentation

## File Metadata

- **File Path**: `dall_e/encoder.py`
- **Lines**: 93
- **Purpose**: Image encoder neural network (256×256×3 → 32×32 discrete codes)
- **Architecture**: Hierarchical convolutional encoder with ResNet-style blocks
- **Dependencies**: torch, attr, numpy
- **Exports**: EncoderBlock, Encoder

## Architecture Overview

**Input**: 256×256×3 RGB images (float32 tensor)
**Output**: 32×32 grid of 8192-way softmax logits
**Compression**: 192× reduction (196,608 → 1,024 tokens)

**Structure**:
```
Input (256×256×3)
    ↓ Conv7×7 → 256×256×256 (1× n_hid)
[Group 1] → 2 ResNet blocks → MaxPool → 128×128×256
[Group 2] → 2 ResNet blocks → MaxPool → 64×64×512 (2× n_hid)
[Group 3] → 2 ResNet blocks → MaxPool → 32×32×1024 (4× n_hid)
[Group 4] → 2 ResNet blocks → 32×32×2048 (8× n_hid)
    ↓ ReLU + Conv1×1 → 32×32×8192 (vocab_size)
Output (32×32×8192 logits)
```

## Key Classes

### EncoderBlock (Lines 12-39)

**Purpose**: ResNet-style residual block with skip connection

**Architecture**:
```python
Output = Identity(Input) + PostGain * ResidualPath(Input)

ResidualPath:
    ReLU → Conv1×1 (compress to n_hid) → ReLU
    → Conv3×3 → ReLU → Conv3×3 → ReLU → Conv3×3
    → Conv1×1 (expand to n_out)
```

**Key Parameters**:
- `n_in`: Input channels
- `n_out`: Output channels (must be divisible by 4)
- `n_hid`: Hidden channels (n_out // 4)
- `post_gain`: 1 / (n_layers²) for stable training

### Encoder (Lines 41-93)

**Main encoder network**

**Default Parameters**:
```python
group_count = 4
n_hid = 256
n_blk_per_group = 2
input_channels = 3
vocab_size = 8192
```

**Forward Pass Validation**:
```python
# Shape check
if len(x.shape) != 4:
    raise ValueError('input must be 4D')

# Channel check
if x.shape[1] != 3:
    raise ValueError('input must have 3 channels')

# Type check
if x.dtype != torch.float32:
    raise ValueError('input must be float32')
```

## Usage Example

```python
from dall_e import Encoder, map_pixels
import torch

# Create encoder
encoder = Encoder()

# Prepare image (must be 256×256×3, float32, range [0, 1])
image = torch.rand(1, 3, 256, 256)
preprocessed = map_pixels(image)  # Apply logit-laplace transform

# Encode
logits = encoder(preprocessed)  # Shape: (1, 8192, 32, 32)

# Get discrete codes
codes = torch.argmax(logits, dim=1)  # Shape: (1, 32, 32)
```

## Performance

**Parameters**: ~100M
**Inference (CPU)**: ~0.5-2 seconds
**Inference (GPU)**: ~0.1 seconds
**Memory**: ~4 GB RAM

## Related Files

- [dall_e/__init__.py](__init___py_docs.md) - Package exports
- [dall_e/decoder.py](decoder_py_docs.md) - Corresponding decoder
- [dall_e/utils.py](utils_py_docs.md) - Conv2d and utilities
- [model_card.md](../model_card_docs.md) - Model documentation

---

**Generated**: 2025-11-18
