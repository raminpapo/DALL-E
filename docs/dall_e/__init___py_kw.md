# dall_e/__init__.py - Keyword Index

## Keywords

### Decoder
**Type**: Class Export
**Definition**: Neural network for decoding discrete codes to images.
**Source**: dall_e.decoder
**References**: [__init___py_docs.md](__init___py_docs.md#lines-5-7-re-exports)

### Encoder
**Type**: Class Export
**Definition**: Neural network for encoding images to discrete codes.
**Source**: dall_e.encoder
**References**: [__init___py_docs.md](____py_docs.md#lines-5-7-re-exports)

### io
**Type**: Module Import
**Purpose**: BytesIO for in-memory binary streams.
**Usage**: Loading models from HTTP responses.
**References**: [__init___py_docs.md](____py_docs.md#lines-1-3-imports)

### load_model
**Type**: Function
**Signature**: `load_model(path: str, device: torch.device = None) -> nn.Module`
**Purpose**: Load models from URL or local file.
**Security**: Uses torch.load (pickle) - potential code execution risk.
**References**: [__init___py_docs.md](____py_docs.md#lines-9-18-load_model-function)

### map_pixels
**Type**: Function Export
**Definition**: Preprocess images with logit-laplace transform.
**Source**: dall_e.utils
**References**: [__init___py_docs.md](____py_docs.md#lines-5-7-re-exports)

### requests
**Type**: Module Import
**Purpose**: HTTP client for downloading models from CDN.
**Usage**: GET requests to https://cdn.openai.com/dall-e/
**References**: [__init___py_docs.md](____py_docs.md#lines-1-3-imports)

### torch
**Type**: Module Import
**Purpose**: PyTorch deep learning framework.
**Usage**: Model loading, device mapping, neural networks.
**References**: [__init___py_docs.md](____py_docs.md#lines-1-3-imports)

### torch.load
**Type**: Function
**Security Risk**: Uses pickle - can execute arbitrary code.
**Purpose**: Deserialize PyTorch models.
**Usage**: Loading encoder/decoder weights.
**References**: [__init___py_docs.md](____py_docs.md#1-arbitrary-code-execution-via-torchload)

### unmap_pixels
**Type**: Function Export
**Definition**: Postprocess images (inverse logit-laplace transform).
**Source**: dall_e.utils
**References**: [__init___py_docs.md](____py_docs.md#lines-5-7-re-exports)

---

**Total Entries**: 9
**Generated**: 2025-11-18
