# Image Identifier (MNIST) - From Scratch

A two-layer neural network built from the ground up using only **NumPy**. This project focuses on implementing the fundamental mathematics of machine learning—forward propagation, backpropagation, and gradient descent—without relying on high-level frameworks like PyTorch or TensorFlow.

## Why I Built This
While modern frameworks make it easy to train models with a few lines of code, they often turn the neural network into a "black box." My goal for this project was to:
* **Demystify the "Black Box":** Understand how matrix multiplication and calculus (chain rule) function together to allow a machine to "learn."
* **Master the Math:** Implement the backpropagation algorithm manually to gain intuition on how error gradients propagate through hidden layers.
* **Optimize Performance:** Learn how to use vectorization (NumPy) to write efficient, readable code that avoids slow, nested `for` loops.

## Key Features
* **Architecture:** 2-Layer Neural Network (Input Layer $\rightarrow$ Hidden Layer with ReLU $\rightarrow$ Output Layer with Softmax).
* **Backpropagation:** Custom implementation of partial derivatives for weight and bias updates.
* **Gradient Descent:** Stochastic/Batch optimization to minimize the loss function.
* **Visualization:** Includes code to visualize the input digits and confirm predictions against the model's output.

## Tech Stack
* **Language:** Python
* **Core Libraries:**
    * `NumPy` (For vectorization and matrix calculus)
    * `Pandas` (Data manipulation)
    * `Matplotlib` (Data visualization)

## How It Works
The network processes 28x28 images (784 pixels).
1. **Forward Propagation:** The input vector is transformed through a weighted sum and ReLU activation in the hidden layer, followed by a Softmax activation in the output layer.
2. **Backward Propagation:** The model calculates the difference between the prediction and the actual label (the gradient) and pushes that error backward through the network to update the weights using the chain rule.

## Acknowledgements
This implementation was inspired by the "Neural Network from Scratch" tutorial series by **Visura**. It has been a foundational project in my journey to specialize in Machine Learning.

## Future Roadmap
- [ ] **Hyperparameter Tuning:** Experiment with different learning rates and hidden layer sizes.
- [ ] **Activation Functions:** Implement and compare `Sigmoid` vs `ReLU`.
- [ ] **Save/Load:** Add functionality to save the trained weights so the model doesn't need to be retrained every time it runs.
