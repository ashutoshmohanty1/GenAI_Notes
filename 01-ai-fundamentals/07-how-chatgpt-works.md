# Module 1 – AI and Generative AI Fundamentals

# Lesson 7: How Does ChatGPT Work at a High Level?

## 1. What is ChatGPT?

ChatGPT is an AI assistant application that can understand user input and generate responses.

It can help with:

- Answering questions.
- Writing and explaining code.
- Summarizing documents.
- Translating languages.
- Analyzing information.
- Working with images and other supported inputs.
- Using tools to perform certain tasks.

### LLM vs ChatGPT

- LLM: The underlying language model that processes and generates language.
- ChatGPT: The application built around AI models, tools and other systems to provide an assistant experience.

Think of an LLM as an engine and ChatGPT as a complete application that uses that engine.

## 2. What Happens When You Send a Message?

Imagine you enter:

"Explain Python loops to a beginner with an example."

A simplified workflow:

1. User enters a prompt.
2. Application prepares the request and relevant conversation context.
3. Text is tokenized and converted into numerical representations.
4. The LLM processes the input.
5. The model generates output tokens.
6. The application prepares and delivers the response.
7. The user sees the answer.

This is a conceptual overview, not an exact description of every internal ChatGPT service or processing step.

## 3. Step 1 – User Sends a Prompt

A prompt is an instruction or input provided to an AI model.

Example:

```text
Explain Python loops with a simple example.
```

A prompt can contain:

- A question.
- An instruction.
- Context.
- A document.
- Other supported input, such as an image.

A useful prompt gives the model enough information to understand what the user wants.

## 4. Step 2 – Application Prepares Conversation Context

ChatGPT is a conversational application, so it may use more than just the latest message.

Example:

Message 1:

```text
I am learning Python.
```

Message 2:

```text
Explain loops.
```

The application can provide relevant earlier conversation context along with the latest question.

This helps the assistant understand that the user wants a beginner-friendly Python explanation.

Important:

The model does not automatically have unlimited access to every past conversation. The application determines what context is available in a particular request.

## 5. Step 3 – Tokenization and Numerical Representation

The input is prepared for the model.

Example:

```text
Explain Python loops.
```

An illustrative tokenizer output could be:

```text
["Explain", " Python", " loops", "."]
```

Each token is represented using a token ID.

The model then uses numerical embeddings so its neural network can process the input.

Remember:

- Tokenization converts text into tokens.
- Token IDs represent those tokens as numbers.
- Embeddings represent tokens as numerical vectors.

These are related steps, but they are not the same thing.

## 6. Step 4 – The LLM Processes Your Input

Many modern LLMs use the Transformer architecture.

At a high level:

1. The model processes numerical representations of tokens.
2. Attention helps it use relationships between tokens.
3. Neural network layers transform the representations.
4. The model produces scores for possible next tokens.

A decoding strategy selects a token, and the model repeats the process to generate the rest of the response.

## 7. Step 5 – ChatGPT May Use Tools

ChatGPT is not limited to generating text from an LLM.

Depending on the request and available capabilities, the application may use tools.

Examples:

| Tool or Capability | Purpose                               |
| ------------------ | ------------------------------------- |
| Web search         | Find current information online       |
| Python execution   | Perform calculations and analyze data |
| File processing    | Read and analyze documents            |
| Image generation   | Create images                         |
| Connected apps     | Work with supported external services |

Example:

A user asks:

```text
What is the latest Python version?
```

If web search is available and selected, ChatGPT can search for recent information and use the results to prepare an answer.

Important:

A basic LLM does not automatically browse the internet or execute Python code. These are additional application capabilities.

## 8. Step 6 – Answer Generation and Streaming

Once the model generates its response, the application delivers it to the chat interface.

The response may appear gradually rather than all at once.

This is called **streaming**.

Streaming allows an application to display generated output as it becomes available.

## 9. How Does ChatGPT Remember the Conversation?

Consider this example:

Message 1:

```text
My name is Alex.
```

Message 2:

```text
What is my name?
```

The assistant may answer:

```text
Your name is Alex.
```

The application can include relevant earlier conversation messages in the model's current context.

Important concepts:

| Concept              | Meaning                                                            |
| -------------------- | ------------------------------------------------------------------ |
| Context              | Information provided to the model for the current request          |
| Conversation history | Earlier messages in a conversation                                 |
| Memory               | Information an application may retain and use across conversations |

These concepts are different.

A model's context window has a limit. Long conversations may require the application to select, summarize or otherwise manage earlier information.

A model does not necessarily update its trained parameters every time a message is sent.

## 10. Does ChatGPT Train Itself Every Time You Ask a Question?

No.

When a user asks a question, the model normally performs inference using its existing learned parameters.

It does not automatically retrain itself after every message.

| Training                    | Normal ChatGPT Conversation         |
| --------------------------- | ----------------------------------- |
| Learns from training data   | Uses an already-trained model       |
| Updates model parameters    | Normally does not update parameters |
| Requires a training process | Performs inference                  |
| Usually resource-intensive  | Happens during normal usage         |

Some AI systems can be updated or fine-tuned through separate training processes. That is different from an ordinary conversation.

## 11. How Does ChatGPT Relate to RAG?

RAG stands for Retrieval-Augmented Generation.

Imagine building a company chatbot with private documents containing:

- Employee policies.
- Leave rules.
- Salary policies.
- Project documentation.

A general LLM may not know the company's private information.

A RAG-based application can provide the missing information.

Simplified workflow:

1. User asks a question.
2. Application searches relevant documents.
3. Retriever finds useful information.
4. Retrieved content is added to the LLM's context.
5. LLM generates an answer using the question and retrieved information.

Example:

```text
User:
How many annual leave days do employees get?

Retriever:
Finds the annual leave policy document.

LLM:
Uses the retrieved policy information.

Answer:
According to the provided company policy, ...
```

Important:

ChatGPT is an AI application. RAG is an architecture developers can use to build applications that provide LLMs with relevant external information.

## 12. Complete Architecture – ChatGPT at a High Level

![How chatgpt really work](./images/how-chatgpt-work.jpg)

| Component         | Responsibility                              |
| ----------------- | ------------------------------------------- |
| User interface    | Accepts the user's message                  |
| Application layer | Manages requests and conversation context   |
| Tokenizer         | Converts text into tokens                   |
| LLM               | Processes input and generates output        |
| Tools             | Provide additional capabilities when needed |
| Response layer    | Delivers the answer to the user             |

This is a simplified developer-oriented architecture. Production systems have additional infrastructure, safety and orchestration components.

## 13. Important Concepts to Remember

| Concept      | Meaning                                           |
| ------------ | ------------------------------------------------- |
| ChatGPT      | AI assistant application                          |
| LLM          | Language-processing and generation model          |
| Prompt       | User instruction or input                         |
| Tokenization | Splitting text into tokens                        |
| Embedding    | Numerical representation                          |
| Transformer  | Neural network architecture                       |
| Inference    | Generating output with a trained model            |
| Context      | Information available to the model                |
| Tool calling | Using external capabilities                       |
| RAG          | Retrieving information and supplying it to an LLM |

## 14. Important Interview Questions and Answers

### Q1. What is ChatGPT?

ChatGPT is an AI assistant application that uses AI models and additional capabilities to understand user requests and generate responses.

### Q2. What is the difference between ChatGPT and an LLM?

An LLM is a language model. ChatGPT is an application that uses AI models and can include tools, conversation management and other features.

### Q3. What happens when a user sends a message to ChatGPT?

The application prepares the request and relevant context, the model processes the input and generates output tokens, and the application delivers the response.

### Q4. What is conversation context?

Conversation context is the information supplied to a model for generating a response. It can include relevant earlier messages and instructions.

### Q5. Does ChatGPT train itself after every question?

No. Normal conversations generally use inference with an already-trained model. Model training and fine-tuning are separate processes.

### Q6. What is streaming in an LLM application?

Streaming means delivering generated output progressively instead of waiting for the complete response.

### Q7. Can an LLM access the internet automatically?

No. Internet access requires an additional browsing or search capability provided by the application.

### Q8. What is tool calling?

Tool calling allows an AI application to use external functions or services, such as searching the web, executing code or accessing connected applications.

### Q9. How does RAG improve an LLM application?

RAG retrieves relevant external information and supplies it to an LLM as context, helping it answer questions using information that may not be present in its training data.

### Q10. What is the difference between memory and context?

Context is information available to the model for a particular request. Memory is information an application may retain and reuse across conversations.

## 15. Lesson 7 Summary

- ChatGPT is an AI assistant application.
- An LLM is a language model used by an AI application.
- The application prepares prompts and relevant conversation context.
- Text is tokenized and represented numerically.
- The LLM processes input and generates output tokens.
- ChatGPT may use tools such as web search and Python execution.
- Streaming displays generated output progressively.
- Context, conversation history and memory are different concepts.
- Normal conversations generally use inference, not model retraining.
- RAG provides external information to an LLM as context.

## 16. Learning Checklist

- [x] Understand what ChatGPT is.
- [x] Understand the difference between ChatGPT and an LLM.
- [x] Understand what happens when a message is sent.
- [x] Understand conversation context.
- [x] Understand tokenization and embeddings in the workflow.
- [x] Understand the role of the LLM.
- [x] Understand tool usage.
- [x] Understand streaming.
- [x] Understand context vs memory.
- [x] Understand training vs inference.
- [x] Understand how ChatGPT relates to RAG.
- [x] Complete the Lesson 7 quiz.

