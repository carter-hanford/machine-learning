# Machine Learning Notebooks

Two Jupyter notebooks from fall 2020 that walk through neural network basics step by step, with the reasoning written out next to the code.

## What's in it

All notebooks are in the `neural networks/` folder.

- **perceptron_from_scratch.ipynb** (October 2020): builds a perceptron classifier in plain NumPy with no sklearn. It has three parts: a `Perceptron_Train` function, a `Perceptron_Test` function, and a set of evaluation questions. On the small 2-D training set it reaches perfect classification at epoch 36, and a matplotlib scatter plot shows the decision boundary.
- **CNN_image_recognition.ipynb** (October 2020): a tutorial on visual recognition with a small convolutional neural network in PyTorch, trained on the MNIST handwritten digit dataset. It covers defining the network (two conv layers, pooling, a fully connected output layer), cross entropy loss with the Adam optimizer, loading and normalizing data with torchvision, and the training loop.

Each notebook explains each step in markdown alongside the code.

## Tools

- Python, Jupyter
- NumPy, matplotlib
- PyTorch and torchvision

## Running it

Open either notebook in Jupyter or Google Colab. The CNN notebook downloads MNIST through torchvision the first time it runs.
