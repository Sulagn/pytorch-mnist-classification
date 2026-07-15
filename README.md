# PyTorch MNIST Classification

An end-to-end deep learning pipeline built using PyTorch to classify handwritten digits from the MNIST dataset.

## Project Overview

This project demonstrates the complete workflow of a deep learning project, including:

- Loading the MNIST dataset
- Data preprocessing
- Creating DataLoaders
- Building a fully connected neural network
- Model training
- Model evaluation
- Making predictions
- Saving and loading the trained model

## Technologies Used

- Python
- PyTorch
- Torchvision
- Matplotlib

## Model Architecture

Input (784)

↓

Linear (784 → 128)

↓

ReLU

↓

Linear (128 → 64)

↓

ReLU

↓

Linear (64 → 10)

## Results

- Dataset: MNIST
- Training Samples: 60,000
- Test Samples: 10,000
- Test Accuracy: ~97–98%

## How to Run

Clone the repository:

```bash
git clone https://github.com/yourusername/pytorch-mnist-classification.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```
mnist_pipeline.ipynb
```

## Future Improvements

- Add CNN architecture
- GPU training support
- Learning rate scheduler
- Model checkpoints
- TensorBoard visualization

## License

MIT License
