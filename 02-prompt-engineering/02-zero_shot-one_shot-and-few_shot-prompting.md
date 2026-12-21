# Module 2: Prompt Engineering

# Lesson 2: Zero-Shot, One-Shot and Few-Shot Prompting

---

## 1. Introduction

In Prompt Engineering, there are different techniques for communicating instructions to an AI model.

Three fundamental techniques are:

1. Zero-Shot Prompting
2. One-Shot Prompting
3. Few-Shot Prompting

The main difference between these techniques is the number of examples provided to the AI model.

---

## 2. Zero-Shot Prompting

### What is Zero-Shot Prompting?

Zero-Shot Prompting means asking an AI model to perform a task without providing any examples.

We simply provide instructions.

### Example

**Prompt:**

```text
Classify the following sentence as
Positive, Negative, or Neutral.

Sentence:
I love this product. It is amazing!
```

**Expected Output:**

```text
Positive
```

### How it works

1. Provide instructions.
2. AI processes the instructions.
3. AI performs the requested task.
4. AI generates the response.

### Advantages

- Easy to write.
- No examples required.
- Uses fewer prompt tokens.
- Quick to implement.

### Disadvantages

- May misunderstand complex instructions.
- Output can be inconsistent.
- Not always suitable for specialized tasks.

### When to use

- Simple question answering.
- Text summarization.
- Basic classification.
- Translation.
- General content generation.

---

## 3. One-Shot Prompting

### What is One-Shot Prompting?

One-Shot Prompting means providing exactly one example to an AI model before asking it to perform a similar task.

The example demonstrates the expected pattern or output.

### Example

**Prompt:**

```text
Classify customer feedback as Positive or Negative.

Example:

Input:
The delivery was very fast.

Output:
Positive

Now classify:

Input:
The product quality is terrible.

Output:
```

**Expected Output:**

```text
Negative
```

### How it works

1. Provide task instructions.
2. Provide one example.
3. AI understands the demonstrated pattern.
4. AI applies that pattern to new input.
5. AI generates the output.

### Advantages

- Demonstrates the expected pattern.
- Helps guide output formatting.
- Can improve consistency.
- Requires only one example.

### Disadvantages

- One example may not cover different situations.
- A poor example may guide the model incorrectly.
- The model may overgeneralize from one example.

### When to use

- Specific output formatting.
- Structured data extraction.
- Tasks with a clear response pattern.
- When instructions alone are insufficient.

---

## 4. Few-Shot Prompting

### What is Few-Shot Prompting?

Few-Shot Prompting means providing multiple examples to an AI model before asking it to perform a task.

Usually, examples demonstrate different situations and their expected outputs.

### Example

**Prompt:**

```text
Classify customer feedback as Positive,
Negative, or Neutral.

Example 1:

Input:
I love this product.

Output:
Positive

Example 2:

Input:
The product is terrible.

Output:
Negative

Example 3:

Input:
The product arrived yesterday.

Output:
Neutral

Now classify:

Input:
The quality is excellent and I am very happy.

Output:
```

**Expected Output:**

```text
Positive
```

### How it works

1. Provide task instructions.
2. Provide multiple examples.
3. AI identifies the patterns.
4. AI applies those patterns to new input.
5. AI generates the output.

### Advantages

- Demonstrates multiple patterns.
- Useful for specialized tasks.
- Can improve output consistency.
- Helps explain complex task requirements.

### Disadvantages

- Uses more tokens.
- Longer prompts may increase cost.
- Choosing good examples takes time.
- Contradictory examples may confuse the model.

### When to use

- Complex classification.
- Product categorization.
- Customer support automation.
- Information extraction.
- Tasks requiring specialized output formats.

---

## 5. Comparison

| Feature | Zero-Shot | One-Shot | Few-Shot |
|---|---|---|---|
| Examples | 0 | 1 | 2 or more |
| Prompt length | Usually short | Usually medium | Usually longer |
| Complexity | Simple tasks | Pattern guidance | More specialized patterns |
| Token usage | Usually lower | Usually higher | Usually higher |
| Demonstrations | None | One | Multiple |

### Easy way to remember

- Zero-Shot = Zero examples.
- One-Shot = One example.
- Few-Shot = Multiple examples.

**Important:** These are prompting techniques, not different AI models.

---

## 6. Real-World Applications

### Customer Feedback Classification

An AI application can classify customer feedback into Positive, Negative, and Neutral categories.

### E-commerce Product Classification

An AI application can categorize products into Electronics, Clothing, and Food.

### Information Extraction

An AI application can extract names, ages, dates, and other information from text.

### Customer Support Automation

An AI chatbot can follow demonstrated examples to generate responses in a consistent style.

---

## 7. Developer Best Practices

1. Start with Zero-Shot Prompting for simple tasks.
2. Use One-Shot when one example clarifies the expected output.
3. Use Few-Shot when multiple examples help demonstrate different patterns.
4. Provide accurate and relevant examples.
5. Avoid contradictory demonstrations.
6. Test prompts using different inputs.
7. Compare response quality, token usage, latency, and cost.
8. Verify important AI-generated results.

**Remember:** More examples do not automatically produce better results.

---

## 8. Interview Questions and Answers

**Q1. What is Zero-Shot Prompting?**

Answer: Zero-Shot Prompting is a technique where an AI model performs a task without receiving any examples.

**Q2. What is One-Shot Prompting?**

Answer: One-Shot Prompting provides exactly one example to demonstrate the expected task or output.

**Q3. What is Few-Shot Prompting?**

Answer: Few-Shot Prompting provides multiple examples to help an AI model understand a task and follow a demonstrated pattern.

**Q4. What is the difference between Zero-Shot and Few-Shot Prompting?**

Answer: Zero-Shot provides no examples, while Few-Shot provides multiple examples.

**Q5. Does Few-Shot Prompting train an LLM?**

Answer: No. Examples are supplied as part of the prompt context. They do not update the model's weights.

**Q6. When should we use Few-Shot Prompting?**

Answer: When a task has specialized patterns, classification rules, or output formats that are difficult to communicate through instructions alone.

**Q7. Does adding more examples always improve results?**

Answer: No. Examples should be relevant, accurate, and representative. More examples increase prompt length and do not guarantee better results.

---

## 9. Lesson Summary

In this lesson, we learned:

- Zero-Shot Prompting.
- One-Shot Prompting.
- Few-Shot Prompting.
- Differences between the three techniques.
- Their advantages and disadvantages.
- Real-world applications.
- Developer best practices.

### Key Takeaway

Choose the prompting technique based on the complexity of the task and the quality of results you need.

---

## Next Lesson

# Lesson 3: Role-Based and Instruction-Based Prompting

Topics:

1. What is Role-Based Prompting?
2. What is Instruction-Based Prompting?
3. How to assign roles to AI.
4. How to write clear instructions.
5. Differences between the two techniques.
6. Practical examples.
7. Real-world developer use cases.
8. Interview questions and answers.
