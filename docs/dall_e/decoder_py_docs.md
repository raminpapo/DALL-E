# dall_e/decoder.py Documentation

## File Metadata

- **File Path**: `dall_e/decoder.py`
- **Lines**: 94
- **Purpose**: Image decoder neural network (32×32 codes → 256×256×3 image)
- **Architecture**: Hierarchical convolutional decoder with progressive upsampling
- **Dependencies**: torch, attr, numpy
- **Exports**: DecoderBlock, Decoder

## Architecture Overview

**Input**: 32×32×8192 one-hot encoded discrete codes
**Output**: 256×256×6 (mean and variance for 3 RGB channels)
**Expansion**: 192× increase (1,024 tokens → 196,608 values)

**Structure**:
```
Input (32×32×8192 one-hot)
    ↓ Conv1×1 → 32×32×128 (n_init)
[Group 1] → 2 ResNet blocks → Upsample 2× → 64×64×2048 (8× n_hid)
[Group 2] → 2 ResNet blocks → Upsample 2× → 128×128×1024 (4× n_hid)
[Group 3] → 2 ResNet blocks → Upsample 2× → 256×256×512 (2× n_hid)
[Group 4] → 2 ResNet blocks → 256×256×256 (1× n_hid)
    ↓ ReLU + Conv1×1 → 256×256×6 (2 × output_channels)
Output (256×256×6: RGB mean + RGB variance)
```

## Key Differences from Encoder

1. **Upsampling vs. Pooling**: Uses `nn.Upsample(scale_factor=2)` instead of MaxPool2d
2. **Initial convolution**: From vocab_size (8192) to n_init (128)
3. **Output channels**: 2 × output_channels (6 for RGB) to represent distribution
4. **Reverse channel progression**: Starts wide (8×n_hid), ends narrow (1×n_hid)

## Key Classes

### DecoderBlock (Lines 13-39)

**Purpose**: ResNet-style residual block (mirrors EncoderBlock)

**Architecture**:
```python
Output = Identity(Input) + PostGain * ResidualPath(Input)

ResidualPath:
    ReLU → Conv1×1 → ReLU → Conv3×3 (×2) → ReLU → Conv3×3
```

**Difference from EncoderBlock**:
- Encoder: Conv3×3 → Conv3×3 → Conv3×3 → Conv1×1
- Decoder: Conv1×1 → Conv3×3 → Conv3×3 → Conv3×3

### Decoder (Lines 42-94)

**Default Parameters**:
```python
n_init = 128
n_hid = 256
n_blk_per_group = 2
output_channels = 3
vocab_size = 8192
```

## Usage Example

```python
from dall_e import Decoder, unmap_pixels
import torch
import torch.nn.functional as F

# Create decoder
decoder = Decoder()

# Prepare discrete codes (from encoder)
codes = torch.randint(0, 8192, (1, 32, 32))

# One-hot encode
codes_onehot = F.one_hot(codes, num_classes=8192)
codes_onehot = codes_onehot.permute(0, 3, 1, 2).float()  # (1, 8192, 32, 32)

# Decode
output = decoder(codes_onehot)  # (1, 6, 256, 256)

# Extract mean and apply inverse transform
mean = output[:, :3]  # First 3 channels
reconstructed = unmap_pixels(torch.sigmoid(mean))
```

## Performance

**Parameters**: ~100M
**Inference (CPU)**: ~1-3 seconds
**Inference (GPU)**: ~0.2 seconds
**Memory**: ~4 GB RAM

## Related Files

- [dall_e/encoder.py](encoder_py_docs.md) - Corresponding encoder
- [dall_e/utils.py](utils_py_docs.md) - Conv2d and utilities
- [dall_e/__init__.py](__init___py_docs.md) - Package exports

---

**Generated**: 2025-11-18
