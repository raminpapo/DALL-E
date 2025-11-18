# model_card.md - Keyword Index

## Overview
Alphabetically organized keyword index for model_card.md with definitions, context, and documentation links.

---

## A

### Adversarial Attacks
**Type**: Security Concern
**Definition**: Malicious inputs designed to cause unexpected model behavior.
**Context**: Potential vulnerability; input validation recommended.
**References**: [model_card_docs.md - Security](model_card_docs.md#3-adversarial-attacks)

---

## B

### Bias
**Type**: Ethical Concern
**Definition**: Systematic skewing in model outputs reflecting training data biases.
**Context**: Training data from internet has demographic and geographic biases.
**References**: [model_card_docs.md - Training Data](model_card_docs.md#ethical-and-legal-considerations)

---

## C

### Compression Ratio
**Type**: Performance Metric
**Definition**: Factor by which data size is reduced (192× for DALL-E dVAE).
**Context**: 256×256×3 images compressed to 32×32 tokens.
**References**: [model_card_docs.md - Performance](model_card_docs.md#performance-characteristics)

### Conceptual Captions
**Type**: Dataset
**Definition**: Google's dataset of ~3.3M web-scraped image-text pairs.
**Context**: Part of DALL-E dVAE training data.
**URL**: https://ai.google.com/research/ConceptualCaptions
**References**: [model_card_docs.md - Dataset Composition](model_card_docs.md#dataset-composition)

### Convolutional
**Type**: Architecture Component
**Definition**: Neural network layers using convolution operations.
**Context**: Encoder and decoder use convolutional layers (not transformers).
**References**: [model_card_docs.md - Architecture References](model_card_docs.md#architecture-references)

---

## D

### Detail Loss
**Type**: Limitation
**Definition**: Reduction in fine-grained visual information due to compression.
**Context**: "Noticeable loss of detail" - key limitation of the model.
**References**: [model_card_docs.md - Performance and Limitations](model_card_docs.md#section-6-performance-and-limitations-lines-33-36)

### Discrete VAE
**Type**: Model Architecture
**Definition**: Variational Autoencoder with discrete (not continuous) latent space.
**Context**: Core technology; uses codebook of 8,192 tokens.
**References**: [model_card_docs.md - High-Level Overview](model_card_docs.md#high-level-overview)

### dVAE
**Type**: Acronym
**Definition**: Discrete Variational Autoencoder.
**Context**: Shorthand for the model described in this card.
**References**: [model_card_docs.md - Title Analysis](model_card_docs.md#title-analysis)

---

## E

### Encoder
**Type**: Model Component
**Definition**: Neural network compressing images to discrete codes.
**File**: dall_e/encoder.py
**Context**: First stage of VAE; reduces dimensionality 192×.
**References**: [model_card_docs.md - Architecture References](model_card_docs.md#architecture-references)

### Decoder
**Type**: Model Component
**Definition**: Neural network reconstructing images from discrete codes.
**File**: dall_e/decoder.py
**Context**: Second stage of VAE; recovers images from compressed representation.
**References**: [model_card_docs.md - Architecture References](model_card_docs.md#architecture-references)

---

## F

### Fine-Grained Details
**Type**: Image Property
**Definition**: Small, precise visual features requiring high resolution.
**Context**: Model cannot preserve these - key limitation.
**References**: [model_card_docs.md - Limitations](model_card_docs.md#limitations)

### Filtering
**Type**: Data Processing
**Definition**: Removing low-quality or inappropriate data from training set.
**Context**: Applied "subset of filters from Sharma et al." to datasets.
**References**: [model_card_docs.md - Filtering Methodology](model_card_docs.md#filtering-methodology)

---

## G

### Generative Models
**Type**: Use Case
**Definition**: Models that create new data (images, text, etc.).
**Context**: Intended use - "for training their own generative models".
**References**: [model_card_docs.md - Intended Use](model_card_docs.md#section-3-model-use---intended-use-lines-15-19)

---

## H

### High-Fidelity
**Type**: Quality Level
**Definition**: High precision and accuracy in reproduction.
**Context**: Explicitly out-of-scope; model loses too much detail.
**References**: [model_card_docs.md - Out-of-Scope](model_card_docs.md#section-4-model-use---out-of-scope-use-cases-lines-21-24)

---

## I

### Image Compressor
**Type**: Application
**Definition**: Tool for reducing image file size.
**Context**: NOT recommended as general-purpose compressor.
**References**: [model_card_docs.md - Out-of-Scope](model_card_docs.md#out-of-scope-analysis)

### Intended Use
**Type**: Usage Guidance
**Definition**: Applications the model is designed and optimized for.
**Context**: Training generative models.
**References**: [model_card_docs.md - Intended Use](model_card_docs.md#section-3-model-use---intended-use-lines-15-19)

---

## J

### Jo & Gebru
**Type**: Academic Reference
**Definition**: Authors of "Lessons from Archives" - dataset documentation framework.
**Year**: 2019
**Context**: One of two frameworks cited for this model card.
**References**: [model_card_docs.md - Framework Citations](model_card_docs.md#framework-citations)

---

## L

### Limitations
**Type**: Model Characteristic
**Definition**: Known weaknesses and failure modes.
**Context**: Detail loss, fixed resolution, computational cost.
**References**: [model_card_docs.md - Limitations](model_card_docs.md#limitations)

---

## M

### Memory Footprint
**Type**: Performance Metric
**Definition**: Amount of memory required for model operation.
**Context**: Primary motivation - reduce transformer memory requirements.
**References**: [model_card_docs.md - Development Purpose](model_card_docs.md#development-purpose)

### Mitchell et al.
**Type**: Academic Reference
**Definition**: Authors of "Model Cards for Model Reporting" (2018).
**Context**: Primary framework for this model card structure.
**URL**: https://arxiv.org/abs/1810.03993
**References**: [model_card_docs.md - Framework Citations](model_card_docs.md#framework-citations)

### Model Card
**Type**: Document Type
**Definition**: Standardized documentation format for machine learning models.
**Context**: This entire document; follows academic best practices.
**References**: [model_card_docs.md - Purpose and Importance](model_card_docs.md#purpose-and-importance)

### Model Details
**Type**: Document Section
**Definition**: Technical specifications and architecture description.
**Context**: Section 2 of the model card.
**References**: [model_card_docs.md - Section 2](model_card_docs.md#section-2-model-details-lines-7-13)

---

## O

### OpenAI
**Type**: Organization
**Definition**: Research organization that developed DALL-E dVAE.
**Context**: Developer and maintainer of this model.
**References**: [model_card_docs.md - Development Purpose](model_card_docs.md#development-purpose)

### Out-of-Scope Use
**Type**: Usage Guidance
**Definition**: Applications explicitly not recommended.
**Examples**: High-fidelity imaging, general compression.
**References**: [model_card_docs.md - Out-of-Scope](model_card_docs.md#section-4-model-use---out-of-scope-use-cases-lines-21-24)

---

## P

### Performance
**Type**: Model Characteristic
**Definition**: Speed, quality, and efficiency metrics.
**Context**: 192× compression, ~2-5 seconds per image (CPU).
**References**: [model_card_docs.md - Performance](model_card_docs.md#performance-characteristics)

### Privacy
**Type**: Ethical Concern
**Definition**: Protection of personal information in training data.
**Context**: Training data may contain faces/PII without explicit consent.
**References**: [model_card_docs.md - Privacy Concerns](model_card_docs.md#ethical-and-legal-considerations)

---

## R

### Reconstruction
**Type**: Model Operation
**Definition**: Rebuilding images from compressed codes.
**Context**: Decoder function; involves quality loss.
**References**: [model_card_docs.md - Performance](model_card_docs.md#performance-characteristics)

### Responsible AI
**Type**: Framework
**Definition**: Ethical approach to AI development and deployment.
**Context**: Model card is a responsible AI practice.
**References**: [model_card_docs.md - Purpose and Importance](model_card_docs.md#purpose-and-importance)

---

## T

### Text-Image Pairs
**Type**: Data Format
**Definition**: Training examples linking textual descriptions to images.
**Context**: Training data format; ~250M pairs estimated.
**References**: [model_card_docs.md - Training Data](model_card_docs.md#section-5-training-data-lines-26-31)

### Training Data
**Type**: Machine Learning Component
**Definition**: Dataset used to train the model.
**Sources**: Conceptual Captions + filtered YFCC100M.
**Context**: ~250M images from public internet; not released.
**References**: [model_card_docs.md - Training Data](model_card_docs.md#section-5-training-data-lines-26-31)

### Transformer
**Type**: Neural Network Architecture
**Definition**: Attention-based model; used in full DALL-E (not in VAE).
**Context**: dVAE reduces memory for transformer training.
**References**: [model_card_docs.md - Development Purpose](model_card_docs.md#development-purpose)

---

## V

### Vocabulary Size
**Type**: Model Parameter
**Definition**: Number of discrete tokens in codebook (8,192).
**Context**: Determines representational capacity.
**References**: [model_card_docs.md - Key Parameters](model_card_docs.md#architecture-references)

---

## Y

### YFCC100M
**Type**: Dataset
**Definition**: Yahoo Flickr Creative Commons 100M - large image dataset.
**Context**: Filtered subset used in training.
**URL**: http://projects.dfki.uni-kl.de/yfcc100m/
**References**: [model_card_docs.md - Dataset Composition](model_card_docs.md#dataset-composition)

---

## Keyword Statistics

- **Total Keywords**: 27
- **Technical Terms**: 11
- **Ethical/Legal Terms**: 5
- **Datasets**: 2
- **Organizations/People**: 3
- **Document Sections**: 4
- **Other**: 2

## Keyword Categories

### Responsible AI & Ethics
- Model Card
- Mitchell et al.
- Jo & Gebru
- Responsible AI
- Bias
- Privacy

### Model Architecture
- Discrete VAE / dVAE
- Encoder
- Decoder
- Convolutional
- Transformer
- Vocabulary Size

### Performance & Limitations
- Compression Ratio
- Detail Loss
- Fine-Grained Details
- High-Fidelity
- Memory Footprint
- Performance
- Limitations

### Use Cases
- Intended Use
- Out-of-Scope Use
- Generative Models
- Image Compressor

### Training
- Training Data
- Conceptual Captions
- YFCC100M
- Filtering
- Text-Image Pairs

---

**Index Generated**: 2025-11-18
**Source File**: model_card.md
**Total Entries**: 27
**Documentation Version**: 1.0
