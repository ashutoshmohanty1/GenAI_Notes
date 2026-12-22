# Module 2: Prompt Engineering

# Lesson 5: Chain-of-Thought Prompting

## 1. Introduction

In Prompt Engineering, we sometimes need AI to solve complex problems instead of simply providing a final answer.

For this purpose, we can use structured, step-by-step prompting.

### What is Chain-of-Thought Prompting?

Chain-of-Thought (CoT) Prompting is an approach that encourages a language model to work through a problem in an organised, step-by-step way.

**Simple definition:**

Chain-of-Thought Prompting = Encouraging AI to provide a structured explanation of how to solve a problem.

### Basic Example

Without step-by-step prompting:

```text
What is 25 × 12?
```

Possible response:

```text
300
```

With step-by-step prompting:

```text
Calculate 25 × 12.

Break the calculation into clear steps
and explain the result.
```

Possible response:

```text
Step 1:
Break 12 into 10 + 2.

Step 2:
25 × 10 = 250.

Step 3:
25 × 2 = 50.

Step 4:
250 + 50 = 300.

Final Answer: 300
```

The second prompt requests a structured explanation rather than only the final answer.

**Important:** A displayed step-by-step explanation is not necessarily the model's complete internal reasoning process. In modern AI applications, requesting a clear explanation is often more practical than requesting hidden internal reasoning.

---

## 2. Why Is Step-by-Step Prompting Useful?

Consider this example:

A user purchases three products:

- Product A = ₹500
- Product B = ₹300
- Product C = ₹200
- GST = 18%

A structured solution:

### Step 1: Calculate the subtotal

```text
500 + 300 + 200 = 1000
```

### Step 2: Calculate GST

```text
1000 × 18 / 100 = 180
```

### Step 3: Calculate the final amount

```text
1000 + 180 = 1180
```

Final Amount = ₹1180

### Benefits

1. Better structure: Complex tasks can be divided into smaller steps.
2. Easier debugging: Developers can inspect explanations and identify mistakes.
3. Better learning: Beginners can understand how a solution is obtained.
4. Better task organisation: Multi-part instructions become easier to follow.
5. Clearer output: Users can understand the result instead of receiving only an answer.

---

## 3. Step-by-Step Prompting

Step-by-step prompting means explicitly asking an AI model to organise a solution into a sequence of steps.

### Example 1: Python Programming

Basic prompt:

```text
Write a Python program to check whether
a number is even or odd.
```

Step-by-step prompt:

```text
I am a beginner learning Python.

Write a Python program to check whether
a number is even or odd.

Explain the solution in these steps:

1. Explain the problem.
2. Explain the modulo operator (%).
3. Write the Python code.
4. Explain each line.
5. Show the output for an even number.
6. Show the output for an odd number.
```

Possible Python solution:

```python
number = 10

if number % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```

Explanation:

- `number = 10`: Stores the number.
- `%`: Calculates the remainder.
- `number % 2 == 0`: Checks whether the remainder is zero.
- If true, the number is even.
- Otherwise, the number is odd.

Output:

```text
Even number
```

### Example 2: Debugging Code

Consider this Python code:

```python
a = 10
b = 0

result = a / b

print(result)
```

Prompt:

```text
Act as an experienced Python developer.

Analyse this code.

Follow these steps:

1. Identify the error.
2. Explain why it occurs.
3. Show the corrected code.
4. Explain how the correction works.
5. Suggest how to prevent this error.
```

The AI should identify that dividing by zero raises a `ZeroDivisionError`.

Corrected code:

```python
a = 10
b = 0

if b != 0:
    result = a / b
    print(result)
else:
    print("Cannot divide by zero")
```

This approach is useful when developing coding assistants and debugging applications.

---

## 4. Zero-Shot Chain-of-Thought Prompting

### What Is Zero-Shot Chain-of-Thought?

Zero-Shot Chain-of-Thought is a prompting approach where you ask a model to work through a problem without providing worked examples.

A commonly known prompt phrase is:

```text
Let's think step by step.
```

### Example

```text
A shopkeeper has 100 apples.

He sells 35 apples in the morning
and 25 apples in the evening.

How many apples are left?

Solve the problem step by step.
```

Possible explanation:

```text
Step 1:
Starting apples = 100

Step 2:
Apples sold = 35 + 25 = 60

Step 3:
Remaining apples = 100 - 60 = 40

Final Answer: 40 apples
```

### Why Is It Called Zero-Shot?

Because you did not provide the model with a worked example of how to solve a similar problem.

You simply gave the task and requested a structured solution.

---

## 5. Chain-of-Thought vs Few-Shot Prompting

We learned Zero-Shot, One-Shot, and Few-Shot Prompting in Lesson 2.

Let's compare them.

| Technique | What You Provide |
|---|---|
| Zero-Shot Prompting | Task without examples |
| One-Shot Prompting | One example |
| Few-Shot Prompting | Multiple examples |
| Chain-of-Thought Prompting | Encourages structured, step-by-step problem solving |

### Can We Combine Few-Shot and Chain-of-Thought?

Yes!

You can provide examples that demonstrate a preferred solution format and then ask AI to apply that format to a new problem.

Example:

```text
Example:

Question:
A product costs ₹100. Discount is ₹10.

Solution:
Step 1: Original price = ₹100
Step 2: Discount = ₹10
Step 3: Final price = 100 - 10 = ₹90

Now solve:

Question:
A product costs ₹500. Discount is ₹50.

Use the same solution format.
```

This combines example-based prompting with structured solution explanations.

---

## 6. Practical Developer Applications

Structured step-by-step prompting can be useful in several developer workflows.

### 1. Code Debugging

Ask AI to:
- Identify the error.
- Explain the cause.
- Suggest a correction.
- Explain the corrected code.

### 2. Data Analysis

Ask AI to:
- Explain the calculation.
- Identify relevant data.
- Provide a summary.
- State assumptions.

### 3. Business Applications

Break complex business requests into smaller tasks.

### 4. Educational Applications

Explain programming concepts in an understandable sequence.

### 5. RAG Applications

Ask AI to provide answers supported by retrieved document passages.

**Important:** Structured explanations do not guarantee correctness. Important calculations and code should still be validated.

---

## 7. Limitations and Best Practices

### Limitations

1. Step-by-step explanations can still contain incorrect information.
2. Long explanations may contain unnecessary details.
3. The model may confidently explain an incorrect answer.
4. Asking for hidden internal reasoning does not guarantee access to it.
5. A complicated prompt does not automatically make a weak model more capable.

### Best Practices

1. Ask for a concise explanation of the solution.
2. Break large tasks into smaller, clear subtasks.
3. Specify the expected output format.
4. Ask for assumptions to be stated.
5. Validate calculations, code, and important claims.
6. Use deterministic code or trusted external verification for important tasks.

### Developer Insight

When building production AI applications, prefer requesting structured outputs such as:

- Steps
- Result
- Assumptions
- Explanation

Avoid depending on an unrestricted reasoning transcript.

---

## 8. Practical Exercises

### Exercise 1: Basic Calculation

A student gets marks in three subjects:

- Python = 80
- JavaScript = 70
- TypeScript = 90

Calculate the total and average marks.

Write a prompt that asks AI to:

1. Calculate the total.
2. Calculate the average.
3. Explain the calculation step by step.
4. Show the final result clearly.

### Exercise 2: Python Debugging

Consider the following code:

```python
numbers = [10, 20, 30]

print(numbers[3])
```

Write a prompt asking AI to:

1. Identify the error.
2. Explain why it occurs.
3. Correct the code.
4. Explain the solution.

### Exercise 3: Few-Shot + Step-by-Step Prompting

Provide an example of a mathematical problem with a structured solution.

Then ask AI to solve another similar problem using the same format.

---

## 9. Interview Questions and Answers

### Q1. What Is Chain-of-Thought Prompting?

**Answer:** Chain-of-Thought Prompting is an approach that encourages a language model to work through a problem in an organised, step-by-step way.

### Q2. Why Is Step-by-Step Prompting Useful?

**Answer:** It helps break complex problems into smaller tasks, improves the structure of explanations, and makes solutions easier to understand and inspect.

### Q3. What Is Zero-Shot Chain-of-Thought?

**Answer:** It is an approach where the model is asked to solve a problem step by step without being given worked examples.

### Q4. What Is a Common Phrase Used in Zero-Shot CoT?

**Answer:**

```text
Let's think step by step.
```

### Q5. Can Few-Shot Prompting and Chain-of-Thought Be Combined?

**Answer:** Yes. We can provide examples with structured solutions and ask the model to follow the same solution format for a new problem.

### Q6. Does a Step-by-Step Explanation Guarantee a Correct Answer?

**Answer:** No. AI can still make mistakes in calculations, explanations, or code. Important results should be verified.

### Q7. What Is a Practical Application of Chain-of-Thought-Style Prompting?

**Answer:** Code debugging, data analysis, educational applications, and structured problem-solving workflows are common applications.

### Q8. Should Developers Request Hidden Internal Reasoning in Production Applications?

**Answer:** Developers should generally request concise explanations, relevant assumptions, and structured results rather than depending on hidden internal reasoning transcripts.

---

## 10. Lesson Summary

In this lesson, we learned:

- What Chain-of-Thought Prompting means.
- Why step-by-step prompting is useful.
- How to write step-by-step prompts.
- What Zero-Shot Chain-of-Thought means.
- How Few-Shot and Chain-of-Thought prompting can be combined.
- Practical developer applications.
- Limitations and best practices.
- Interview questions and answers.

### Important Concepts

| Concept | Meaning |
|---|---|
| Chain-of-Thought Prompting | Encourages structured problem solving |
| Step-by-Step Prompting | Requests an organised sequence of solution steps |
| Zero-Shot CoT | Requests stepwise problem solving without worked examples |
| Few-Shot + CoT | Uses examples with structured solutions |

---

## 11. Next Lesson

**Lesson 6: Prompt Templates and Variables**

Topics:

1. What are prompt templates?
2. Why prompt templates are useful.
3. What are variables in prompts?
4. How to use placeholders.
5. Dynamic prompt generation.
6. Python implementation.
7. Real-world developer applications.
8. Practical exercises.
9. Interview questions and answers.

**End of Lesson 5**