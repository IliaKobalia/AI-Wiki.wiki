# LLM (Large Language Models)

LLM refers to a category of deep learning, as they utilize deep neural network architectures, specifically transformers, to process and generate text information. LLMs are trained on large volumes of text data and are capable of performing various natural language processing (NLP) tasks, such as:
- Text Generation
- Question Answering
- Text Translation
- Summarization
- Text Classification

## Connection to Other Approaches

1. **Machine Learning**: LLMs are a subset of machine learning. They use machine learning algorithms to extract patterns from data, but focus specifically on text data and NLP.

2. **Deep Learning**: LLMs are a specific example of deep learning, as they are based on complex neural networks with multiple layers (deep architecture).

3. **Foundation Models**: LLMs can also be considered foundation models since they are pre-trained on vast datasets and can be adapted to various NLP tasks with minimal effort.

### Examples of LLMs

- **GPT (Generative Pre-trained Transformer)**: A model developed by OpenAI that uses transformers for text generation.
- **BERT (Bidirectional Encoder Representations from Transformers)**: A model from Google that focuses on contextual understanding of text.

Thus, LLMs are powerful tools in the field of AI and NLP, actively used in a wide range of applications.

---

## How LLMs Work

### Training on Large Data

LLMs are trained on enormous volumes of text. During training, they learn to predict the next word based on the previous ones. They do not understand the world like humans; instead, they "guess" the most likely continuation of a phrase based on what they have seen before.

### Statistical Probability

The model works by analyzing the probabilities of word combinations. When you ask a question, the model "chooses" a word (or phrase) that it believes is most probable in context. However, it does not have "understanding" of the world or facts; it relies solely on statistical relationships between words.

### Examples

- **Syntactically Correct but Incorrect Answer**:
  - **Question**: "How many legs does a person have?"
  - **LLM Answer**: "Four."
  - Here, the answer is syntactically correct (the sentence is properly constructed) but semantically incorrect because a person has two legs.

- **Correct in Form but Nonsensical Answer**:
  - **Question**: "How can a square be made into a circle?"
  - **LLM Answer**: "With the right combination of sides and angles, you can transform a square into a circle."
  - This answer looks correct but is nonsensical because squares cannot be transformed into circles in the way described.

### Why This Happens

The model lacks knowledge or common sense; it merely generates answers based on the probabilities of what was in its training data. If there were errors or strange formulations in that data, it might repeat those mistakes. Or, if there is insufficient information in the data for a specific question, the model may simply "generate" an answer that looks plausible but is not factually based.

### How to Avoid Errors

- **Fact-Checking**: LLMs can provide useful but not always accurate answers, so it's important to verify facts independently.
- **Narrow Domain Applications**: Models work better when the task is clearly defined and the context is clear.

This explanation provides a general understanding of why LLMs can make mistakes, even if their answers seem grammatically correct.

---

## The Process of How LLMs Work

LLMs (Large Language Models) predict the next word based on probabilistic analysis using learned weights and self-attention mechanisms. The process can be broken down into several stages:

1. **Tokenization and Vectorization**:
   - The text is broken down into tokens—minimal units of text (words, subwords, or characters). Each token is converted into a numerical vector (embedding) that contains information about its meaning and context.

2. **Self-Attention Mechanism**:
   - The self-attention mechanism allows the model to analyze how each token relates to others in a sentence. For each token, three vectors are calculated: query, key, and value. These vectors help the model determine how important each token is for the current context. As a result, an attention matrix is formed, assessing the relationships between tokens.

3. **Information Aggregation through Layers**:
   - The model consists of many layers (e.g., GPT-3 uses up to 96 layers). At each layer, information is processed, and the model refines its estimates. The more layers, the better it considers context.

4. **Softmax and Probability Calculation**:
   - After processing tokens, the model applies the softmax function, which converts calculated values into probabilities. Softmax ensures that all probabilities sum to 1. For example, if the weights of the tokens "sunny," "rainy," and "cloudy" are 2.3, 1.1, and 0.5, respectively, softmax transforms them into probabilities: "sunny" ≈ 0.70 (70%), "rainy" ≈ 0.20 (20%), "cloudy" ≈ 0.10 (10%).

5. **Choosing the Next Token**:
   - The model selects the token with the highest probability or uses a sampling method for random selection, depending on the task. For instance, if the probabilities for the next token are as follows: "sunny" — 70%, "rainy" — 20%, "cloudy" — 10%, the model will choose "sunny" as it has the highest probability.

6. **Training and Weight Adjustment**:
   - During training, the model adjusts its weights through gradient descent and backpropagation, improving its ability to predict the next tokens based on training data.

Thus, the probability of tokens is formed through the attention mechanism and multi-layer processing, after which the token weights are converted into probabilities using softmax. The model selects the next word based on these probabilities, and with each layer, its predictions become more accurate.

---

### Example Sentence

Suppose a user asks the question: "What day is it today?"

1. **Tokenization**:
   - The model breaks the question into tokens:
     - ["What", "day", "is", "it", "today", "?"]

2. **Vectorization**:
   - Each token is converted into a vector (embedding) that contains a numerical representation of its meaning and context. For example:
     - "What" → vector_1
     - "day" → vector_2
     - "is" → vector_3
     - "it" → vector_4
     - "today" → vector_5
     - "?" → vector_6

3. **Self-Attention**:
   - The model applies the self-attention mechanism to assess how each token relates to others. For example, "today" will have high importance relative to "day," as the context of that word is crucial for understanding the question.

4. **Information Aggregation through Layers**:
   - Information passes through multiple layers of the model, where it is processed and refined. Each layer considers the interconnections between tokens and updates the token vectors.

5. **Probability Formation**:
   - After processing in the last layer, the model forms vectors, which are then passed through the softmax function to obtain probabilities for possible answers:
     - "Today is Monday" = 0.60
     - "Today is Tuesday" = 0.25
     - "I don't know" = 0.15

6. **Answer Selection**:
   - The model selects the most probable answer based on the evaluations. In this case, "Today is Monday" with a 60% probability will be chosen as the response to the user's question.

7. **Response Formulation**:
   - The model formulates the response in a comprehensible format and returns it to the user:
     - **Response**: "Today is Monday."
