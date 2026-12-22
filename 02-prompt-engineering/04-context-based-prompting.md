# Module 2: Prompt Engineering

# Lesson 4: Context-Based Prompting

## 1. Introduction

In Prompt Engineering, context is important because it helps an AI model understand the user's situation, requirements, and goals.

For example, imagine asking a teacher:

"Explain Python functions."

The teacher doesn't know:
- Are you a beginner or experienced developer?
- Are you learning Python or JavaScript?
- Do you want theory or practical examples?

Now imagine saying:

"I am a beginner learning Python. I already understand variables and loops. Please explain Python functions using simple examples."

Now the teacher understands your situation and can give a more relevant explanation.

The same idea applies to AI.

### What is Context-Based Prompting?

Context-Based Prompting is a prompting technique where we provide relevant background information to an AI model before asking it to perform a task.

**Simple definition:**

Context-Based Prompting = Giving AI relevant background information so it can understand the task and generate a more relevant response.

---

## 2. Why Is Context Important?

If you provide insufficient context, an AI model may:

1. Make assumptions.
2. Give a generic answer.
3. Explain something at the wrong difficulty level.
4. Use the wrong programming language.
5. Miss important requirements.

### Example A: Without Context

```text
Explain loops.
```

Problem: AI doesn't know which programming language or experience level you mean.

### Example B: With Context

```text
I am a beginner learning Python.

I already understand variables and conditional statements.

Explain Python loops step by step.

Requirements:
1. Explain for loops first.
2. Explain while loops next.
3. Give practical examples.
4. Explain the output of each example.
5. Give me practice questions.
```

This prompt provides useful background and clear requirements.

---

## 3. Main Components of Context

When writing a context-based prompt, you can provide different types of background information.

### 1. User Background

Tell AI who you are and your experience level.

Example:

```text
I am a beginner Python developer.
I have basic knowledge of variables, loops, and functions.
```

### 2. Task Background

Explain what you are currently working on.

Example:

```text
I am developing a student management system using Python.
```

### 3. Previous Knowledge

Tell AI what you already understand.

Example:

```text
I already understand Python lists and dictionaries.
I have not learned classes and objects yet.
```

### 4. Project Requirements

Explain what your project needs.

Example:

```text
I need to create a student management system.

The system should:
1. Add students.
2. Display student details.
3. Update student information.
4. Delete student records.
```

### 5. Technical Environment

Tell AI about the technologies and tools you are using.

Example:

```text
Programming Language: Python
Editor: VS Code
Operating System: Windows
Database: MySQL
```

### 6. Expected Outcome

Explain what result you want.

Example:

```text
I want a beginner-friendly solution with clean code,
step-by-step explanations, and practical examples.
```

**Developer Tip:** Not every prompt needs all six components. Include only information that helps the AI complete your task correctly.

---

## 4. Context vs Instructions

This is an important concept in Prompt Engineering.

Many beginners confuse context with instructions.

### Context

Context means background information.

Example:

```text
I am a beginner learning Python.
I already understand variables and loops.
```

It tells the AI about your situation.

### Instructions

Instructions tell the AI what task to perform.

Example:

```text
Explain Python functions step by step.
Give three practical examples.
```

It tells the AI what to do.

### Comparison

| Context | Instructions |
|---|---|
| I am learning Python. | Explain Python functions. |
| I am a beginner. | Use simple English. |
| I am building a website. | Review my code. |
| I use TypeScript. | Find and fix TypeScript errors. |

**Remember:**

- Context = What AI should know.
- Instructions = What AI should do.

---

## 5. How to Write a Context-Based Prompt

Let's build a prompt step by step.

### Scenario

You want AI to help you learn Python OOP (Object-Oriented Programming).

### Step 1: Give Background Information

```text
I am learning Python from beginner level.
```

### Step 2: Explain Your Current Knowledge

```text
I understand variables, data types, loops,
functions, and lists.
```

### Step 3: Explain Your Goal

```text
My goal is to understand Object-Oriented Programming
and use it in real-world projects.
```

### Step 4: Give Instructions

```text
Explain classes and objects step by step.
Use practical examples.
Explain every important line of code.
```

### Step 5: Define Expected Output

```text
Use headings, code examples, and practice questions.
Include interview questions with answers.
```

### Complete Prompt

```text
Context:

I am learning Python from beginner level.

I already understand:
1. Variables
2. Data types
3. Loops
4. Functions
5. Lists

My goal is to understand Object-Oriented Programming
and use it in real-world projects.

Instructions:

1. Explain classes and objects step by step.
2. Use simple English.
3. Show practical Python examples.
4. Explain every important line of code.
5. Explain common mistakes.

Output Format:

1. Concept explanation
2. Syntax
3. Practical examples
4. Practice questions
5. Interview questions with answers
```

This prompt provides the AI with enough background to generate a more relevant explanation.

---

## 6. Real-World Applications

### Example 1: AI Coding Assistant

Imagine you are building an AI coding assistant.

Provide this context:

```text
Project: E-commerce website

Frontend: React
Language: TypeScript
Backend: Node.js
Database: MongoDB

Current Problem:
I am getting a TypeScript error
while submitting the login form.
```

Then provide instructions:

```text
Analyse the error and suggest a solution.

Explain why the error occurs and provide corrected code.
```

The AI can now understand the technical environment and give a more relevant answer.

### Example 2: Customer Support Chatbot

Imagine an e-commerce customer asks:

"Where is my order?"

The application might provide this context:

```text
Customer Name: Rahul
Order ID: ORD1024
Order Status: Shipped
Expected Delivery: 25 December
```

Instruction:

```text
Act as a customer support assistant.

Explain the order status politely.
Do not invent information.
```

Possible AI response:

```text
Hello Rahul!

Your order ORD1024 has been shipped.
Your expected delivery date is 25 December.

Thank you for shopping with us!
```

**Important Developer Concept:**

The AI does not automatically know the customer's order details.

Your application must retrieve the information from its database and provide it as context, or connect the model to authorised tools.

### Example 3: RAG Applications

RAG stands for Retrieval-Augmented Generation.

Imagine you build a chatbot that answers questions about company documents.

User asks:

```text
What is the company's leave policy?
```

A RAG application typically performs these steps:

1. Receives the user's question.
2. Searches relevant company documents.
3. Retrieves useful document sections.
4. Adds those sections to the prompt as context.
5. Sends the prompt to the LLM.
6. Returns an answer based on the retrieved information.

**Simple RAG Workflow:**

```text
User Question
      |
      v
Retrieve Relevant Documents
      |
      v
Add Retrieved Text as Context
      |
      v
Send Context + Question to LLM
      |
      v
LLM Generates Answer
      |
      v
Return Answer to User
```

This is one of the main ways context is used in RAG applications.

---

## 7. Context Window

Now let's understand an important LLM concept.

### What Is a Context Window?

A context window is the amount of information a language model can process as input and use while generating a response.

It is generally measured in tokens.

A token can be:
- A complete word.
- Part of a word.
- A punctuation mark.
- A number or other text unit.

Example:

```text
I am learning Python.
```

The model processes this text as tokens. The exact token count depends on the tokenizer.

### Why Does the Context Window Matter?

Imagine providing AI with:

- 100 pages of documentation.
- 50 code files.
- 20 previous conversations.
- A long list of instructions.

All this information may not fit inside the model's available context window.

When too much information is supplied, some content may need to be removed, shortened, or retrieved selectively.

### Developer Best Practices

1. Provide relevant information only.
2. Remove unnecessary details.
3. Organise long context using headings.
4. Keep important instructions clear.
5. Use RAG to retrieve relevant information from large document collections.

**Remember:** A larger context window does not automatically mean better answers. Relevant and well-organised context is also important.

---

## 8. Common Mistakes

| Mistake | Better Approach |
|---|---|
| Providing incomplete background | Explain the relevant situation |
| Giving too much unrelated information | Include only relevant context |
| Mixing context and instructions | Separate background from tasks |
| Providing outdated information | Supply updated information |
| Assuming AI knows your project | Share project details |
| Providing conflicting details | Check and correct the context |

### Important Warning

Context can contain incorrect information.

If you provide incorrect project details, the AI may generate an answer based on those incorrect details.

Always verify important information.

---

## 9. Best Practices

Here are some practices experienced developers follow:

1. **Be Specific:** Give clear background information.
2. **Be Relevant:** Include information connected to the task.
3. **Be Organised:** Use headings and bullet points.
4. **Provide Technical Details:** Include programming language, framework, error messages, and relevant code.
5. **Separate Context and Instructions:** Make the prompt easier to understand.
6. **Avoid Unnecessary Information:** Too much irrelevant context can distract from the task.
7. **Verify the Response:** Context improves relevance but does not guarantee correctness.

---

## 10. Practical Exercises

### Exercise 1: Basic Context

Write a prompt that asks AI to explain Python dictionaries.

Your context should include:

- You are a beginner.
- You already understand Python lists.
- You want practical examples.

### Exercise 2: Project Context

Imagine you are building a student management system.

Your technology stack:

- Frontend: React
- Language: TypeScript
- Backend: Node.js
- Database: MongoDB

Write a context-based prompt asking AI to help you create a student registration feature.

### Exercise 3: RAG Context

Imagine you have a company PDF containing its employee leave policy.

Write a prompt that asks AI to answer employee questions using only the supplied document context.

Include an instruction that says the AI should admit when the answer is not available in the document.

---

## 11. Interview Questions and Answers

### Q1. What is Context-Based Prompting?

**Answer:** Context-Based Prompting is a technique in which relevant background information is provided to an AI model so that it can better understand the task and generate more relevant responses.

### Q2. Why Is Context Important in Prompt Engineering?

**Answer:** Context helps an AI understand the user's situation, requirements, technical environment, and goals. It reduces unnecessary assumptions and helps generate more relevant answers.

### Q3. What Is the Difference Between Context and Instructions?

**Answer:**
- Context provides background information.
- Instructions explain what the AI should do.

### Q4. What Is a Context Window?

**Answer:** A context window is the amount of information a language model can process and use during a conversation or generation request. It is generally measured in tokens.

### Q5. Can Providing More Context Always Improve the AI Response?

**Answer:** No. Too much irrelevant or conflicting information can reduce response quality. Providing relevant and well-organised context is more useful.

### Q6. How Is Context-Based Prompting Used in RAG?

**Answer:** In RAG, relevant information is retrieved from external documents or databases and added to the prompt as context. The LLM uses this information to generate an answer.

### Q7. Does an LLM Automatically Access a Company's Database When Context Is Provided?

**Answer:** No. The application must retrieve the necessary data and provide it to the model or connect the model to authorised tools.

### Q8. What Are Some Best Practices for Context-Based Prompting?

**Answer:**

1. Provide relevant background.
2. Organise information clearly.
3. Avoid unnecessary details.
4. Separate context from instructions.
5. Verify the information provided.

---

## 12. Lesson Summary

In this lesson, we learned:

- What Context-Based Prompting means.
- Why context is important.
- Six components of useful context.
- The difference between context and instructions.
- How to write context-based prompts.
- Real-world applications.
- How context works in RAG applications.
- What a context window is.
- Common mistakes and best practices.

### Remember These Three Concepts

| Concept | Meaning |
|---|---|
| Context | Background information |
| Instructions | What AI should do |
| Context Window | Information the model can process in its context |

---

## 13. Next Lesson

**Lesson 5: Chain-of-Thought Prompting**

Topics:

1. What is step-by-step prompting?
2. Why breaking tasks into steps helps.
3. Zero-shot Chain-of-Thought prompting.
4. Step-by-step reasoning examples.
5. Practical developer use cases.
6. Limitations and best practices.
7. Practical exercises.
8. Interview questions and answers.

**End of Lesson 4**
