# Gradient Descent Workshop

## Overview
This repository contains a workshop notebook that explains and demonstrates **gradient descent** in neural networks from both a mathematical and practical perspective.

The notebook covers:
- the basic intuition behind gradient descent
- a single-parameter warm-up example
- linear regression with manual gradient updates
- backpropagation in multi-layer networks
- implementations in **PyTorch**, **TensorFlow**, and **Keras**
- reflection answers and instructor talking points

Main notebook:
- `GradientDescent_Workshop_completed.ipynb`

---

## Workshop Goal
The goal of this workshop is to help students understand how model parameters are updated during training and how modern deep learning frameworks automate gradient computation.

By the end of the notebook, students should be able to:
- explain gradient descent as an optimization algorithm
- describe the role of the loss function
- explain why gradients are used to update weights
- understand the effect of the learning rate
- compare PyTorch, TensorFlow, and Keras training workflows
- implement basic gradient descent examples in code

---

## Challenges Completed

### Challenge A — Manual Gradient Descent in PyTorch
This section trains a simple model using:
- PyTorch tensors
- autograd
- manual loss computation
- manual parameter update with `torch.no_grad()`

### Challenge B — TensorFlow with `tf.GradientTape`
This section demonstrates:
- manual forward pass and loss calculation
- gradient calculation using `tf.GradientTape`
- parameter updates with TensorFlow variables

It also includes the extension tasks:
- noisy data
- mini-batch training using `tf.data.Dataset`
- epoch-wise loss tracking and plotting

### Challenge C — Keras Implementation
This section includes two approaches:
- **Keras high-level API** using `model.compile()` and `model.fit()`
- **Custom Keras training loop** using `tf.GradientTape`

### Reflection Challenge
The notebook also includes short written answers for:
- conceptual questions
- practical training questions
- framework comparison questions
- overall synthesis

---

## Files in This Repository

- `GradientDescent_Workshop_completed.ipynb` — completed notebook
- `README.md` — project description and usage guide
- `requirements.txt` — Python dependencies
- `.gitignore` — files and folders that should not be pushed to GitHub

---

## Technologies Used
- Python
- NumPy
- Matplotlib
- PyTorch
- TensorFlow
- Keras
- Jupyter Notebook

---

## How to Run

### 1. Create and activate an environment
Using conda:

```bash
conda create -n gdworkshop python=3.11 -y
conda activate gdworkshop
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter

```bash
jupyter notebook
```

Then open:

```text
GradientDescent_Workshop_completed.ipynb
```

---

## Notes About TensorFlow Cells
Some TensorFlow/Keras environments can be heavier to install than PyTorch-only environments.

The notebook is written so that:
- PyTorch sections run normally if PyTorch is installed
- TensorFlow/Keras sections show a helpful message if TensorFlow is missing

This makes the notebook easier to open and review even if the full deep learning stack is not installed.

---

## Learning Summary
This workshop shows that the core training idea stays the same across frameworks:

1. make predictions  
2. compute loss  
3. compute gradients  
4. update parameters  

The syntax changes between frameworks, but the mathematics remains the same.

---

## Submission Summary
This submission includes:
- completed code for all required implementation challenges
- extension work for TensorFlow mini-batch training and noisy data
- written answers for the reflection questions
- explanatory markdown and talking points for review

---

## Team Members
Update this section before submission if needed.

- Viraj Dipakkumar Mistry                9088985
- Sumanth Reddy Konannagari              9086095
- Param Avinashkumar Rasaniya            9086095

---

## References
The notebook references official framework documentation, including:
- PyTorch autograd and neural network tutorials
- TensorFlow automatic differentiation guide
- TensorFlow / Keras training loop documentation

---

## License
This repository is intended for academic and learning purposes.
