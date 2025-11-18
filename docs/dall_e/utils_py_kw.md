# dall_e/utils.py - Keyword Index

## Keywords

### Conv2d
**Type**: Class
**Purpose**: Custom 2D convolution with FP16 support and weight init.

### FP16
**Type**: Precision Mode
**Definition**: 16-bit floating point for faster GPU computation.

### logit_laplace_eps
**Type**: Constant
**Value**: 0.1
**Purpose**: Epsilon for numerical stability in logit-Laplace transform.

### map_pixels
**Type**: Function
**Purpose**: Preprocess images: [0,1] → [0.1, 0.9].
**Formula**: (1 - 2ε) × x + ε

### unmap_pixels
**Type**: Function
**Purpose**: Postprocess images: [0.1, 0.9] → [0,1].
**Formula**: clamp((x - ε) / (1 - 2ε), 0, 1)

### Weight Initialization
**Type**: Technique
**Method**: Normal(0, 1/√(n_in × kw²))
**Purpose**: Stable gradient flow at initialization.

---

**Total Entries**: 6
