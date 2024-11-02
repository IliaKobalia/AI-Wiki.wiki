# Word Embeddings: A Vector Representation of Words

Word Embeddings are a way of representing words as dense vectors of fixed dimensions, where similar words have similar vectors. This is achieved by training models on large amounts of text, allowing for the consideration of the context of words and their semantic relationships.

## Methods for Obtaining Word Embeddings

1. **Word2Vec**: Developed by Google, Word2Vec uses neural networks to create vector representations of words. There are two main models:
   - **CBOW (Continuous Bag of Words)**: Predicts the current word based on its context words.
   - **Skip-gram**: Predicts context words based on the current word. This method is particularly effective for handling rare words.

2. **GloVe (Global Vectors for Word Representation)**: Developed at Stanford, GloVe uses statistical information about words based on their relationships in a large corpus of text. GloVe constructs vectors in such a way as to preserve the ratios of probabilities between words.

3. **FastText**: Developed by Facebook, FastText improves Word2Vec by taking into account the morphology of words, which is especially useful for languages with rich morphology. It represents words as combinations of n-grams, allowing for better handling of unknown words and typos.

## Examples of Word Embeddings

### Semantic Relationships
- **Words "king" and "queen"**: The vectors for these words may be located close to each other in vector space, reflecting their semantic connection. For example, `vector('king') - vector('queen') ≈ vector('man') - vector('woman')`.

### Analogies
- **Analogy with "man" and "woman"**: Word embeddings allow for analogical reasoning. For example, if we take the vectors for "king", "queen", "man", and "woman", we can use the following operation to capture the analogy:  
  \[
  vector('king') - vector('man') + vector('woman') ≈ vector('queen')
  \]

  #### Detailed Example
  Suppose we have the following simplified vectors:
  - **king**: \($`\vec{k}=\begin{bmatrix} 1.0 & 0.5 & 0.8 \end{bmatrix}`$\) 
  - **queen**: \($`\vec{q}=\begin{bmatrix} 1.1 & 0.6 & 0.7 \end{bmatrix}`$\)
  - **man**: \($`\vec{m}=\begin{bmatrix} 0.9 & 0.5 & 0.7 \end{bmatrix}`$\)
  - **woman**: \($`\vec{w}=\begin{bmatrix} 1.0 & 0.6 & 0.6 \end{bmatrix}`$\)

  To find the analogy, we can calculate the difference between `king` and `man` and then add this difference to `woman`:

  $`\vec{k} - \vec{m} = \begin{bmatrix} 1.0 & 0.5 & 0.8 \end{bmatrix} - \begin{bmatrix} 0.9 & 0.5 & 0.7 \end{bmatrix} = \begin{bmatrix} 0.1 & 0.0 & 0.1 \end{bmatrix}`$

  Adding this difference to the vector for `woman`:

  $`\vec{w} + (\vec{k} - \vec{m}) = \begin{bmatrix} 1.0 & 0.6 & 0.6 \end{bmatrix} + \begin{bmatrix} 0.1 & 0.0 & 0.1 \end{bmatrix} = \begin{bmatrix} 1.1 & 0.6 & 0.7 \end{bmatrix} \approx \vec{q}`$

  This resulting vector $`\begin{bmatrix} 1.1 & 0.6 & 0.7 \end{bmatrix}`$ matches the vector for `queen`, showing that the operation successfully represents the analogy.

### Clustering
- **Words "dog", "cat", "bird", and "fish"**: These words may be located in close areas in vector space as they represent different types of pets.

### Sentiment Analysis
- **Positive and negative words**: Words such as "good" and "great" will have positive vectors, while "bad" and "awful" will have negative vectors.

### Fixed Expressions
- **Phrases such as "first day" or "happy ending"**: Word embeddings can capture not only individual words but also the contextual meanings of phrases.

## Applications of Word Embeddings

Word Embeddings have a wide range of applications in various NLP tasks:

- **Text Classification**: They allow for representing text data as numerical vectors for subsequent classification.
- **Sentiment Analysis**: They help identify the emotional tone of text by analyzing word vectors.
- **Recommendation Systems**: Used to match similar items (e.g., movies or products) based on descriptions.
- **Machine Translation**: Vector representations help to understand the meaning and context of words during translation.
