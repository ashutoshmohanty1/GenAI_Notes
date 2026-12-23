# Module 3 – Working with LLM APIs

# Lesson 2 – What is an LLM API?

## 1. Introduction

Before understanding an LLM API, we need to understand two important concepts:

1. What is an LLM?
2. What is an API?

In Lesson 1, we learned that an API allows two different software applications to communicate with each other.

Now let's understand LLM.

## 2. What is an LLM?

LLM stands for **Large Language Model**.

An LLM is a type of Artificial Intelligence model designed to understand and generate human-like language.

In simple English:

An LLM is an AI model that can process text, understand questions, and generate meaningful responses.

### Examples of tasks performed by LLMs

- Answering questions.
- Writing articles.
- Explaining programming concepts.
- Generating code.
- Summarizing documents.
- Translating languages.
- Building AI chatbots.

### Popular LLM model families

| Company | Model family |
|---|---|
| OpenAI | GPT |
| Google | Gemini |
| Anthropic | Claude |
| Meta | Llama |

**Important:** ChatGPT is an AI application, whereas GPT is a family of AI models developed by OpenAI.

---

## 3. What is an LLM API?

LLM API stands for Large Language Model Application Programming Interface.

An LLM API allows software applications to communicate with Large Language Models.

In simple English:

An LLM API allows a Python application to send questions or instructions to an AI model and receive AI-generated responses.

### Example

Imagine building an AI chatbot using Python.

A user enters:

```text
What is Python?
```

Your Python application sends this question to an LLM API.

The AI model processes the question and generates an answer.

The API returns the generated answer to your Python application.

Your application displays the answer to the user.

### Basic workflow

```text
User
  |
  | Enters a question
  v
Python Application
  |
  | Sends API Request
  v
LLM API
  |
  | Sends input to AI Model
  v
AI Model
  |
  | Generates Answer
  v
LLM API
  |
  | Returns API Response
  v
Python Application
  |
  v
User receives answer
```

---

## 4. Difference Between a Normal API and an LLM API

This is an important concept.

| Normal API | LLM API |
|---|---|
| Provides access to defined services or operations | Provides access to AI model capabilities |
| Often returns structured or predefined data | Can generate new responses based on input |
| Usually follows defined business logic | Uses an AI model to process input |
| Example: Weather API | Example: OpenAI API |

### Example 1: Normal API

Suppose we request weather information.

Request:

```text
Get weather information for Bhubaneswar.
```

Illustrative response:

```json
{
    "city": "Bhubaneswar",
    "temperature": 28,
    "condition": "Cloudy"
}
```

The API returns information from its weather service.

### Example 2: LLM API

Suppose we send this question:

```text
Explain Python in simple English.
```

The model can generate a response:

```text
Python is a popular programming language.

It is used for:

1. Web development
2. Artificial Intelligence
3. Data Science
4. Automation
```

The important difference is that an LLM can generate new responses based on the input and context.

---

## 5. How Does an LLM API Work?

Let's understand the process step by step.

### Step 1: User enters a prompt

A prompt is the text or instruction given to an AI model.

Example:

```text
Explain Artificial Intelligence in simple English.
```

### Step 2: Python prepares the request

The Python application prepares the information required by the API.

This may include:

- Model name.
- User prompt.
- Instructions.
- Generation parameters.

### Step 3: API receives the request

The LLM API receives the request and validates it.

It may check:

- Whether the API key is valid.
- Whether the request is correctly formatted.
- Whether the requested model is available.
- Whether required parameters are present.

### Step 4: AI model processes the input

The selected AI model processes the input and generates a response.

### Step 5: API returns the response

The API sends the generated response back to the Python application.

### Step 6: Python displays the response

The Python application extracts the answer and displays it to the user.

**Important:** This is a simplified workflow. The exact internal architecture depends on the LLM provider.

---

## 6. What is a Prompt?

A prompt is an input or instruction provided to an AI model.

Think of it as asking a question to another person.

### Example 1: Simple prompt

```text
What is Python?
```

### Example 2: Detailed prompt

```text
Explain Python programming in simple English.

Include:

1. Definition
2. Five important features
3. Three real-world applications
```

Both are prompts, but the second provides more specific instructions.

### Why are prompts important?

The quality and clarity of the instructions can affect the quality of the model's response.

A clear prompt generally helps the model understand what you want.

We will study prompts in detail in Lesson 6.

---

## 7. What is an LLM Provider?

An LLM provider is a company or organization that develops or offers access to AI models.

Examples:

### 1. OpenAI

Provides GPT models and API access.

Website: https://openai.com/

Developer platform: https://platform.openai.com/

### 2. Google

Provides Gemini models.

Website: https://gemini.google.com/

### 3. Anthropic

Provides Claude models.

Website: https://www.anthropic.com/

### 4. Meta

Provides the Llama model family.

Website: https://www.llama.com/

Different providers offer different models, capabilities, pricing structures and APIs.

For this module, we will use the OpenAI API.

---

## 8. What is an API Key?

An API key is a secret credential used to authenticate an application when accessing an API.

For example:

When your Python application wants to use an OpenAI model, the API provider needs to identify and authorize your application.

An API key is one common way to perform this authentication.

### Basic workflow

```text
Python Application
        |
        | API Request + API Key
        v
      LLM API
        |
        | Authentication Check
        v
      AI Model
```

### Important security rules

1. Never share your API key publicly.
2. Never upload your API key to GitHub.
3. Never expose your secret key in frontend code.
4. Avoid hardcoding secret keys in publicly shared source code.
5. Store secret credentials using environment variables or an appropriate secrets manager.

We will study API keys and authentication in Lesson 3.

---

## 9. Difference Between ChatGPT and OpenAI API

Many beginners think ChatGPT and the OpenAI API are the same.

They are related but serve different purposes.

| ChatGPT | OpenAI API |
|---|---|
| An AI application | A developer interface |
| Used directly by people | Used by software applications |
| Provides a ready-to-use chat experience | Allows developers to build their own AI features |
| User interacts through an interface | Code sends requests to models |

### Example

When you open ChatGPT and ask:

```text
Explain Python.
```

You are using the ChatGPT application.

When you write Python code that sends the same question to an OpenAI model through the API, you are using the OpenAI API.

The API allows developers to integrate AI capabilities into their own applications.

---

## 10. Why Do Developers Use LLM APIs?

### 1. AI Chatbots

Developers can create AI-powered chat applications.

### 2. Text Generation

Generate emails, articles, reports and other content.

### 3. Code Assistance

Build applications that explain code, generate code and help developers debug.

### 4. Document Summarization

Convert lengthy documents into shorter summaries.

### 5. Question Answering

Build systems that answer user questions.

### 6. RAG Applications

RAG stands for Retrieval-Augmented Generation.

It combines information retrieval with an LLM to generate answers using relevant external information.

---

## 11. Important Technical Terminology

| Term | Meaning |
|---|---|
| LLM | Large Language Model |
| LLM API | Interface to communicate with an LLM |
| Prompt | Input or instruction provided to a model |
| Model | AI system that processes input and generates output |
| Provider | Organization offering access to AI models |
| API Key | Credential used for authentication |
| Token | Unit of text processed by a language model |
| SDK | Software Development Kit |
| JSON | Data format commonly used in API communication |
| REST API | API architectural style commonly using HTTP |

These concepts will become clearer throughout Module 3.

---

## 12. Using Python with an LLM API

Eventually, we will write Python code to communicate with an AI model.

Here is an introductory example using the OpenAI Python SDK:

```python
from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    model="YOUR_MODEL_NAME",
    input="Explain Python in simple English."
)

print(response.output_text)
```

### Understanding the code

**Line 1:**

```python
from openai import OpenAI
```

Imports the OpenAI client from the Python SDK.

**Line 2:**

```python
client = OpenAI()
```

Creates an API client.

The SDK can automatically obtain the API key from an environment variable.

**Line 3:**

```python
response = client.responses.create(
```

Starts a request to the OpenAI Responses API.

**Line 4:**

```python
model="YOUR_MODEL_NAME"
```

Specifies the AI model we want to use.

**Line 5:**

```python
input="Explain Python in simple English."
```

Sends the prompt to the AI model.

**Line 6:**

```python
print(response.output_text)
```

Displays the generated text.

Note: `YOUR_MODEL_NAME` is a placeholder. We will choose an available model when setting up the project.

We will implement this properly in Lessons 5 and 6.

---

## 13. Common Mistakes Beginners Make

### Mistake 1: Thinking ChatGPT and OpenAI API are the same.

They are related but serve different purposes.

### Mistake 2: Thinking an API is the AI model.

An API is the communication interface. An LLM is the model that processes inputs and generates responses.

### Mistake 3: Thinking you must train an LLM to use its API.

You can use an existing hosted model through its API without training it yourself.

### Mistake 4: Sharing API keys.

API keys are secret credentials and should be protected.

### Mistake 5: Expecting every LLM to generate identical responses.

Different models can have different capabilities, behaviors and outputs.

---

# 14. Interview Questions and Answers

### Q1. What is an LLM?

**Answer:**

LLM stands for Large Language Model.

It is an AI model designed to process and generate human-like language.

### Q2. What is an LLM API?

**Answer:**

An LLM API is an interface that allows software applications to communicate with Large Language Models.

Applications can send prompts to models and receive generated responses.

### Q3. What is the difference between an API and an LLM API?

**Answer:**

A normal API provides access to defined services or operations.

An LLM API provides access to AI model capabilities, allowing applications to generate responses based on input.

### Q4. What is a prompt?

**Answer:**

A prompt is an input or instruction given to an AI model.

It tells the model what task we want it to perform.

### Q5. What is an LLM provider?

**Answer:**

An LLM provider is an organization that develops or offers access to Large Language Models.

Examples include OpenAI, Google and Anthropic.

### Q6. What is the difference between ChatGPT and OpenAI API?

**Answer:**

ChatGPT is a ready-to-use AI application for people.

The OpenAI API is a developer interface that allows applications to integrate AI model capabilities.

### Q7. Can Python communicate with an LLM?

**Answer:**

Yes. Python can communicate with an LLM using an API.

Developers can use the OpenAI Python SDK or HTTP libraries to send requests and receive model responses.

### Q8. Do we need to train an LLM before using an LLM API?

**Answer:**

No. We can use an existing hosted LLM through its API without training the model ourselves.

### Q9. Why is an API key required?

**Answer:**

An API key is commonly used to authenticate an application and authorize access to an API.

It also helps providers associate API usage with the relevant account or project.

### Q10. What is an SDK?

**Answer:**

SDK stands for Software Development Kit.

It is a collection of tools and libraries that helps developers integrate services into applications.

For example, the OpenAI Python SDK makes it easier to communicate with OpenAI APIs using Python.

### Q11. What is the purpose of an LLM API in an AI chatbot?

**Answer:**

An LLM API allows an AI chatbot to send user questions to an AI model and receive generated answers.

The chatbot can then display those answers to users.

### Q12. What is RAG?

**Answer:**

RAG stands for Retrieval-Augmented Generation.

It is an approach that retrieves relevant external information and provides it to an LLM to help generate context-aware responses.

### Q13. What is the difference between an LLM and an LLM API?

**Answer:**

An LLM is the AI model itself.

An LLM API is the interface that allows applications to communicate with that model.

---

# 15. Practical Exercises

Try answering these questions in your own words.

1. What does LLM stand for?
2. What is an LLM API?
3. Explain the difference between a normal API and an LLM API.
4. What is a prompt?
5. What is an LLM provider?
6. What is the difference between ChatGPT and the OpenAI API?
7. Why do Python developers use LLM APIs?
8. What is the purpose of an API key?

### Practical Thinking Task

Imagine you are building a Python AI chatbot.

A user enters:

```text
Explain machine learning in simple English.
```

Explain:

1. What will the Python application do?
2. What information will it send to the LLM API?
3. What will the AI model do?
4. What will the API return?
5. How will the Python application display the answer?

---

# 16. Lesson Summary

In this lesson, we learned:

- What an LLM is.
- What an LLM API is.
- Difference between normal APIs and LLM APIs.
- How an LLM API works.
- What a prompt is.
- What an LLM provider is.
- What an API key is.
- Difference between ChatGPT and OpenAI API.
- Why developers use LLM APIs.
- How Python communicates with an LLM.
- Introduction to SDKs and RAG.

### Final Definition

An LLM API is an application programming interface that allows software applications to communicate with Large Language Models by sending inputs or prompts and receiving AI-generated responses.

---

# 17. Next Lesson

## Lesson 3 – API Keys and Authentication

In the next lesson, we will learn:

1. What is an API key?
2. Why do APIs need authentication?
3. How API key authentication works.
4. What is a secret key?
5. How to generate an OpenAI API key.
6. What are environment variables?
7. How to store API keys securely in Python.
8. What is a `.env` file?
9. How to use the `python-dotenv` package.
10. Common API key security mistakes.
11. Interview questions and answers.

**Module 3 Goal:** Build a working Python chatbot connected to an actual LLM.