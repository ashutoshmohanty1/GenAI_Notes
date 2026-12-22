# Module 2: Prompt Engineering

## Lesson 3: Role-Based and Instruction-Based Prompting

## 1. Introduction

In Prompt Engineering, we need to communicate with an AI model clearly so that it understands what we want.

Two important prompting techniques are:

1. Role-Based Prompting
2. Instruction-Based Prompting

They help us control how the AI behaves and what task it performs.

---

## 2. Role-Based Prompting

### What is Role-Based Prompting?

Role-Based Prompting means assigning a specific role or identity to the AI before asking it to perform a task.

It tells the AI **who it should act like** or **what perspective it should use** when answering.

### Basic Example

Without a role:

```text
Explain Python.
```

With a role:

```text
Act as an experienced Python developer.
Explain Python to a complete beginner using simple examples.
```

The second prompt gives the AI a clearer perspective and teaching style.

### Common Roles

| Role | Purpose |
|---|---|
| Python Teacher | Explains Python concepts |
| Code Reviewer | Reviews code and finds problems |
| Technical Interviewer | Asks interview questions |
| Customer Support Agent | Helps customers |
| Business Analyst | Analyses business requirements |
| Technical Writer | Creates technical documentation |

### Practical Examples

**Example 1: Python Teacher**

```text
Act as an experienced Python teacher.

Explain Python functions to a beginner.
Use simple language and practical examples.
```

**Example 2: Code Reviewer**

```text
Act as a senior software developer.

Review the following Python code.
Find bugs, explain the problems, and suggest improvements.

Code:
def add(a, b):
    return a - b
```

**Example 3: Technical Interviewer**

```text
Act as a technical interviewer.

Ask me 5 beginner-level Python interview questions.
Ask one question at a time and evaluate my answers.
```

### Important Point

Giving an AI a role does not make it a real professional or guarantee that its answers are correct. It guides the response's perspective, tone, and approach.

---

## 3. Instruction-Based Prompting

### What is Instruction-Based Prompting?

Instruction-Based Prompting means giving the AI clear and specific instructions about the task you want it to perform.

It tells the AI **what to do and how to do it**.

### Basic Example

Poor prompt:

```text
Explain Python loops.
```

Better prompt:

```text
Explain Python for loops to a beginner.

Requirements:
1. Use simple English.
2. Explain step by step.
3. Show at least 3 examples.
4. Explain the output of each example.
5. Give me 3 practice questions.
```

The second prompt gives the AI clear instructions.

### Five Components of a Good Instruction-Based Prompt

A well-written prompt can contain these five components:

#### 1. Task

What should the AI do?

Example:

```text
Explain Python functions.
```

#### 2. Context

What background information should the AI know?

Example:

```text
I am a beginner in Python.
```

#### 3. Requirements

What must the AI include?

Example:

```text
Explain the concept step by step.
Include practical examples.
```

#### 4. Constraints

What limitations or restrictions should the AI follow?

Example:

```text
Use simple English.
Avoid advanced technical terminology.
Do not skip important steps.
```

#### 5. Output Format

How should the AI present the answer?

Example:

```text
Use headings, bullet points, and Python code blocks.
```

### Complete Example

```text
Task:
Explain Python functions.

Context:
I am a beginner in Python.

Requirements:
1. Explain what a function is.
2. Explain function syntax.
3. Show at least 3 examples.
4. Explain each example step by step.
5. Give me 5 practice questions.

Constraints:
1. Use simple English.
2. Do not skip important concepts.
3. Avoid unnecessary advanced topics.

Output Format:
Use headings, bullet points, and code blocks.
```

---

## 4. Combining Role-Based and Instruction-Based Prompting

We can combine both techniques in one prompt.

This is useful when we want to control both the AI's perspective and the task it performs.

### Example

```text
Role:
Act as an experienced Python developer and teacher.

Context:
I am a complete beginner in Python.

Task:
Teach me Python functions.

Requirements:
1. Explain the concept step by step.
2. Show practical examples.
3. Explain the output of each example.
4. Give me practice questions with answers.

Constraints:
1. Use simple English.
2. Do not skip important concepts.
3. Explain technical terms when they appear.

Output Format:
Use headings, examples, and code blocks.
```

### Another Example: TypeScript Code Review

```text
Act as a senior TypeScript developer.

I am learning TypeScript.

Review the following code:
function add(a: number, b: number) {
    return a + b;
}

Requirements:
1. Explain what the code does.
2. Identify possible improvements.
3. Explain the TypeScript concepts used.
4. Show an improved version if necessary.

Output Format:
Use headings and code blocks.
```

---

## 5. Real-World Application

### Customer Support Chatbot

Imagine an e-commerce company wants to create an AI customer support chatbot.

The company can use role-based and instruction-based prompting.

Example:

```text
Role:
Act as a professional e-commerce customer support assistant.

Context:
You help customers with orders, returns, and general product questions.

Instructions:
1. Answer politely.
2. Use simple language.
3. Ask for missing information when necessary.
4. Never invent order information.
5. If you do not know the answer, say so.

Output Format:
Provide a short and clear response.
```

**Important developer concept:**

A prompt alone does not give an AI access to a company's order database.

The application must retrieve the required order information and provide it to the model, or connect the model to authorized tools that can retrieve it.

---

## 6. Common Mistakes

1. Giving vague instructions.
2. Providing too little context.
3. Forgetting to specify the output format.
4. Giving conflicting instructions.
5. Adding unnecessary information.
6. Assuming that assigning a role guarantees expert-level accuracy.

**Best Practice:** Write prompts that clearly explain the task, context, requirements, constraints, and expected output.

---

## 7. Practice Exercises

### Exercise 1: Role-Based Prompting

Write a prompt that asks AI to act as a Python teacher and explain Python lists to a beginner.

### Exercise 2: Instruction-Based Prompting

Write a prompt asking AI to explain Python dictionaries.

Include:
- Task
- Context
- Requirements
- Constraints
- Output Format

### Exercise 3: Combined Prompting

Write a prompt asking AI to act as a senior JavaScript developer and review your JavaScript code.

Include at least 3 requirements and 2 constraints.

---

## 8. Interview Questions and Answers

### Q1. What is Role-Based Prompting?

**Answer:** Role-Based Prompting is a technique where we assign a specific role or perspective to an AI model so that it responds in a particular style or from a particular viewpoint.

### Q2. What is Instruction-Based Prompting?

**Answer:** Instruction-Based Prompting means giving an AI model clear instructions about what task to perform and how to perform it.

### Q3. What is the main difference between Role-Based and Instruction-Based Prompting?

**Answer:**

- Role-Based Prompting tells the AI who or how to act.
- Instruction-Based Prompting tells the AI what to do and how to complete the task.

### Q4. What are the five components of a good instruction-based prompt?

**Answer:**

1. Task
2. Context
3. Requirements
4. Constraints
5. Output Format

### Q5. Can we combine Role-Based and Instruction-Based Prompting?

**Answer:** Yes. Combining them helps guide the AI's perspective and gives it clear instructions to complete a task.

### Q6. Does assigning a role make an AI a real expert?

**Answer:** No. Assigning a role guides the AI's response style and perspective, but it does not guarantee correctness or real-world professional qualifications.

---

## 9. Lesson Summary

In this lesson, we learned:

- What Role-Based Prompting is.
- How to assign roles to AI.
- What Instruction-Based Prompting is.
- How to write clear instructions.
- The five components of a good prompt.
- How to combine role-based and instruction-based prompting.
- How these techniques are used in real-world applications.
- Common mistakes and best practices.

### Key Difference

| Technique | Main Purpose |
|---|---|
| Role-Based Prompting | Tells AI who or how to act |
| Instruction-Based Prompting | Tells AI what to do and how |

---

## 10. Next Lesson

**Lesson 4: Context-Based Prompting**

Topics:
1. What is Context-Based Prompting?
2. Why context is important.
3. How to provide context to an AI model.
4. Context vs Instructions.
5. Real-world examples.
6. Best practices and common mistakes.
7. Practical exercises.
8. Interview questions and answers.

**End of Lesson 3**