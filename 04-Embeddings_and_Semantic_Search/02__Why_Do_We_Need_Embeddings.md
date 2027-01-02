# Module 4 – Embeddings and Semantic Search

# Lesson 2: Why Do We Need Embeddings?

## 1. Introduction

In the previous lesson, we learned what embeddings are.

We learned that embeddings convert information into numerical representations called vectors.

Now the question is:

**Why do we need embeddings?**

Imagine building an AI chatbot that contains information from thousands of documents.

A user asks:

```text
Which programming language is good for beginners?
```

Your database contains:

```text
Python is a beginner-friendly programming language.
```

The sentences use different words, but their meanings are related.

Traditional keyword search may struggle to identify this relationship.

Embeddings help solve this problem by representing information numerically so that computers can compare semantic relationships.

---

## 2. Problem with Traditional Keyword Search

Traditional keyword search primarily looks for matching words between a search query and stored information.

Example:

User query:

```text
Which programming language should a beginner learn?
```

Stored document:

```text
Python is an excellent language for beginners.
```

The search query and document use slightly different words.

A basic keyword search might not rank the most relevant document highly.

### Why can this happen?

- Different words can express similar meanings.
- Users can ask the same question in different ways.
- Exact word matching does not always identify semantic relationships.
- Traditional keyword search may miss relevant information when wording differs.

---

## 3. Problem with Synonyms and Different Sentences

Consider these examples:

| User Query | Stored Information |
|---|---|
| I want to purchase a car. | I want to buy a vehicle. |
| How can I fix my computer? | Steps to repair a PC. |
| I feel exhausted. | I am very tired. |
| I want to study programming. | I want to learn coding. |

Humans can understand that these sentences have similar meanings.

However, basic keyword matching may not identify all these relationships.

Embeddings help solve this problem by representing text as numerical vectors.

---

## 4. Why Do Computers Need Numerical Representations?

Computers process and perform mathematical operations on numerical data.

Example:

```python
a = 10
b = 20

print(a + b)
```

Output:

```text
30
```

But consider:

```python
sentence = "I love Python"
```

A computer can store and process the characters in this sentence, but it does not automatically understand its meaning.

Embedding models convert text into numerical representations.

These representations allow mathematical algorithms to compare relationships between different pieces of information.

### Basic Workflow

```text
Human Language
      |
      v
Embedding Model
      |
      v
Numerical Vector
      |
      v
Similarity Calculation
      |
      v
Find Related Information
```

---

## 5. How Embeddings Solve These Problems

Consider two sentences:

Sentence A:

```text
I want to learn Python.
```

Sentence B:

```text
I want to study programming.
```

The words are different, but their meanings are related.

An embedding model converts both sentences into numerical vectors.

A similarity calculation can then estimate how closely these vectors relate.

This allows semantic search to find relevant information without requiring exact keyword matches.

### Important Points

- Embeddings represent information numerically.
- Similar meanings tend to have similar vector representations.
- Semantic search compares numerical representations.
- Different wording does not necessarily prevent relevant information from being retrieved.

---

## 6. Keyword Search vs Semantic Search

| Keyword Search | Semantic Search |
|---|---|
| Primarily focuses on matching words. | Focuses on meaning and relationships. |
| Can struggle with different wording. | Can identify related expressions. |
| Often uses inverted indexes. | Uses embeddings and vector similarity. |
| Useful for exact terms. | Useful for meaning-based retrieval. |

### Example

User searches:

```text
How do I become a better programmer?
```

Stored information:

```text
Practice coding regularly to improve your programming skills.
```

Keyword search may struggle with the different expressions.

Semantic search can identify the relationship between:

- Become better
- Improve skills
- Programmer
- Coding

---

## 7. Why Are Embeddings Important for RAG?

RAG stands for:

**Retrieval-Augmented Generation**

RAG is an architecture that retrieves relevant external information and provides it to an LLM to help generate an answer.

Embeddings are commonly used in the retrieval stage.

### Basic RAG Workflow

```text
       Your Documents
              |
              v
       Document Chunking
              |
              v
      Generate Embeddings
              |
              v
        Vector Database
              |
              |
       User Asks Question
              |
              v
       Query Embedding
              |
              v
      Similarity Search
              |
              v
     Retrieve Relevant Chunks
              |
              v
         Send to LLM
              |
              v
       Generate Answer
```

### Why are embeddings useful in RAG?

1. They help retrieve relevant document chunks.
2. They help identify information based on meaning.
3. They reduce dependence on exact keyword matching.
4. They help provide relevant context to an LLM.
5. They support document-based AI chatbots.

Important:

Embeddings are commonly used for retrieval, but RAG systems can also combine semantic search with keyword search and other ranking techniques.

---

## 8. Real-World Applications of Embeddings

### 1. AI Chatbots

Help retrieve relevant information based on the meaning of user questions.

### 2. Document Search

Find relevant information inside PDFs, Word documents, and other files.

### 3. Recommendation Systems

Find similar products, movies, and content.

### 4. Semantic Search Engines

Find information based on meaning instead of only exact word matches.

### 5. RAG Applications

Retrieve relevant information from external knowledge sources before generating answers.

---

## 9. Python Practical Example

Let's understand the difference between storing text and representing it using an example vector.

Filename:

```text
why_embeddings.py
```

Code:

```python
# Original text
sentence = "I want to learn Python"

# Example embedding vector
embedding = [0.21, 0.45, -0.32, 0.78]

print("Original Text:")
print(sentence)

print("\nNumerical Representation:")
print(embedding)

print("\nNumber of Dimensions:")
print(len(embedding))
```

Output:

```text
Original Text:
I want to learn Python

Numerical Representation:
[0.21, 0.45, -0.32, 0.78]

Number of Dimensions:
4
```

Note:

The vector above is manually created for educational purposes. A real embedding model generates vectors automatically.

---

## 10. Important Terminologies

| Term | Definition |
|---|---|
| Embeddings | Numerical representations of information. |
| Vector | An ordered collection of numbers. |
| Keyword Search | Search primarily based on matching words. |
| Semantic Search | Search based on meaning and relationships. |
| Similarity Search | Finding vectors that are similar to a query vector. |
| Embedding Model | Model that generates numerical representations. |
| RAG | Retrieval-Augmented Generation. |
| Vector Database | Database designed to store and search vectors. |
| Query Embedding | Numerical representation of a user's search query. |
| Document Embedding | Numerical representation of document content. |

---

# 11. Interview Questions and Answers

### Q1. Why do we need embeddings?

Embeddings allow computers to represent information numerically and compare semantic relationships between different pieces of information.

### Q2. What problem do embeddings solve?

They help overcome limitations of exact keyword matching by representing information in a way that allows semantic similarity comparisons.

### Q3. What is the difference between keyword search and semantic search?

Keyword search primarily matches words, whereas semantic search uses embeddings to find information with related meanings.

### Q4. Why are numerical representations important in AI?

Numerical representations allow machine learning algorithms to perform mathematical operations and compare relationships between data.

### Q5. Can embeddings identify synonyms?

Yes. Embedding models can learn relationships between words and expressions with similar meanings.

### Q6. Why are embeddings important in RAG?

They help retrieve relevant document chunks based on the meaning of a user's query and provide useful context to an LLM.

### Q7. Can semantic search return incorrect results?

Yes. Embeddings are not perfect. Semantic search can retrieve irrelevant results depending on the model, data quality, and similarity ranking.

### Q8. Are embeddings a replacement for keyword search?

No. Both approaches have advantages. Many modern search systems combine keyword search and semantic search.

### Q9. What is a query embedding?

A query embedding is the numerical vector generated from a user's search query using an embedding model.

### Q10. What is a document embedding?

A document embedding is a numerical representation generated from document text.

### Q11. Can embeddings be used without an LLM?

Yes. Embeddings can independently support semantic search, clustering, recommendations, and similarity comparisons.

### Q12. What is the role of embeddings in an AI chatbot?

They help retrieve information relevant to user questions, especially when the question uses different wording from the stored information.

---

# 12. Practice Questions

Try answering these questions yourself.

1. Why do we need embeddings?
2. What are the limitations of traditional keyword search?
3. Why do computers use numerical representations?
4. How do embeddings help with synonyms?
5. What is the difference between keyword search and semantic search?
6. Why are embeddings important in RAG?
7. What is a query embedding?
8. What is a document embedding?
9. Can embeddings work without an LLM?
10. Why do some modern search systems combine keyword and semantic search?

### Python Practice

Create a Python file named:

```text
why_embeddings.py
```

Your task:

1. Create a variable containing a sentence.
2. Create an example vector with five numerical values.
3. Print the original sentence.
4. Print the vector.
5. Print the number of dimensions.

---

# 13. Lesson Summary

In this lesson, we learned:

- Why embeddings are needed.
- Problems with traditional keyword search.
- Why different sentences can have similar meanings.
- Why computers use numerical representations.
- How embeddings help identify semantic relationships.
- Difference between keyword search and semantic search.
- Why embeddings are important in RAG.
- Real-world applications of embeddings.

---

# 14. Next Lesson

## Lesson 3 – How Text Becomes Vectors

In the next lesson, we will understand:

1. How computers process text.
2. What tokenization is.
3. How text is broken into tokens.
4. How tokens become numerical representations.
5. How embedding models generate vectors.
6. A practical Python example.
7. The relationship between tokens and embeddings.

**Module 4 – Embeddings and Semantic Search**

**Lesson 2: Completed**