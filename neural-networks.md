# What is a Neural Network?

A neural network is a computational model inspired by the structure and functioning of the human brain. It consists of many interconnected neurons that process information and learn from data. Neural networks can perform various tasks, such as classification, regression, and clustering.

---

## Where is Neural Network Used?

Neural networks find applications in various fields, including:

- **Computer Vision**: Object recognition, image classification, video processing.
- **Natural Language Processing (NLP)**: Text analysis, machine translation, text generation.
- **Audio and Speech**: Speech recognition, speech synthesis, audio processing.
- **Medical Diagnostics**: Analysis of medical images, disease prediction.
- **Financial Technology**: Stock price forecasting, fraud detection.

---

## How Does a Neural Network Work?

1. **Input Data**: The neural network receives input data. For example, in an image recognition task, this could be pixel values.
   
2. **Data Processing**: Data passes through the neurons in the input layer and is forwarded to hidden layers. In each neuron, the input data is multiplied by weights and summed. An activation function is then applied to determine whether the neuron will activate (i.e., pass the signal forward).

3. **Signal Transmission**: The resulting values are passed to the next neurons, and this process repeats through several hidden layers.

4. **Output Result**: Finally, the data reaches the output layer, where the network provides its result (e.g., the probability that the image is of a cat or a dog).

---

## Training a Neural Network

To enable the neural network to make accurate predictions, it undergoes a training process:

1. **Training Dataset**: The neural network is trained on a large dataset with known answers.

2. **Weight Optimization**: During training, weights are updated using algorithms (e.g., gradient descent) to minimize the error between the network's prediction and the actual answer.

3. **Repetition**: This process is repeated multiple times until the network starts making predictions with sufficient accuracy.

---

## Example: Review Classification

**Task**: Determine whether a product review is positive or negative.

### Data Collection
First, we collect a dataset containing product reviews. Each review will be labeled as "positive" or "negative".

**Example Reviews**:
- "This product is just excellent!" (positive)
- "I do not recommend it, terrible quality." (negative)

### Data Preprocessing
Before feeding the text into the neural network, we must preprocess it:

- **Tokenization**: Break the text into words or tokens.
- **Vectorization**: Convert words into numerical vectors using methods like Word2Vec or TF-IDF. This allows representing text in a format understandable by the model.

### Neural Network Architecture
Various architectures can be used for text classification, such as fully connected neural networks, recurrent neural networks (RNNs), or transformers.

**Example Architecture**:
- **Input Layer**: Accepts vector representations of words.
- **Hidden Layers**: Contain neurons that process the data, uncovering hidden patterns (e.g., emotions in the text).
- **Output Layer**: Contains two neurons (for positive and negative classes) and uses the softmax activation function to output probabilities.

### Model Training
1. **Training Dataset**: The neural network is trained on pre-labeled reviews. Each review passes through the network, and the model predicts the class (positive or negative).

2. **Weight Optimization**: If the prediction is incorrect, weights are updated using the gradient descent algorithm. For example, if the model predicted that "This product is just excellent!" is negative, it will adjust its weights to make a more accurate prediction next time.

### Model Testing
After training, the model is tested on a new dataset to check its accuracy. We provide new reviews that were not used in training and see how the model performs.

**Example Testing**:
- **Input**: "Great service and fast delivery!"
- **Model Output**: "Positive" (correct prediction).
