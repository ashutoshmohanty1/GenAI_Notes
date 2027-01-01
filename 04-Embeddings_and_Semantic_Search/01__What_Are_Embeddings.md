# Module 4 – Embeddings and Semantic Search

# Lesson 1: What Are Embeddings?

## 1. Introduction

Embeddings are one of the most important concepts in Generative AI, Machine Learning, and modern AI applications.

An embedding is a numerical representation of information such as text, images, audio, or other data.

In simple words:

**Embeddings convert information into numbers (vectors) so computers can understand and compare relationships between different pieces of information.**

### Why do we need embeddings?

Imagine a user asks an AI chatbot:

"What is the best way to learn Python?"

Your database contains:

"Python is a beginner-friendly programming language."

Even though the sentences use different words, their meanings are related.

Embeddings help computers identify these relationships.

---

## 2. What Is an Embedding?

An embedding is a list of numerical values representing information.

Example:

Original sentence:

```text
I love programming in Python.
```

An embedding model converts this sentence into a numerical vector:

```python
[0.21, -0.45, 0.78, 0.12, -0.33]
```

These numbers represent the text in a mathematical space.

Important points:

- Embeddings are numerical representations of information.
- An embedding model generates embeddings.
- Similar meanings tend to have similar vector representations.
- Embeddings are used in semantic search and AI applications.

Note: The numbers above are illustrative, not actual model output.

---

## 3. What Is a Vector?

A vector is an ordered collection of numbers.

Example:

```python
vector = [0.2, 0.5, 0.8, 0.1]

print(vector)
```

Output:

```text
[0.2, 0.5, 0.8, 0.1]
```

This vector contains four numerical values.

Therefore, it has four dimensions.

In real-world AI applications, vectors can contain hundreds or thousands of dimensions.

---

## 4. What Is an Embedding Model?

An embedding model is a machine learning model that converts input information into numerical vectors.

Example:

```text
Input:
"I love learning Python."

        |
        v

Embedding Model

        |
        v

Output:
[0.21, 0.45, -0.32, 0.78, ...]
```

The model learns patterns and relationships from training data to generate useful numerical representations.

Examples of embedding model technologies:

- OpenAI Embeddings API
- Sentence Transformers
- Ollama embedding models

---

## 5. What Is Semantic Similarity?

Semantic similarity measures how closely two pieces of information relate in meaning.

Example:

Sentence A:

```text
I love learning Python.
```

Sentence B:

```text
I enjoy studying Python programming.
```

Sentence C:

```text
The weather is cold today.
```

Sentence A and Sentence B have similar meanings.

Sentence C has a different meaning.

Embedding models represent these sentences as vectors, allowing us to compare their similarity.

Important:

Semantic similarity is about meaning, not just matching words.

---

## 6. What Are Embedding Dimensions?

The number of numerical values inside an embedding vector is called its dimensionality.

Example:

```python
embedding = [0.2, 0.4, 0.6]
```

Dimensions:

```text
3
```

Another example:

```python
embedding = [0.2, 0.4, 0.6, 0.8, 0.1]
```

Dimensions:

```text
5
```

We can calculate dimensions using Python:

```python
embedding = [0.2, 0.4, 0.6, 0.8, 0.1]

print(len(embedding))
```

Output:

```text
5
```

Different embedding models generate vectors with different dimensions.

More dimensions do not automatically mean better embeddings.

---

## 7. Keyword Search vs Semantic Search

### Keyword Search

Keyword search primarily looks for matching words.

Example:

User query:

```text
Which programming language is good for beginners?
```

Stored information:

```text
Python is a beginner-friendly programming language.
```

A keyword-based search might struggle when exact words don't match.

### Semantic Search

Semantic search focuses on the meaning of information.

It can identify relationships between:

- Beginners
- New developers
- People starting programming

Even when the exact words are different.

| Keyword Search | Semantic Search |
|---|---|
| Focuses on matching words | Focuses on meaning |
| Uses exact or related terms | Uses vector representations |
| Can miss different expressions | Can identify semantic relationships |
| Often uses text indexes | Uses embeddings and similarity calculations |

---

## 8. How Are Embeddings Generated?

The general process:

1. Provide input text.
2. Send the text to an embedding model.
3. The model processes the text.
4. The model generates a numerical vector.
5. Store the vector in a database if needed.
6. Compare vectors when searching for relevant information.

Workflow:

```text
        Input Text
            |
            v
      Embedding Model
            |
            v
      Numerical Vector
            |
            v
       Vector Database
            |
            v
    Similarity Comparison
```

---

## 9. Where Are Embeddings Used?

### 1. AI Chatbots

Help retrieve relevant information based on user questions.

### 2. Semantic Search

Find information based on meaning instead of only exact keywords.

### 3. Recommendation Systems

Recommend similar products, movies, or content.

### 4. RAG Applications

Retrieve relevant information from documents and provide it to an LLM to generate grounded answers.

### 5. Document Search

Search inside PDF files, Word documents, and other documents.

---

## 10. Technologies Used with Embeddings

| Technology | Purpose |
|---|---|
| Python | Build embedding applications |
| OpenAI Embeddings API | Generate text embeddings |
| Sentence Transformers | Generate embeddings using open-source models |
| Ollama | Run supported embedding models locally |
| ChromaDB | Store and search vectors |
| FAISS | Efficient vector similarity search |
| Pinecone | Managed vector database |

---

## 11. Understanding Cosine Similarity

Cosine similarity is a mathematical technique used to measure similarity between two vectors based on the angle between them.

General interpretation:

| Score | Meaning |
|---|---|
| Close to +1 | Similar direction |
| Around 0 | Little directional similarity |
| Close to -1 | Opposite directions |

Cosine similarity is commonly used in semantic search.

We will study it practically in a later lesson.

---

## 12. Python Practical Example

Filename:

```text
embeddings_intro.py
```

Code:

```python
sentence = "I love learning Python"

embedding = [0.21, 0.45, -0.32, 0.78]

print("Original sentence:")
print(sentence)

print("\nEmbedding vector:")
print(embedding)

print("\nNumber of dimensions:")
print(len(embedding))
```

Output:

```text
Original sentence:
I love learning Python

Embedding vector:
[0.21, 0.45, -0.32, 0.78]

Number of dimensions:
4
```

Note:

This is a manually created example vector for learning purposes. Real embeddings are generated by embedding models.

---

## 13. Important Terminologies

| Term | Definition |
|---|---|
| Embedding | Numerical representation of information |
| Vector | Ordered collection of numbers |
| Embedding Model | Model that generates embeddings |
| Dimensions | Number of values in a vector |
| Semantic Similarity | Similarity between meanings |
| Semantic Search | Search based on meaning |
| Cosine Similarity | Technique for comparing vector directions |
| Vector Database | Database designed to store and search vectors |

---

# 14. Interview Questions and Answers

### Q1. What are embeddings in AI?

Embeddings are numerical representations of information that convert data into vectors for comparing relationships and similarities.

### Q2. What is a vector?

A vector is an ordered collection of numerical values.

### Q3. What is an embedding model?

An embedding model is a machine learning model that converts input data into numerical vectors.

### Q4. What are embedding dimensions?

Dimensions represent the number of numerical values in an embedding vector.

### Q5. What is semantic similarity?

Semantic similarity measures how closely two pieces of information relate in meaning.

### Q6. What is the difference between keyword search and semantic search?

Keyword search primarily looks for matching words, whereas semantic search looks for related meanings using embeddings.

### Q7. Why are embeddings important in AI chatbots?

They help chatbots retrieve relevant information based on the meaning of a user's question.

### Q8. What is cosine similarity?

Cosine similarity measures the similarity between two vectors based on the angle between them.

### Q9. Where are embeddings used?

They are used in semantic search, recommendation systems, AI chatbots, document retrieval, and RAG applications.

### Q10. Are embeddings the same as tokens?

No. Tokens are units of text processed by language models, whereas embeddings are numerical vector representations.

### Q11. Can embeddings represent images?

Yes. Multimodal embedding models can represent images as numerical vectors.

### Q12. Do embeddings understand language like humans?

No. They learn numerical patterns and relationships from training data. This is not the same as human understanding.

---

# 15. Practice Questions

1. What are embeddings?
2. Explain vectors with an example.
3. What is an embedding model?
4. What are embedding dimensions?
5. What is semantic similarity?
6. Explain keyword search vs semantic search.
7. Why are embeddings useful in AI chatbots?
8. What is cosine similarity?
9. Name five real-world applications of embeddings.
10. What is the difference between tokens and embeddings?

### Python Practice

Create a Python program that:

1. Stores a sentence in a variable.
2. Creates an example embedding vector containing five numbers.
3. Prints the sentence.
4. Prints the vector.
5. Prints the number of dimensions.

---

# 16. Lesson Summary

In this lesson, we learned:

- What embeddings are.
- What vectors are.
- What embedding models do.
- How text is represented numerically.
- What embedding dimensions mean.
- What semantic similarity is.
- Difference between keyword search and semantic search.
- How embeddings are generated.
- Where embeddings are used.
- Basics of cosine similarity.

---

# 17. Next Lesson

**Lesson 2 – Why Do We Need Embeddings?**

In the next lesson, we will understand:

1. Problems with traditional keyword search.
2. Why computers need numerical representations.
3. Why exact word matching is not enough.
4. How embeddings solve search problems.
5. Real-world examples of embeddings.
6. Why embeddings are important in RAG applications.

**Module 4: Embeddings and Semantic Search**

**Lesson 1: Completed**