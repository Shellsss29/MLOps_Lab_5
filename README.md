# Advanced TensorBoard Lab — Fashion-MNIST

This lab extends the basic TensorBoard setup into a **full advanced experiment suite**, including:

- **Hyperparameter tuning dashboard (HPARAMS plugin)**
- **Embedding projector with sprite images**
- **Weights & gradient histograms**
- **Multiple experiment runs for comparison**
- **Custom CNN architecture**
- **Fashion-MNIST dataset**

---

## Features Implemented

### 1. **Hyperparameter Tuning Dashboard**
Multiple experiments are run with different hyperparameters:

- Learning rate variations
- Dropout variations
- Separate log directories per experiment
- Scalar metrics for loss and accuracy

The HPARAMS plugin is used to compare:

- Accuracy per experiment  
- Loss curves  
- Parallel coordinates visualization  
- Hyperparameter effects on performance  

---

### 2. **Embedding Projector**
The model's penultimate layer (128‑dimensional vector) is extracted for **2,000 images**.

TensorBoard’s embedding projector visualizes:

- **t‑SNE**
- **PCA**
- **UMAP (if installed)**

Additionally:

- Embeddings, labels, and images are logged.

---

### 3. **Histograms for Weights & Gradients**
During training, each batch logs:

- Weight histograms
- Gradient histograms

This helps analyze:

- Weight distribution drift
- Whether gradients are vanishing or exploding
- Training stability

---

## Project Structure

```
.
├── data/                   # Fashion-MNIST data (auto-downloaded)
├── logs/
│   ├── exp_lr1_d03/        # Experiment 1 logs
│   ├── exp_lr1_d05/        # Experiment 2 logs
│   ├── exp_lr05_d03/       # Experiment 3 logs
│   └── embeddings/         # Embedding projector logs
├── Advanced_TensorBoard.ipynb   # Main lab notebook
└── README.md               # (this file)
```

---

## Model Architecture

A custom CNN with:

- 2 Convolution blocks
- MaxPool
- Dense embedding layer (128‑dim)
- Dropout classifier

This architecture is more expressive than the basic lab.

---

## Results & Observations

### ✔ Learning Rate Effects
Lower LR = smoother curves  
Higher LR = faster learning but risk of instability

### ✔ Dropout Effects
Higher dropout → more regularization but sometimes lower accuracy  
Lower dropout → faster convergence

### ✔ Embedding Projector
Clusters of:

- Shoes  
- Shirts  
- Bags  
- Boots  

are clearly separated in 2D/3D embedding space.

### ✔ Histograms
As training progresses:

- Gradient distributions widen slightly  
- Weight distributions stabilize  
- No vanishing/exploding gradients observed  

---

## ▶ How to Run

### 1. Install dependencies

```
pip install -r requirements.txt
```

### 2. Launch TensorBoard

```
tensorboard --logdir logs
```

### 3. Open the link printed by TensorBoard  
Example:

```
http://localhost:6006/
```

---

## Author

Shailly Bhati  
Advanced TensorBoard Lab – MLOps  
Northeastern University
