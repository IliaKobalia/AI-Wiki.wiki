# 1. Fine-tuning

**Description:**  
Fine-tuning is the process of further training the entire model on a specific dataset, which leads to updates of the neural network weights to improve its performance on a particular task.

**How it works:**  
The model processes a new volume of data, adjusting its parameters to achieve the best results in the given context. This can significantly alter the model's behavior.

**Application:**  
Used in specialized fields (e.g., medicine, law) where a deep understanding of context or terminology is required.

**When to use:**
- When the task is specific and requires deep changes in the model's behavior.
- When it is necessary to significantly improve the accuracy of responses.
- When there is access to a large dataset for training.

---

# 2. Hard Prompt Tuning (Prompt Engineering)

**Description:**  
Hard prompt tuning is the process of creating and optimizing text prompts to obtain desired results without altering the model.

**How it works:**  
Prompt optimization occurs by selecting words and structure. This does not require training and does not change the model's parameters. For example, instead of asking "Tell me a story," you might use a more detailed prompt like "Write a short, funny story about cats."

**Application:**  
This is a quick way to configure the model for specific tasks, allowing for experimentation with phrasing.

**When to use:**
- When the model is already good enough, but precise adjustments are needed.
- When it is necessary to adapt the model to a specific task without access to fine-tuning.
- For users who want to adjust the model's behavior on the fly.

---

# 3. Soft Prompt Tuning (Prompt Tuning with Trainable Vectors)

**Description:**  
Soft prompt tuning involves training a small set of vectors (soft prompts) that are added to the prompts, allowing for fine control over the model's responses.

**How it works:**  
Soft prompt vectors are added to each prompt and updated during training, while the model's parameters remain unchanged.

**Application:**  
Used for lightly adapting the model to a new task without significant changes to its structure.

**When to use:**
- For cost-effective adaptation of the model to a new task.
- When there is a small volume of training data available.
- When fine-tuning is too resource-intensive and time-consuming, and hard prompt tuning does not yield the desired results.
