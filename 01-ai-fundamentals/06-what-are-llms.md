# Module 1 – AI and Generative AI Fundamentals

# Lesson 6: What are LLMs (Large Language Models)?

## 1. What is an LLM?

LLM stands for Large Language Model.

An LLM is an AI model trained on large amounts of text data so it can process, understand patterns in, and generate human language.

In simple words:

An LLM learns patterns in language and uses those patterns to generate text based on the input it receives.

Examples:

- GPT
- Claude
- Gemini
- Llama

## 2. Why is it called a Large Language Model?

| Word | Meaning |
|---|---|
| Large | Uses many learned parameters and substantial training data. |
| Language | Works primarily with language, such as text and code. |
| Model | A trained mathematical system that learns patterns from data. |

### What are parameters?

Parameters are numerical values learned during model training.

They help the model recognize patterns and relationships in data.

More parameters do not automatically mean a better model. Data quality, architecture, training and evaluation also matter.

## 3. How does an LLM work?

![How does an LLM really work inside ?](./images/llm-work.jpg)

A simplified LLM workflow:

1. User provides a prompt.
2. The input is converted into tokens.
3. Tokens are converted into numerical representations called embeddings.
4. Transformer layers process relationships between tokens.
5. The model calculates scores for possible next tokens.
6. A decoding strategy selects the next token.
7. The process repeats until the response is complete.

## 4. What is Tokenization?

Tokenization is the process of dividing text into smaller units called tokens.

A token may be:

- A complete word.
- Part of a word.
- Punctuation.
- A number or other text fragment.

Example:

Input:

```text
I love Python programming.
```

Illustrative tokens:

```text
["I", " love", " Python", " programming", "."]
```

Actual tokenization depends on the model's tokenizer.

### Why is tokenization important?

- Models process token IDs rather than raw text.
- Context limits are measured in tokens.
- API usage is often measured in input and output tokens.
- Longer prompts generally consume more tokens.

## 5. What are Embeddings?

After tokenization, the model needs numerical representations that carry useful information.

This is where embeddings come in.

An embedding is a numerical vector representing a token or other piece of information.

Example:

```python
king  = [0.8, 0.5, 0.9]
queen = [0.8, 0.7, 0.9]
man   = [0.6, 0.3, 0.8]
woman = [0.6, 0.5, 0.8]
```

These numbers are illustrative only.

Real embeddings usually contain many more dimensions.

Embeddings help neural networks represent information in a mathematical form so they can process patterns and relationships.

## 6. What is a Transformer?

A Transformer is a neural network architecture used by many modern LLMs.

It was introduced in the research paper *Attention Is All You Need* in 2017.

Transformers use attention mechanisms to process relationships between tokens.

### What is Attention?

Attention helps a model determine which other tokens are relevant when processing a particular token.

Example:

```text
The animal didn't cross the road because it was tired.
```

The word "it" is more likely to refer to "animal" than "road".

Attention mechanisms help models use relationships between tokens to process context.

### Three important terms

| Term | Meaning |
|---|---|
| Query (Q) | What information is this token looking for? |
| Key (K) | What information does another token offer? |
| Value (V) | What information can be used from that token? |

The attention mechanism uses queries and keys to calculate attention scores, then combines information from values.

## 7. What is Next-Token Prediction?

Next-token prediction is a core concept behind many autoregressive LLMs.

An autoregressive language model predicts the next token based on the tokens that came before it.

Example:

```text
Input:
The capital of India is
```

Possible next tokens:

- Delhi
- Mumbai
- Kolkata

The model calculates a probability distribution over possible next tokens.

A decoding strategy determines how the next token is selected.

Then the model uses the new token as part of its context to predict another one.

This process continues until the response is complete.

Important:

LLMs generate output using learned patterns and available context. They are not simply searching for a complete answer in a database.

## 8. Training vs Inference

### A. Training

Training is the process in which a model learns from data.

Simplified steps:

1. Collect training data.
2. Convert text into tokens.
3. Pass tokens through the model.
4. Predict the next token.
5. Compare predictions with training targets.
6. Calculate the loss.
7. Update parameters using optimization.
8. Repeat over many training examples.

### B. Inference

Inference happens when someone uses a trained model.

Example:

```text
User:
What is Python?

LLM:
Python is a popular programming language...
```

The model uses its learned parameters and the current prompt to generate a response.

### Training vs Inference

| Training | Inference |
|---|---|
| Model learns from data | Model generates predictions |
| Parameters are updated | Parameters are generally fixed |
| Requires a training process | Happens when using the model |
| Usually computationally expensive | Cost depends on model and usage |

Developer tip:

When you send a prompt to an LLM API, you are generally performing inference, not training the model.

## 9. Different Stages of LLM Training

A modern LLM may go through several stages.

### 1. Pretraining

The model learns general patterns from large datasets, often using next-token prediction.

### 2. Supervised Fine-Tuning (SFT)

The model is trained on examples of instructions and desired responses to improve its ability to follow instructions.

### 3. Preference Alignment

Additional methods can help the model produce responses that better match human preferences and safety expectations.

### 4. Evaluation

The model is tested for quality, accuracy, safety and other capabilities.

This is a simplified overview. Different model developers use different training pipelines.

## 10. Limitations of LLMs

1. Hallucination: They can generate incorrect information that sounds convincing.
2. Context limits: They can only process a limited amount of context in one request.
3. Outdated knowledge: Their learned knowledge may not include recent events.
4. Bias: Their outputs can reflect biases in their training data.
5. Reasoning errors: They can make mistakes in calculations and complex reasoning.
6. Cost: Large models can require substantial computing resources.

## 11. Real-World Applications of LLMs

| Application | Example |
|---|---|
| Customer Support | Answering customer questions |
| Software Development | Generating and explaining code |
| Document Processing | Summarizing reports |
| Education | Explaining concepts |
| Business | Drafting emails and reports |
| Research | Organizing and summarizing information |

## 12. How do LLMs connect to RAG?

RAG stands for Retrieval-Augmented Generation.

An LLM may not know recent information or private documents belonging to an application.

RAG helps by retrieving relevant information and providing it to the LLM as context.

Simplified workflow:

1. User asks a question.
2. Application searches relevant documents.
3. Relevant information is retrieved.
4. Information is passed to the LLM.
5. The LLM generates an answer using the retrieved context.

Important terms:

- LLM: Generates the response.
- Embeddings: Represent information as numerical vectors.
- Vector database: Can store and search vector representations.
- Retriever: Finds relevant information.
- RAG: Connects retrieval with generation.

RAG can improve grounding, but it does not guarantee correctness.

## 13. Practical Python Example – Next-Token Prediction

Create a file:

`code/LLM/next_token.py`

```python
# A very simple next-word prediction example

predictions = {
    "Python is a": "programming language",
    "The sun rises in the": "east",
    "India's capital is": "Delhi"
}

prompt = "Python is a"

next_word = predictions.get(prompt, "I don't know")

print("Input:", prompt)
print("Prediction:", next_word)
```

Run:

```powershell
python code/LLM/next_token.py
```

Expected output:

```text
Input: Python is a
Prediction: programming language
```

This is not a real LLM. It demonstrates the basic idea of choosing a possible continuation.

A real LLM uses learned numerical parameters, neural network layers and probability distributions rather than a manually written dictionary.

## 14. Important Interview Questions and Answers

### Q1. What is an LLM?

LLM stands for Large Language Model. It is an AI model trained on large amounts of text data to process and generate human language.

### Q2. Why is it called a Large Language Model?

It typically has many learned parameters and is trained on large datasets. It focuses primarily on language tasks.

### Q3. What is tokenization?

Tokenization is the process of splitting text into smaller units called tokens so a model can process it.

### Q4. What are embeddings?

Embeddings are numerical vector representations of tokens or other information that help neural networks process patterns and relationships.

### Q5. What is a Transformer?

A Transformer is a neural network architecture that uses attention mechanisms to process relationships between tokens.

### Q6. What is attention in an LLM?

Attention is a mechanism that helps a model determine which tokens are relevant to other tokens when processing context.

### Q7. What is next-token prediction?

It is the process of predicting the next likely token based on previous tokens and available context.

### Q8. What is the difference between training and inference?

Training is when the model learns and updates its parameters. Inference is when the trained model is used to generate predictions or responses.

### Q9. What are model parameters?

Parameters are learned numerical values inside a model that help it represent patterns and generate predictions.

### Q10. What is hallucination in LLMs?

Hallucination occurs when an LLM generates false or unsupported information that may sound correct.

### Q11. What is the relationship between LLM and RAG?

An LLM generates responses, while RAG retrieves relevant external information and supplies it to the LLM as context.

### Q12. Does an LLM search the internet every time it answers?

No. A basic LLM generates responses using its learned parameters and supplied context. Internet search requires an additional search or retrieval tool.

## 15. Lesson 6 Summary

- LLM stands for Large Language Model.
- LLMs are trained on large amounts of text data.
- Parameters are learned numerical values inside a model.
- Tokenization divides text into tokens.
- Embeddings represent information as numerical vectors.
- Transformers use attention mechanisms to process token relationships.
- Many autoregressive LLMs use next-token prediction.
- Training is the learning stage.
- Inference is the stage when a trained model generates predictions or responses.
- LLMs can be used in chatbots, coding assistants and document processing.
- RAG provides external information to an LLM as context.

## 16. Learning Checklist

- [x] Understand what an LLM is.
- [x] Understand why it is called a Large Language Model.
- [x] Understand model parameters.
- [x] Understand tokenization.
- [x] Understand embeddings.
- [x] Understand Transformer architecture.
- [x] Understand attention.
- [x] Understand next-token prediction.
- [x] Understand training vs inference.
- [x] Understand the stages of LLM training.
- [x] Understand LLM limitations.
- [x] Understand how LLMs connect to RAG.
- [x] Complete the Lesson 6 quiz.

---