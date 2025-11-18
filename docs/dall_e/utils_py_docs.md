# dall_e/utils.py Documentation

## File Metadata

- **File Path**: `dall_e/utils.py`
- **Lines**: 59
- **Purpose**: Utility functions and custom layers for DALL-E VAE
- **Exports**: Conv2d, map_pixels, unmap_pixels, logit_laplace_eps

## Key Components

### logit_laplace_eps (Line 8)

```python
logit_laplace_eps: float = 0.1
```

**Purpose**: Epsilon for logit-Laplace distribution
**Value**: 0.1
**Usage**: Prevents numerical instability in logit transform

### Conv2d Class (Lines 10-43)

**Purpose**: Custom 2D convolution with optional FP16 and weight initialization

**Features**:
1. **Custom weight init**: Normal(0, 1/√(n_in × kw²))
2. **Zero bias init**: Starts at zero
3. **Dynamic precision**: FP16 on CUDA, FP32 on CPU
4. **Odd kernel sizes**: Enforced via validator

**Parameters**:
- `n_in`: Input channels
- `n_out`: Output channels
- `kw`: Kernel width (must be odd)
- `use_float16`: Enable FP16 (default: True)
- `device`: Target device
- `requires_grad`: Trainable weights

**Forward Pass**:
```python
def forward(self, x: torch.Tensor) -> torch.Tensor:
    if self.use_float16 and 'cuda' in self.w.device.type:
        x, w, b = x.half(), self.w.half(), self.b.half()
    else:
        x, w, b = x.float(), self.w, self.b
    return F.conv2d(x, w, b, padding=(self.kw - 1) // 2)
```

### map_pixels Function (Lines 45-51)

```python
def map_pixels(x: torch.Tensor) -> torch.Tensor:
    if len(x.shape) != 4:
        raise ValueError('expected input to be 4d')
    if x.dtype != torch.float:
        raise ValueError('expected input to have type float')
    return (1 - 2 * logit_laplace_eps) * x + logit_laplace_eps
```

**Purpose**: Preprocess images before encoding

**Transform**:
```
y = (1 - 2ε) × x + ε
where ε = 0.1

Example:
x = 0   → y = 0.1
x = 0.5 → y = 0.5
x = 1   → y = 0.9
```

**Effect**: Maps [0, 1] → [0.1, 0.9], avoiding extreme values

### unmap_pixels Function (Lines 53-59)

```python
def unmap_pixels(x: torch.Tensor) -> torch.Tensor:
    if len(x.shape) != 4:
        raise ValueError('expected input to be 4d')
    if x.dtype != torch.float:
        raise ValueError('expected input to have type float')
    return torch.clamp((x - logit_laplace_eps) / (1 - 2 * logit_laplace_eps), 0, 1)
```

**Purpose**: Postprocess decoder outputs

**Transform**:
```
y = clamp((x - ε) / (1 - 2ε), 0, 1)

Inverse of map_pixels:
x = 0.1 → y = 0
x = 0.5 → y = 0.5
x = 0.9 → y = 1
```

**Clamp**: Ensures output in [0, 1] even for out-of-range inputs

## Usage Example

```python
from dall_e.utils import Conv2d, map_pixels, unmap_pixels
import torch

# Custom convolution
conv = Conv2d(n_in=3, n_out=64, kw=7, device=torch.device('cuda'))
output = conv(input_tensor)

# Image preprocessing
image = torch.rand(1, 3, 256, 256)  # Range [0, 1]
preprocessed = map_pixels(image)    # Range [0.1, 0.9]

# Image postprocessing
decoder_output = torch.sigmoid(logits)  # Get probabilities
final_image = unmap_pixels(decoder_output)  # Range [0, 1]
```

## Mathematical Background

**Why Logit-Laplace Transform?**

1. **Avoid extreme values**: Prevents log(0) or log(1) in logit space
2. **Numerical stability**: Safer gradients near 0 and 1
3. **Better reconstruction**: Laplace prior matches image statistics better than Gaussian

**Logit Transform**:
```
logit(p) = log(p / (1 - p))

Problem at boundaries:
logit(0) = -∞
logit(1) = +∞

Solution:
map_pixels: [0, 1] → [0.1, 0.9]
Then logit is safe: logit(0.1) = -2.2, logit(0.9) = 2.2
```

## Related Files

- [dall_e/encoder.py](encoder_py_docs.md) - Uses Conv2d and map_pixels
- [dall_e/decoder.py](decoder_py_docs.md) - Uses Conv2d
- [dall_e/__init__.py](__init___py_docs.md) - Exports map_pixels/unmap_pixels

---

**Generated**: 2025-11-18
