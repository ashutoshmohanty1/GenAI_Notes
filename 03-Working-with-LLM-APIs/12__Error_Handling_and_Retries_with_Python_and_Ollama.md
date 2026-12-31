# Lesson 12 – Error Handling and Retries with Python and Ollama

## 1. Introduction

In this lesson, we learn how to handle errors in Python applications, especially when working with Ollama and LLMs.

When building an AI chatbot, different problems can occur:

- Ollama is not running.
- The requested model doesn't exist.
- The connection is interrupted.
- The server takes too long to respond.
- An invalid request is sent.
- Something goes wrong in Python code.

Without proper error handling, our application might crash.

**Lesson Goal:** Learn how to detect errors, handle exceptions, retry failed requests and build more reliable AI applications.

---

## 2. What Is an Error?

An error is a problem that prevents a program from performing an operation successfully.

Example:

```python
number = 10

result = number / 0

print(result)
```

Output:

```text
ZeroDivisionError: division by zero
```

Python cannot divide a number by zero.

This is an example of a runtime error.

---

## 3. Types of Errors in Python

There are three important categories.

### A. Syntax Errors

Syntax errors happen when Python code doesn't follow Python's grammar rules.

Example:

```python
if 10 > 5
    print("Ten is greater")
```

We forgot the colon (`:`).

Output:

```text
SyntaxError: expected ':'
```

### B. Runtime Errors

Runtime errors happen while the program is running.

Example:

```python
number = 10

result = number / 0
```

Output:

```text
ZeroDivisionError: division by zero
```

### C. Logical Errors

Logical errors happen when the program runs without crashing but produces an incorrect result.

Example:

```python
length = 10
width = 5

area = length + width

print(area)
```

Output:

```text
15
```

The correct formula is:

```python
area = length * width
```

The program runs, but the calculation is incorrect.

---

## 4. What Is Error Handling?

Error handling is the process of detecting and managing errors so that your application can respond appropriately instead of unexpectedly crashing.

### Without Error Handling

```text
User sends request
       |
       v
Error occurs
       |
       v
Program crashes
```

### With Error Handling

```text
User sends request
       |
       v
Error occurs
       |
       v
Program handles error
       |
       v
User receives helpful message
```

Example user-friendly message:

```text
Sorry, the AI service is currently unavailable.
Please try again later.
```

---

## 5. Why Is Error Handling Important in AI Applications?

Imagine your chatbot uses Ollama.

```python
from ollama import chat

response = chat(
    model="llama3.2",
    messages=[
        {
            "role": "user",
            "content": "Explain Python."
        }
    ]
)

print(response.message.content)
```

This works when Ollama is running and the model is available.

But different problems can happen.

### Common Errors in Ollama Applications

| Problem | Possible Cause |
|---|---|
| Connection error | Ollama is not running |
| Model not found | Model hasn't been downloaded |
| Timeout | Request takes too long |
| Invalid request | Incorrect request parameters |
| Empty response | No text was returned |
| Unexpected error | Another problem occurred during execution |

Error handling helps us manage these situations safely.

---

## 6. First Practical Example: Understanding the Problem

Create:

`error_example.py`

```python
number = 10

result = number / 0

print("Result:", result)

print("Program finished!")
```

Run:

```powershell
python error_example.py
```

The program raises a `ZeroDivisionError`.

The following line never executes:

```python
print("Program finished!")
```

This happens because Python stops execution when an unhandled exception occurs.

---

## 7. Practical Exercises

### Exercise 1 – Division Error

Write a program that divides 100 by 0 and observe the error.

### Exercise 2 – Invalid Conversion

```python
number = int("hello")

print(number)
```

Run it and identify the error.

### Exercise 3 – Missing File

```python
file = open("unknown.txt", "r")
```

Run it and observe what happens.

---

## 8. Interview Questions and Answers

### Q1. What is error handling in Python?

**Answer:** Error handling is a mechanism used to detect and manage runtime errors so that an application can respond appropriately instead of crashing unexpectedly.

### Q2. What is a runtime error?

**Answer:** A runtime error occurs while a program is executing, such as dividing a number by zero.

### Q3. What is a syntax error?

**Answer:** A syntax error occurs when Python code does not follow the language's grammar rules.

### Q4. What is a logical error?

**Answer:** A logical error occurs when a program executes successfully but produces an incorrect result because of incorrect logic.

### Q5. Why is error handling important in an AI chatbot?

**Answer:** It helps manage problems such as unavailable Ollama services, missing models, timeouts and failed requests without unexpectedly crashing the chatbot.

---

## 9. Lesson Summary

In this lesson, we learned:

- What errors are.
- Types of Python errors.
- Syntax errors.
- Runtime errors.
- Logical errors.
- What error handling means.
- Why error handling is important in AI applications.
- Common errors in Ollama applications.
- How unhandled exceptions can stop a program.

---

## 10. Next Lesson – Lesson 13: Building Your First AI Chatbot

This is the final lesson of Module 3.

We will build a working Python chatbot connected to Ollama.

Topics:

1. Understanding chatbot architecture.
2. Setting up the project.
3. Connecting Python with Ollama.
4. Creating conversation history.
5. Implementing system, user and assistant messages.
6. Sending prompts to the model.
7. Displaying streaming responses.
8. Handling errors.
9. Building the complete chatbot.
10. Testing and improving the chatbot.

**Final Goal:** Build your first working AI chatbot using Python and Ollama.