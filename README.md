# WaveNet From Scratch

The goal of this project is to understand how the individual neural-network components work internally rather than relying entirely on high-level PyTorch modules.

##  What I Implemented

- Character-level language modeling
- Embedding layer
- `Linear` layer
- `Tanh` activation
- `FlattenConsecutive` layer
- Custom `BatchNorm1d`
- Batch mean and variance calculation
- Batch normalization
- Learnable `gamma` and `beta` parameters
- Running mean and variance
- Training and inference behavior
- WaveNet-style architecture
- Forward pass and backpropagation
- Model training with PyTorch

##  BatchNorm1d From Scratch

Instead of using PyTorch's built-in `BatchNorm1d`, I implemented the core functionality manually.

The implementation includes:

```text
Input
  ↓
Calculate batch mean
  ↓
Calculate batch variance
  ↓
Normalize
  ↓
Scale (gamma)
  ↓
Shift (beta)
  ↓
Output
```

It also maintains running statistics that are used during inference.

##  WaveNet Architecture

The model processes multiple consecutive characters at a time and progressively combines their representations.

```text
Character Input
      ↓
Embedding
      ↓
Flatten Consecutive Embeddings
      ↓
Linear + Tanh
      ↓
Flatten Consecutive Activations
      ↓
Linear + Tanh
      ↓
Output Layer
      ↓
Logits
      ↓
Cross Entropy Loss
```

This allows the network to learn patterns between characters and predict the next character.

##  Technologies

- Python
- PyTorch
- NumPy
- Matplotlib

##  Project Structure

```text
wavenet-from-scratch/
│
├── wavenet.py
├── README.md
└── requirements.txt
```

## 🎯 Learning Goals

Through this implementation, I am focusing on understanding:

- How neural-network layers work internally
- How BatchNorm normalizes activations
- How gradients flow through the network
- How embeddings are learned
- How consecutive representations are combined
- How a WaveNet-style architecture can be constructed from basic components
- How a language model learns to predict the next character

---

**Built for learning, experimentation, and understanding neural networks from the inside out.**
