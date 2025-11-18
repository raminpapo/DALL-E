# dall_e/decoder.py - Keyword Index

## Keywords

### Decoder
**Type**: Class
**Purpose**: Main decoder network (32×32×8192 → 256×256×6).

### DecoderBlock
**Type**: Class
**Purpose**: ResNet residual block for decoder.

### n_init
**Type**: Parameter
**Value**: 128
**Purpose**: Initial hidden dimension after vocab projection.

### output_channels
**Type**: Parameter
**Value**: 3
**Purpose**: RGB output channels (×2 for mean + variance = 6).

### Upsample
**Type**: Layer
**Purpose**: 2× spatial upsampling using nearest-neighbor.

### vocab_size
**Type**: Parameter
**Value**: 8192
**Purpose**: Input discrete code vocabulary.

---

**Total Entries**: 6
