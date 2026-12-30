# Lesson 10 – Streaming Responses with Ollama

## 1. Introduction

In this lesson, we learn how to implement streaming responses using Ollama and Python.

When we send a prompt to an LLM, there are two ways to receive the response:

1. Normal response (complete response at once).
2. Streaming response (response received in small chunks).

**Lesson Goal:** Learn how to display AI responses progressively while the model is still generating them.

## 2. What is Streaming?

Streaming means receiving and displaying an AI response progressively instead of waiting for the complete response.

### Without Streaming

1. Send a prompt.
2. Model generates the complete answer.
3. Application waits.
4. Complete answer appears at once.

### With Streaming

1. Send a prompt.
2. Model starts generating.
3. Application receives small chunks.
4. Each chunk is displayed immediately.

Example:

```text
Chunk 1: Python
Chunk 2: is
Chunk 3: a
Chunk 4: programming
Chunk 5: language.
```

Actual chunks may contain parts of words or multiple words.

## 3. How Streaming Works

The streaming process:

```text
Python Application
       |
       v
Send Prompt to Ollama
       |
       v
Ollama Model
       |
       v
Generate Response
       |
       v
Send Response Chunks
       |
       v
Python Receives Chunks
       |
       v
Display Text Progressively
```

Ollama sends partial assistant messages as they become available.

## 4. Requirements

Before starting, make sure you have:

- Python installed.
- Ollama installed.
- Ollama running locally.
- At least one model downloaded.
- Ollama Python package installed.

### Check downloaded models

```powershell
ollama list
```

### Download a model

```powershell
ollama pull llama3.2
```

### Install Python package

```powershell
pip install ollama
```

## 5. Normal Response Without Streaming

Create a file:

`normal_response.py`

```python
from ollama import chat

response = chat(
    model="llama3.2",
    messages=[
        {
            "role": "user",
            "content": "Explain Python in simple English."
        }
    ]
)

print(response.message.content)
```

### Explanation

**1. Import Ollama chat**

```python
from ollama import chat
```

Imports the chat function from the Ollama Python library.

**2. Send a request**

```python
response = chat(
    model="llama3.2",
    messages=[...]
)
```

Sends the conversation to the selected model.

**3. Get the complete response**

```python
print(response.message.content)
```

Displays the complete response after generation finishes.

## 6. Streaming Response with Ollama

Create a file:

`streaming_response.py`

```python
from ollama import chat

stream = chat(
    model="llama3.2",
    messages=[
        {
            "role": "system",
            "content": "You are a helpful AI assistant. Explain things in simple English."
        },
        {
            "role": "user",
            "content": "Explain Python in simple English."
        }
    ],
    stream=True
)

print("AI: ", end="", flush=True)

for chunk in stream:
    content = chunk.message.content

    if content:
        print(content, end="", flush=True)

print()
```

### Explanation

**1. Enable streaming**

```python
stream=True
```

Enables streaming mode.

Instead of receiving one complete response, we receive multiple chunks.

**2. Receive chunks**

```python
for chunk in stream:
```

The `for` loop processes each incoming chunk.

**3. Extract response text**

```python
content = chunk.message.content
```

Gets the text from the current chunk.

**4. Print the response**

```python
if content:
    print(content, end="", flush=True)
```

- `end=""`: Prevents a new line after every chunk.
- `flush=True`: Displays the text immediately.

**5. Finish the output**

```python
print()
```

Moves the terminal cursor to a new line.

## 7. Important Python Concepts

### A. For Loop

A for loop executes a block of code for each item in an iterable.

Example:

```python
numbers = [1, 2, 3, 4]

for number in numbers:
    print(number)
```

The loop processes each number individually.

In streaming, the loop processes each response chunk.

### B. String Concatenation

String concatenation means combining strings.

Example:

```python
message = ""

message += "Hello"
message += " "
message += "World"

print(message)
```

Output:

```text
Hello World
```

### C. Conditional Statement

We use an `if` statement to check whether a chunk contains text.

```python
if content:
    print(content)
```

This avoids printing empty content.

## 8. Store the Complete Streaming Response

Sometimes we want to display the response progressively and also store the complete response in a variable.

Example:

```python
from ollama import chat

stream = chat(
    model="llama3.2",
    messages=[
        {
            "role": "user",
            "content": "Explain Python functions."
        }
    ],
    stream=True
)

full_response = ""

print("AI: ", end="", flush=True)

for chunk in stream:
    content = chunk.message.content

    if content:
        print(content, end="", flush=True)

        full_response += content

print("\n\nResponse completed!")

print("\nStored response:")
print(full_response)
```

### Explanation

```python
full_response = ""
```

Creates an empty string.

```python
full_response += content
```

Adds every new chunk to the existing string.

At the end, `full_response` contains the complete assistant response.

This is useful when building chatbots because we may need to store the complete response in conversation history.

## 9. Normal Response vs Streaming Response

| Normal Response | Streaming Response |
|---|---|
| Returns complete response | Returns partial chunks |
| Waits until generation finishes | Displays text progressively |
| Uses `response.message.content` | Uses `chunk.message.content` |
| Default SDK behavior | Requires `stream=True` |

**Important:** Streaming does not necessarily make the model generate faster. It improves perceived responsiveness because users can see text while generation continues.

## 10. Common Mistakes

| Mistake | Solution |
|---|---|
| Ollama connection error | Make sure Ollama is running. |
| Model not found | Check `ollama list`. |
| Missing Python package | Run `pip install ollama`. |
| Response appears all at once | Check `stream=True`. |
| Empty content problems | Check `if content:` before printing. |

## 11. Practical Exercises

### Exercise 1 – Basic Streaming

Create a file called `streaming_response.py`.

Ask Ollama:

```text
Explain Python variables.
```

Display the response progressively.

### Exercise 2 – Change the Prompt

Ask Ollama:

```text
Explain the difference between a list and a tuple.
```

Observe how the response appears.

### Exercise 3 – Store the Response

Create a variable:

```python
full_response = ""
```

Append every incoming chunk to this variable.

Display the complete response after generation finishes.

### Exercise 4 – Compare Both Modes

Run both programs:

- `normal_response.py`
- `streaming_response.py`

Observe the difference between their outputs.

## 12. Interview Questions and Answers

### Q1. What is streaming in LLM applications?

**Answer:** Streaming is a technique where an LLM response is received and displayed progressively instead of waiting for the entire response.

### Q2. How do you enable streaming in Ollama Python?

**Answer:** Set `stream=True` inside the Ollama `chat()` function.

### Q3. What is a chunk?

**Answer:** A chunk is a partial piece of the response received from the model.

### Q4. Why do we use `flush=True`?

**Answer:** It forces Python to display buffered output immediately.

### Q5. Why do we use `full_response += content`?

**Answer:** It combines all received chunks into one complete response string.

### Q6. Does streaming make the model generate faster?

**Answer:** Not necessarily. It improves perceived responsiveness by displaying text while generation is happening.

### Q7. What is the difference between normal and streaming responses?

**Answer:** Normal responses return the complete response after generation, while streaming responses return partial chunks progressively.

### Q8. Is streaming enabled by default in the Ollama Python SDK?

**Answer:** No. Streaming is disabled by default in the SDK. We enable it using `stream=True`.

## 13. Lesson Summary

In this lesson, we learned:

- What streaming is.
- Normal response vs streaming response.
- How streaming works in Ollama.
- How to enable streaming using `stream=True`.
- How to receive chunks using a for loop.
- How to extract text using `chunk.message.content`.
- How to display text immediately using `flush=True`.
- How to combine chunks into a complete response.
- How streaming improves user experience.

## 14. Official Documentation

- [Ollama Streaming Documentation](https://docs.ollama.com/capabilities/streaming)
- [Ollama Python Library](https://github.com/ollama/ollama-python)
- [Ollama API Documentation](https://docs.ollama.com/api)

---

**Next Lesson: Lesson 11 – Token Usage and Cost**

We will learn:

- What are tokens?
- How LLMs count tokens.
- Input tokens and output tokens.
- Token usage in Ollama.
- Understanding prompt and generation statistics.
- How to estimate API costs.
- Practical Python examples using Ollama.
