# Deep Learning and Artificial Intelligence Techniques

This repository contains Jupyter notebooks demonstrating core neural-network and deep-learning concepts through hands-on implementations and experiments.

## Programs

| Program | Notebook | Topics |
| --- | --- | --- |
| 1 | [`Program_01_Neuron_Activations.ipynb`](Program_01_Neuron_Activations.ipynb) | Artificial neurons and activation functions |
| 2 | [`Program_02_MLP_Backpropagation.ipynb`](Program_02_MLP_Backpropagation.ipynb) | Multilayer perceptrons, XOR, and backpropagation |
| 3 | [`Program_03_Optimizers_Regularisation.ipynb`](Program_03_Optimizers_Regularisation.ipynb) | Gradient descent, optimizers, regularisation, and residual MLPs |
| 4 | [`Program4_CNN_CIFAR10.ipynb`](Program4_CNN_CIFAR10.ipynb) | Convolution and pooling from scratch, CNNs, and CIFAR-10 |
| 5 | [`Program5_ResNet_Transfer_GradCAM.ipynb`](Program5_ResNet_Transfer_GradCAM.ipynb) | Residual networks, augmentation, transfer learning, and Grad-CAM |
| 6 | [`Program6_TextCNN_AGNews.ipynb`](Program6_TextCNN_AGNews.ipynb) | Text CNNs and AG News classification |
| 7 | [`Program7_RNN_BPTT_Digits.ipynb`](Program7_RNN_BPTT_Digits.ipynb) | RNNs, backpropagation through time, and spoken-digit classification |
| 8 | [`Program8_RNN_LSTM_GRU.ipynb`](Program8_RNN_LSTM_GRU.ipynb) | RNN, LSTM, and GRU comparisons, gradient behavior, and sequence classification |
| 9 | [`Program9_Gated_Attention_IMDb.ipynb`](Program9_Gated_Attention_IMDb.ipynb) | GRU-based IMDb sentiment classification and gated attention pooling |
| 10 | [`Program10_Transformer_AGNews.ipynb`](Program10_Transformer_AGNews.ipynb) | Transformer encoders, attention, and AG News classification |

## Getting started

The notebooks can be opened in [Google Colab](https://colab.research.google.com/) or run locally with Jupyter Notebook or JupyterLab.

For a local environment:

1. Clone the repository and change into its directory.
2. Install Jupyter and the libraries required by the notebook you want to run.
3. Open that notebook and run its cells in order.

Dependencies vary by program. Some notebooks include their own package-installation cells and download datasets as needed, so an internet connection may be required. Follow the setup instructions in each notebook. A GPU can help with the larger image and text model experiments, but requirements depend on the program.

## Repository layout

Each program is provided as a separate `.ipynb` notebook. Programs 1-3 introduce neural-network fundamentals; Programs 4-5 cover computer vision; and Programs 6-10 explore recurrent, convolutional, attention-based, and Transformer models for text and sequence tasks.
