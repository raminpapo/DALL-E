# notebooks/usage.ipynb Documentation

## File Metadata

- **File Path**: `notebooks/usage.ipynb`
- **Type**: Jupyter Notebook
- **Cells**: 5 (4 code, 1 empty)
- **Purpose**: Demonstrate DALL-E VAE usage with example
- **Target Audience**: New users, researchers

## Overview

This notebook demonstrates how to:
1. Load pre-trained encoder and decoder
2. Download and preprocess an image
3. Encode image to discrete codes
4. Decode codes back to image
5. Visualize original vs. reconstructed

## Cell-by-Cell Breakdown

### Cell 0: Imports and Preprocessing

```python
import io, os, sys, requests, PIL
import torch
import torchvision.transforms as T
import torchvision.transforms.functional as TF
from dall_e import map_pixels, unmap_pixels, load_model
from IPython.display import display, display_markdown

target_image_size = 256
```

**Functions Defined**:
- `download_image(url)`: Fetch image from URL
- `preprocess(img)`: Resize to 256×256, center crop, tensorize, map_pixels

### Cell 1: Load Models

```python
dev = torch.device('cpu')
enc = load_model("https://cdn.openai.com/dall-e/encoder.pkl", dev)
dec = load_model("https://cdn.openai.com/dall-e/decoder.pkl", dev)
```

**Downloads**: ~1.3 GB total (encoder + decoder)

### Cell 2: Load and Display Original Image

```python
x = preprocess(download_image('https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iKIWgaiJUtss/v2/1000x-1.jpg'))
display_markdown('Original image:')
display(T.ToPILImage(mode='RGB')(x[0]))
```

**Example Image**: Stock photo from Bloomberg

### Cell 3: Encode and Decode

```python
import torch.nn.functional as F

z_logits = enc(x)
z = torch.argmax(z_logits, axis=1)
z = F.one_hot(z, num_classes=enc.vocab_size).permute(0, 3, 1, 2).float()

x_stats = dec(z).float()
x_rec = unmap_pixels(torch.sigmoid(x_stats[:, :3]))
x_rec = T.ToPILImage(mode='RGB')(x_rec[0])

display_markdown('Reconstructed image:')
display(x_rec)
```

**Process**:
1. Encode → logits (1, 8192, 32, 32)
2. Argmax → discrete codes (1, 32, 32)
3. One-hot → decoder input (1, 8192, 32, 32)
4. Decode → statistics (1, 6, 256, 256)
5. Sigmoid + unmap → final image

## Usage

```bash
# Install dependencies
pip install DALL-E jupyter

# Run notebook
jupyter notebook notebooks/usage.ipynb
```

## Expected Output

- Original image displayed
- Reconstructed image displayed (with visible compression artifacts)
- Demonstrates ~192× compression effect

## Related Files

- [dall_e/__init__.py](../dall_e/__init___py_docs.md) - load_model, map/unmap_pixels
- [dall_e/encoder.py](../dall_e/encoder_py_docs.md) - Encoder architecture
- [dall_e/decoder.py](../dall_e/decoder_py_docs.md) - Decoder architecture
- [README.md](../README_docs.md) - Links to this notebook

---

**Generated**: 2025-11-18
