# dall_e/encoder.py - Keyword Index

## Keywords

### attr
**Type**: Library
**Purpose**: Class definition with validation via @attr.s decorator.

### Conv2d
**Type**: Custom Class
**Source**: dall_e.utils
**Purpose**: Custom 2D convolution with optional FP16.

### Encoder
**Type**: Class
**Purpose**: Main encoder network (256×256×3 → 32×32×8192).
**Parameters**: ~100M

### EncoderBlock
**Type**: Class
**Purpose**: ResNet-style residual block.
**Architecture**: Identity + PostGain × ResPath

### group_count
**Type**: Parameter
**Value**: 4
**Purpose**: Number of hierarchical groups.

### input_channels
**Type**: Parameter
**Value**: 3
**Purpose**: RGB image channels.

### n_blk_per_group
**Type**: Parameter
**Value**: 2
**Purpose**: Residual blocks per group.

### n_hid
**Type**: Parameter
**Value**: 256
**Purpose**: Base hidden dimension.

### post_gain
**Type**: Computed Value
**Formula**: 1 / (n_layers²)
**Purpose**: Stabilize residual training.

### ResNet
**Type**: Architecture Pattern
**Usage**: Residual blocks with skip connections.

### vocab_size
**Type**: Parameter
**Value**: 8192
**Purpose**: Discrete codebook size.

---

**Total Entries**: 11
