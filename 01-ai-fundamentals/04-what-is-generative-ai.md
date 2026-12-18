# Module 1 – AI and Generative AI Fundamentals

# Lesson 4: What is Generative AI?

## 1. What is Generative AI?

Generative AI is a type of Artificial Intelligence that learns patterns and structures from existing data and uses what it has learned to generate new content.

It can generate:

- Text
- Images
- Audio
- Video
- Computer code

In simple words:

Generative AI is AI that can create new content based on instructions or input from a user.

## 2. Traditional AI vs Generative AI

### Traditional AI

Traditional AI systems often analyze data, classify information or make predictions.

Examples:

- Spam detection
- Fraud detection
- House price prediction
- Object recognition

### Generative AI

Generative AI creates new content.

Examples:

- Writing emails
- Generating images
- Creating code
- Summarizing documents
- Generating audio and video

| Traditional AI               | Generative AI          |
| ---------------------------- | ---------------------- |
| Often predicts or classifies | Generates new content  |
| Detects spam                 | Writes emails          |
| Predicts house prices        | Generates explanations |
| Identifies objects           | Creates images         |

This is a simplified comparison. Traditional AI can do more than classification, and generative models can also perform analysis.

## 3. How Does Generative AI Work?

A simplified process:

1. User provides a prompt.
2. Input is processed.
3. Text is converted into tokens.
4. The generative model processes the input and context.
5. The model generates output tokens.
6. The tokens are converted into the final response.

Real-world systems may include additional components such as safety checks, tools and retrieval systems.

## 4. How is Generative AI Trained?

A simplified training process:

1. Collect training data.
2. Prepare and clean the data.
3. Tokenize the data.
4. Train the model using examples.
5. Calculate prediction errors.
6. Update model parameters.
7. Evaluate and refine the model.

Many modern language models use next-token prediction as an important training objective.

Example:

Input: "The sun rises in the \_\_\_\_"

The model learns to predict a likely continuation, such as "east".

The model uses learned patterns and context to generate sequences of tokens.

## 5. What is a Token?

A token is a unit of text processed by a language model.

A token may represent:

- A complete word.
- Part of a word.
- Punctuation.
- A number or other text fragment.

Why tokens matter:

- LLMs process text as tokens.
- Models have context limits measured in tokens.
- API usage and pricing often depend on token counts.
- Longer prompts generally consume more tokens.

Actual tokenization depends on the model's tokenizer.

## 6. Types of Generative AI

### A. Text Generation

Creates emails, articles, stories, summaries and explanations.

Example: ChatGPT.

### B. Image Generation

Creates images using text or other inputs.

Example: OpenAI image generation.

### C. Audio Generation

Creates speech, sound effects and music.

Example: Text-to-speech systems.

### D. Video Generation

Creates videos from text, images or other inputs.

Example: Sora.

### E. Code Generation

Creates code and helps developers explain and debug programs.

Example: AI coding assistants.

## 7. What is an LLM?

LLM stands for Large Language Model.

An LLM is an AI model trained to process and generate human language.

Examples:

- ChatGPT
- Claude
- Gemini
- Llama

An LLM is one kind of Generative AI model.

Generative AI is the broader category, while LLMs focus primarily on language.

## 8. What is a Prompt?

A prompt is an instruction or input provided to an AI model.

Example:

"Explain Python loops to a beginner with examples."

A useful prompt generally contains:

1. Role – Who should the AI act as?
2. Task – What should it do?
3. Context – What background information should it know?
4. Format – How should the answer be structured?
5. Constraints – What should it include or avoid?

## 9. What is Prompt Engineering?

Prompt Engineering is the practice of designing effective instructions to help an AI model generate useful outputs.

A good prompt should be clear, specific and provide enough context.

## 10. Limitations of Generative AI

### A. Hallucination

AI may generate information that sounds correct but is actually false.

### B. Outdated or Incomplete Knowledge

A model may not know recent information without access to updated sources or tools.

### C. Bias

A model can reproduce biases present in its training data.

### D. Privacy and Security

Sensitive data must be handled responsibly.

### E. Accuracy

Generated content should be checked before important use.

### F. Cost and Performance

Large models can require substantial computing resources.

## 11. What is RAG?

RAG stands for Retrieval-Augmented Generation.

RAG combines information retrieval with a generative model.

Simplified workflow:

1. User asks a question.
2. A retriever searches relevant documents.
3. Relevant information is retrieved.
4. The retrieved information is supplied to an LLM as context.
5. The LLM generates an answer using the question and context.

RAG is an application architecture, not a type of Deep Learning.

RAG can help ground answers in external information, but it does not guarantee correctness.

## 12. Applications of Generative AI

| Industry             | Application                      |
| -------------------- | -------------------------------- |
| Software Development | Generate and explain code        |
| Education            | Personalized learning            |
| Healthcare           | Documentation assistance         |
| Banking              | Reports and customer support     |
| E-commerce           | Product descriptions             |
| Business             | Summaries and emails             |
| Media                | Generate images, audio and video |

## 13. Important Interview Questions and Answers

### Q1. What is Generative AI?

Generative AI is a type of AI that learns patterns from data and generates new content such as text, images, audio, video and code.

### Q2. What is the difference between Traditional AI and Generative AI?

Traditional AI often analyzes data and makes predictions or classifications. Generative AI creates new content based on learned patterns and input.

### Q3. What is an LLM?

LLM stands for Large Language Model. It is a model trained to process and generate human language.

### Q4. What is a prompt?

A prompt is an instruction or input given to an AI model.

### Q5. What is a token?

A token is a unit of text processed by a language model. It can be a word, part of a word or punctuation.

### Q6. What is next-token prediction?

Next-token prediction is the process of estimating the next likely token based on previous tokens and context.

### Q7. What is hallucination in Generative AI?

Hallucination occurs when an AI model generates incorrect or unsupported information that may sound convincing.

### Q8. What is Prompt Engineering?

Prompt Engineering is the practice of designing clear and effective prompts to get useful results from AI models.

### Q9. What is RAG?

RAG stands for Retrieval-Augmented Generation. It retrieves relevant external information and supplies it to an LLM as context to generate an answer.

### Q10. Is every Generative AI model an LLM?

No. Generative AI includes text, image, audio, video and other generative models. LLMs are specifically focused on language.

## 14. Lesson 4 Summary

- Generative AI creates new content.
- It can generate text, images, audio, video and code.
- LLM stands for Large Language Model.
- A prompt is an instruction provided to an AI model.
- A token is a unit of text processed by a model.
- Many modern LLMs use next-token prediction.
- Prompt Engineering helps create better instructions.
- Hallucination is a major limitation of Generative AI.
- RAG retrieves external information and supplies it to an LLM as context.

## 15. Learning Checklist

- [x] Understand Generative AI.
- [x] Understand Traditional AI vs Generative AI.
- [x] Understand the basic generation process.
- [x] Understand model training.
- [x] Understand tokens.
- [x] Understand different types of Generative AI.
- [x] Understand LLMs.
- [x] Understand prompts and Prompt Engineering.
- [x] Understand hallucinations and limitations.
- [x] Understand the purpose of RAG.
- [x] Complete the Lesson 4 quiz.
----------------------