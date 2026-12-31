# Lesson 13 – Building Your First AI Chatbot with Python and Ollama

## Module 3 – Working with LLM APIs

---

# 1. Learning Objectives

By the end of this lesson, you will understand:

- What an AI chatbot is.
- How chatbot architecture works.
- How Python connects to Ollama.
- How to send messages to an LLM.
- How to use system, user and assistant roles.
- How to maintain conversation history.
- How to implement streaming responses.
- How to handle errors.
- How to implement a chatbot exit command.
- How to build a complete terminal-based AI chatbot.

**Final Goal:** Build a working AI chatbot using Python and Ollama.

---

# 2. What Is an AI Chatbot?

An AI chatbot is an application that communicates with users through natural language.

Users send messages, and the AI generates responses.

Examples:

- ChatGPT
- Customer support chatbots.
- Personal AI assistants.
- Coding assistants.
- Educational AI tutors.

In this project, we will create our own chatbot using Python and Ollama.

---

# 3. Chatbot Architecture

Understanding architecture is important before writing code.

Our chatbot will have these components:

1. User – Enters messages.
2. Python application – Handles user input and conversation history.
3. Ollama – Provides access to the local model.
4. LLM model – Generates AI responses.
5. Python application – Displays the generated response.

### Architecture Flow

```text
        USER
          |
          v
    Python Chatbot
          |
          v
   Conversation History
          |
          v
       Ollama
          |
          v
      LLM Model
          |
          v
   Generated Response
          |
          v
   Python Chatbot
          |
          v
        USER
```

**Important:** Python manages the conversation, while Ollama runs the model and generates responses.

---

# 4. Project Requirements

We will use:

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Ollama | Runs the local AI model |
| Llama 3.2 | Language model |
| Ollama Python SDK | Connects Python to Ollama |
| VS Code | Code editor |

### Install Ollama Python SDK

```bash
pip install ollama
```

### Check Available Models

```powershell
ollama list
```

### Download a Model

```powershell
ollama pull llama3.2
```

---

# 5. Step 1 – Import Ollama

Open `chatbot.py`.

First, import the required library.

```python
from ollama import chat, ResponseError
```

### Explanation

**chat**

Used to send messages to an Ollama model and receive responses.

**ResponseError**

Used to handle errors returned by the Ollama server.

---

# 6. Step 2 – Configure the Model

Create a variable to store the model name.

```python
MODEL = "llama3.2"
```

### Explanation

The model variable tells Ollama which model should generate responses.

You can use another model if it is downloaded on your computer.

Example:

```python
MODEL = "mistral"
```

Use the exact model name shown by:

```powershell
ollama list
```

---

# 7. Step 3 – Create Conversation History

A chatbot needs to remember previous messages during a conversation.

For this, we use a Python list.

```python
messages = []
```

This list stores conversation messages.

### Why Is Conversation History Important?

Imagine this conversation:

```text
User: My name is Alex.

AI: Nice to meet you, Alex!

User: What is my name?

AI: Your name is Alex.
```

The AI can answer the last question because the previous messages are included in the next request.

Without conversation history, the model might not know what the user said earlier.

---

# 8. Step 4 – Understand Message Roles

We learned about message roles in Lesson 8.

There are three important roles.

### A. System Message

Defines the AI assistant's behavior and instructions.

Example:

```python
{
    "role": "system",
    "content": "You are a helpful AI assistant."
}
```

### B. User Message

Contains the message entered by the user.

Example:

```python
{
    "role": "user",
    "content": "Explain Python."
}
```

### C. Assistant Message

Contains the AI-generated response.

Example:

```python
{
    "role": "assistant",
    "content": "Python is a programming language."
}
```

### Complete Example

```python
messages = [
    {
        "role": "system",
        "content": "You are a helpful AI assistant."
    },
    {
        "role": "user",
        "content": "Explain Python."
    },
    {
        "role": "assistant",
        "content": "Python is a programming language."
    }
]
```

This structure represents a conversation.

---

# 9. Step 5 – Add the System Message

We want our chatbot to behave like a helpful assistant.

Add:

```python
SYSTEM_PROMPT = """
You are a helpful AI assistant.
Explain everything in simple English.
Be friendly and provide clear answers.
"""
```

Then initialize conversation history:

```python
messages = [
    {
        "role": "system",
        "content": SYSTEM_PROMPT
    }
]
```

Now the system instruction is included in every conversation request.

---

# 10. Step 6 – Get User Input

We need a way for users to send messages.

Python provides the `input()` function.

Example:

```python
user_input = input("You: ")
```

When the program executes, it waits for the user to type something.

Example:

```text
You: Explain Python
```

Store the message in conversation history:

```python
messages.append(
    {
        "role": "user",
        "content": user_input
    }
)
```

### Understanding append()

`append()` adds a new item to the end of a Python list.

Example:

```python
messages = []

messages.append("Hello")

messages.append("How are you?")

print(messages)
```

Output:

```text
['Hello', 'How are you?']
```

We use the same concept to store chatbot messages.

---

# 11. Step 7 – Connect Python with Ollama

Now we send the conversation to Ollama.

```python
response = chat(
    model=MODEL,
    messages=messages
)
```

### Explanation

**model=MODEL**

Specifies which model should generate the response.

**messages=messages**

Sends the conversation history to the model.

Ollama processes the messages and returns an AI response.

Get the response:

```python
ai_response = response.message.content
```

Display it:

```python
print("AI:", ai_response)
```

---

# 12. Step 8 – Store the Assistant Response

We also need to store the AI response in conversation history.

```python
messages.append(
    {
        "role": "assistant",
        "content": ai_response
    }
)
```

Why?

Because the next request needs both the previous user message and the assistant's response.

Without storing assistant messages, conversation history becomes incomplete.

---

# 13. Step 9 – Implement Streaming Responses

In Lesson 10, we learned about streaming.

Now we will use it in our chatbot.

Instead of waiting for the complete response, we display it progressively.

Example:

```python
stream = chat(
    model=MODEL,
    messages=messages,
    stream=True
)
```

Receive chunks:

```python
full_response = ""

for chunk in stream:

    content = chunk.message.content

    if content:

        print(content, end="", flush=True)

        full_response += content
```

### Explanation

**stream=True**

Enables streaming.

**for chunk in stream**

Processes incoming response chunks.

**chunk.message.content**

Extracts text from the current chunk.

**end=""**

Prevents a new line after every chunk.

**flush=True**

Displays the output immediately.

**full_response += content**

Combines all chunks into one complete response.

After generation finishes, save the complete assistant message:

```python
messages.append(
    {
        "role": "assistant",
        "content": full_response
    }
)
```

---

# 14. Step 10 – Implement Exit Command

Our chatbot should provide a way to exit.

We can use a `while` loop.

Example:

```python
while True:

    user_input = input("You: ")

    if user_input.lower() == "exit":

        print("AI: Goodbye!")

        break
```

### Explanation

**while True**

Runs the loop continuously.

**lower()**

Converts text to lowercase.

**break**

Stops the loop.

Now the user can exit by typing:

```text
exit
```

---

# 15. Step 11 – Add Error Handling

Real applications must handle errors.

For example:

- Ollama is not running.
- The model doesn't exist.
- The server returns an error.
- The streaming connection fails.

We can use Python's `try` and `except`.

Example:

```python
try:

    response = chat(
        model=MODEL,
        messages=messages
    )

except ResponseError as e:

    print("Ollama error:", e.error)

except ConnectionError:

    print("Could not connect to Ollama.")

except Exception as e:

    print("Unexpected error:", e)
```

### Explanation

**try**

Contains the code that might fail.

**except ResponseError**

Handles errors returned by Ollama.

**except ConnectionError**

Handles connection failures.

**except Exception**

Handles other unexpected exceptions.

Remember that specific exceptions should be handled before general exceptions.

---

# 16. Complete AI Chatbot Code

Now let's combine everything.

Create:

`chatbot.py`

```python
from ollama import chat, ResponseError

# -------------------------------
# 1. Model Configuration
# -------------------------------

MODEL = "llama3.2"

# -------------------------------
# 2. System Instructions
# -------------------------------

SYSTEM_PROMPT = """
You are a helpful AI assistant.
Explain everything in simple English.
Be friendly and provide clear answers.
"""

# -------------------------------
# 3. Conversation History
# -------------------------------

messages = [
    {
        "role": "system",
        "content": SYSTEM_PROMPT
    }
]

# -------------------------------
# 4. Chatbot Function
# -------------------------------

def start_chatbot():

    print("=" * 40)
    print("       MY FIRST AI CHATBOT")
    print("=" * 40)

    print("Type 'exit' to close the chatbot.\n")

    while True:

        try:

            # Get user input
            user_input = input("You: ").strip()

            # Check empty input
            if not user_input:

                print("Please enter a message.\n")
                continue

            # Exit command
            if user_input.lower() == "exit":

                print("\nAI: Goodbye! Have a nice day.")

                break

            # Store user message
            messages.append(
                {
                    "role": "user",
                    "content": user_input
                }
            )

            # Send request with streaming
            stream = chat(
                model=MODEL,
                messages=messages,
                stream=True
            )

            print("\nAI: ", end="", flush=True)

            full_response = ""

            # Receive response chunks
            for chunk in stream:

                content = chunk.message.content

                if content:

                    print(content, end="", flush=True)

                    full_response += content

            print("\n")

            # Store assistant response
            messages.append(
                {
                    "role": "assistant",
                    "content": full_response
                }
            )

        except ResponseError as e:

            print("\nOllama error:", e.error)

            # Remove unanswered user message
            if messages[-1]["role"] == "user":
                messages.pop()

        except ConnectionError:

            print("\nCould not connect to Ollama.")
            print("Make sure Ollama is running.\n")

            if messages[-1]["role"] == "user":
                messages.pop()

        except KeyboardInterrupt:

            print("\n\nChatbot stopped by user.")
            break

        except Exception as e:

            print("\nUnexpected error:", e)

            if messages[-1]["role"] == "user":
                messages.pop()


# -------------------------------
# 5. Run Chatbot
# -------------------------------

if __name__ == "__main__":

    start_chatbot()
```

---

# 17. How to Run the Project

### Step 1 – Start Ollama

Make sure Ollama is installed and running.

### Step 2 – Check Model

```powershell
ollama list
```

### Step 3 – Run Python File

Open your terminal inside the Lesson_13 folder.

```powershell
python chatbot.py
```

### Step 4 – Start Chatting

Example:

```text
========================================
       MY FIRST AI CHATBOT
========================================

Type 'exit' to close the chatbot.

You: Hi

AI: Hello! How can I help you today?

You: What is Python?

AI: Python is a popular programming language...

You: What are its uses?

AI: Python is used for web development,
automation, data science, AI and more.

You: exit

AI: Goodbye! Have a nice day.
```

The actual AI responses will vary.

---

# 18. Understanding the Complete Project

Let's understand the important concepts used in our project.

| Concept | Purpose |
|---|---|
| `MODEL` | Selects the Ollama model |
| `SYSTEM_PROMPT` | Defines assistant behavior |
| `messages` | Stores conversation history |
| `input()` | Accepts user messages |
| `append()` | Adds messages to history |
| `chat()` | Sends requests to Ollama |
| `stream=True` | Enables streaming |
| `for` loop | Processes response chunks |
| `try` | Executes potentially risky code |
| `except` | Handles errors |
| `while True` | Keeps chatbot running |
| `break` | Exits the chatbot |

---

# 19. Important Real-World Developer Concepts

### A. Conversation History Growth

Our chatbot keeps adding messages to the conversation history.

Over time, this list can become very large.

This increases input token usage and may eventually exceed the model's context window.

Production chatbots should implement conversation management, such as:

- Limiting conversation history.
- Removing older messages.
- Summarizing previous conversations.
- Managing context-window limits.

### B. Error Handling

We handle connection and Ollama response errors so the application can recover from common failures.

### C. Streaming

Streaming improves the user experience by showing generated text as it arrives.

### D. Local vs Hosted Models

Ollama can run models locally on your computer.

This means local inference generally does not involve per-token API billing, although your computer still uses hardware and electricity.

---

# 20. Practical Exercises

Try these exercises to improve your chatbot.

### Exercise 1 – Change the System Prompt

Change the system prompt to:

```python
SYSTEM_PROMPT = """
You are an expert Python teacher.
Explain every topic with simple examples.
"""
```

Test your chatbot.

### Exercise 2 – Add a New Exit Command

Allow users to exit using:

- exit
- quit
- bye

### Exercise 3 – Add a Welcome Message

Display a welcome message when the chatbot starts.

### Exercise 4 – Add Conversation Reset

Allow users to type:

```text
reset
```

Reset conversation history while preserving the system message.

Hint:

```python
messages = [
    {
        "role": "system",
        "content": SYSTEM_PROMPT
    }
]
```

### Exercise 5 – Change the Model

Try another downloaded Ollama model.

Compare its answers with your original model.

### Exercise 6 – Add Token Statistics

After the streaming response finishes, display:

- Input tokens.
- Output tokens.
- Total tokens.

Use the final streaming chunk to access the usage information.

---

# 21. Interview Questions and Answers

### Q1. What is an AI chatbot?

**Answer:** An AI chatbot is an application that communicates with users through natural language and generates responses using an AI model.

### Q2. What is Ollama?

**Answer:** Ollama is a tool that allows developers to run and interact with language models locally or through supported cloud models.

### Q3. Why do we use Python in this project?

**Answer:** Python handles user input, conversation history, API communication, response streaming and error handling.

### Q4. What is conversation history?

**Answer:** Conversation history is a collection of previous user and assistant messages that provides context for future responses.

### Q5. Why do we use system messages?

**Answer:** System messages define the assistant's behavior, instructions and response style.

### Q6. Why do we store assistant messages?

**Answer:** We store assistant messages so the model receives the complete conversation context in subsequent requests.

### Q7. What is streaming?

**Answer:** Streaming is a technique that allows an application to receive and display generated text progressively.

### Q8. Why do we use `while True`?

**Answer:** It continuously runs the chatbot until a condition, such as an exit command, stops the loop.

### Q9. Why do we use `try` and `except`?

**Answer:** They allow us to detect and handle exceptions without unexpectedly terminating the application.

### Q10. What is the purpose of `messages.append()`?

**Answer:** It adds a new message to the conversation history.

### Q11. What is the difference between a user message and an assistant message?

**Answer:** A user message contains the user's input, while an assistant message contains the AI-generated response.

### Q12. Why is conversation management important?

**Answer:** Conversation history can grow over time and consume tokens. Managing it helps applications stay within model context limits and control resource usage.

### Q13. What is the difference between a local LLM and a hosted LLM API?

**Answer:** A local LLM runs on local hardware, whereas a hosted LLM API processes requests on a provider's infrastructure.

### Q14. What happens if Ollama is not running?

**Answer:** The application may encounter a connection error. We should catch the error and show a helpful message.

### Q15. How can we improve our chatbot?

**Answer:** We can add conversation management, persistent storage, a graphical interface, authentication, logging, retry mechanisms and additional features.

---

# 22. Lesson Summary

In this lesson, we learned how to:

- Understand chatbot architecture.
- Install and configure Ollama.
- Connect Python with Ollama.
- Select an LLM model.
- Create conversation history.
- Use system, user and assistant roles.
- Accept user input.
- Send messages to an LLM.
- Receive AI responses.
- Implement streaming.
- Store assistant responses.
- Handle errors.
- Exit the chatbot safely.
- Build a complete terminal-based AI chatbot.

---

# 23. Official Documentation

1. [Ollama Official Website](https://ollama.com/)
2. [Ollama Python Library](https://github.com/ollama/ollama-python)
3. [Ollama API Documentation](https://docs.ollama.com/api)
4. [Ollama Streaming Documentation](https://docs.ollama.com/capabilities/streaming)

---

# 24. Module 3 – Completion

## Module 3: Working with LLM APIs

**Goal:** Connect Python applications to real Large Language Models.

### Completed Lessons

1. What is an API?
2. What is an LLM API?
3. API keys and authentication.
4. HTTP requests and responses.
5. Using Python with an LLM API.
6. Sending prompts to an LLM.
7. Understanding model responses.
8. System, user and assistant messages.
9. Temperature and other generation parameters.
10. Streaming responses.
11. Token usage and cost.
12. Error handling and retries.
13. Building your first AI chatbot.

### Final Project

**My First AI Chatbot – Python + Ollama**

### Final Learning Outcome

You can now build a basic Python application that communicates with a real language model, maintains conversation history and displays AI responses progressively.

---

**MODULE 3 STATUS: COMPLETED**

Congratulations on completing Module 3 – Working with LLM APIs!

Your next step is to improve this basic chatbot into a more advanced project with persistent chat history, a user interface, and additional AI capabilities.