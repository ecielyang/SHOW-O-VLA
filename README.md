# ShowO Vision-Language Action Model Fine-Tuning

## Overview

This repository implements ShowO fine-tuning for Vision-Language Action (VLA) models, enabling mixed-modality fine-tuning with both action and image outputs. Our approach bridges the gap between visual understanding and actionable outputs through a unified framework that processes and generates both modalities seamlessly.

## 🚀 Key Features

### 1. Action Tokenization
Transform continuous action spaces into discrete, learnable representations:
- **Input Range**: Continuous values in [-1, 1]
- **Output**: N discrete integer tokens ∈ [0, 255]
- **Method**: Direct tokenization using ShowO's numerical token scheme
- **Benefits**: Enables efficient discrete optimization and seamless integration with language model architectures

### 2. Mixed-Modality Prompting

Our model supports sophisticated multi-modal input-output sequences:

#### Input Format
```
Task Description + Goal + Initial State (S₀)
```

**Token Structure:**
```
VLA: [SOT] <text_tokens> [EOT] [SOI] <image_tokens> [EOI] [SOI] <image_tokens> [EOI]
```

#### Output Format
```
Action₁ + State₁ + ... + Actionₙ + Stateₙ
```

**Token Structure:**
```
[SOT] <action_tokens> [EOT] [SOI] <image_tokens> [EOI] [SOT] <action_tokens> [EOT] [SOI] <image_tokens> [EOI]
```

Where:
- `SOT`: Start of Text token
- `EOT`: End of Text token  
- `SOI`: Start of Image token
- `EOI`: End of Image token

### 3. Mixed-Modality Attention Mechanism

Our architecture implements specialized attention patterns that:
- Enable cross-modal information flow between text, action, and image tokens
- Maintain modality-specific processing paths when needed
- Support bidirectional attention for enhanced context understanding

### 4. Dual-Loss Training Strategy

The model is optimized using a composite loss function:

#### Loss Components
- **Text/Action Loss**: Next token prediction (autoregressive)
  - Applied to action sequences and text descriptions
  - Enables sequential decision-making
  
- **Image Loss**: Masked token prediction
  - Random masking of image patches
  - Reconstructs visual information for better scene understanding

**Total Loss**: `L_total = α * L_text + β * L_image`

Where α and β are weighting hyperparameters that can be tuned based on task requirements.

## 📋 Requirements


## 🛠️ Installation

## 📚 Quick Start

### Basic Usage

```


## 📊 Model Architecture

```
Input Processing:
├── Text Encoder (Task + Goal description)
├── Vision Encoder (State images)
└── Action Tokenizer (Continuous → Discrete)

Transformer Backbone:
├── Mixed-Modality Attention Layers
├── Cross-Modal Fusion
└── Modality-Specific Processing

Output Heads:
├── Action Prediction Head (Next token prediction)
└── State Prediction Head (Masked token reconstruction)
```



## 📧 Contact

For questions and feedback:
- Open an issue on GitHub
- Email: jinghanyang@conenct.hku.hk
