MNIST Digit Classification using PyTorch
A simple feedforward neural network built with PyTorch to classify handwritten digits (0-9) from the MNIST dataset.

⚙️ How it Works
Data Processing: Loads and transforms the MNIST dataset into tensors using torchvision and splits it into training/testing batches.

Model Architecture: A basic neural network consisting of a Flatten layer, a hidden Linear layer (128 units) with ReLU activation, and an output layer (10 classes).

Training: The model is trained for 3 epochs using the Adam optimizer and CrossEntropyLoss.

Results: Achieves an accuracy of ~96.8% and saves the trained weights to model.pth.

Visualization: Uses matplotlib to display test images along with their true and predicted labels (Green for correct, Red for incorrect).

🛠️ Requirements

torch

torchvision

matplotlib
