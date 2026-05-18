# ResetNet-18 CIFAR-10 Implementation

## Objective
This projects implements a ResNet-18 architecture from scratch using Pytorch to classify the CIFAR-10 dataset. The goal is to demonastrate an understanding and the vanishing gradient problem.

## Implementation Details
-**Architecture**: Custom ResNet-18 modified for 32x32 images(initial 7x7 conv replaced with 3x3, no MaxPool).
-**Data Augmentation**: Random cropping (padding=4) and Horizontal Flipping,
-**Hyperparameters**:
      -Optimizer: SGD (momentum=0.9, weight_decay=5e-4)
      -Learning Rate Scheduler: Cosine Annealing
      -Batch Size: 128
      -Epoch: 50

## How to Run
1. Install dependencies: 'pip install -r requirements.txt'
2. Run training: 'python  train.py' (or run the provided Jupyter Notebook)

## Results
-**Final Test Accuracy**: 84.58%
-**Training Plots**: (see visualization in the notebook)
