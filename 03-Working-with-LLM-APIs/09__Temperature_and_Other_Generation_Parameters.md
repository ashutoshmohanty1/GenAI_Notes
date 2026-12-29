# Lesson 9 – Temperature and Other Generation Parameters

## Module 3 – Working with LLM APIs

---

## 1. Learning Objectives

By the end of this lesson, you will understand:

- What are Generation Parameters?
- What is Temperature?
- How Temperature affects AI responses.
- Difference between Low and High Temperature.
- How Temperature works internally.
- What is Top-p (Nucleus Sampling)?
- Difference between Temperature and Top-p.
- What is Max Completion Tokens?
- What is Frequency Penalty?
- What is Presence Penalty?
- What is Stop Sequence?
- What is Seed?
- How to use Generation Parameters with Python and Groq AI.
- How to control AI response randomness and output length.

---

## 2. What Are Generation Parameters?

Generation parameters are settings that control how an AI model generates its responses.

In simple English:

**Generation parameters tell the AI how to generate an answer.**

They help control:

- How predictable or varied an answer should be.
- How creative the response may be.
- How long the response can become.
- Which tokens the model considers.
- When the model should stop generating.

### Important Generation Parameters

| Parameter | Purpose |
|---|---|
| `temperature` | Controls randomness in generation |
| `top_p` | Controls token selection using cumulative probability |
| `max_completion_tokens` | Limits the maximum output token budget |
| `frequency_penalty` | Reduces repeated token usage |
| `presence_penalty` | Encourages introducing new topics |
| `stop` | Defines sequences that stop generation |
| `seed` | Helps make generation reproducible |

Not every model or API supports every parameter.

---

## 3. What Is Temperature?

Temperature is one of the most important generation parameters in LLM APIs.

It controls the randomness of the model's token selection.

In simple English:

**Temperature helps control how predictable or varied the AI's responses are.**

Temperature is generally a numeric value.

For many models and APIs, a common range is:

```text
0.0 to 2.0
```

However, supported ranges depend on the model and API.

### 3.1 Low Temperature

A low temperature generally makes responses more predictable and focused.

Example:

```python
temperature = 0.2
```

Example question:

```text
What is Python?
```

Possible response:

```text
Python is a high-level programming language
used for web development, automation,
data science, and artificial intelligence.
```

Low temperature is useful when you want:

- Straightforward answers.
- Consistent wording.
- Focused explanations.
- Predictable responses.

Applications:

- Question-answer systems.
- Technical documentation.
- Structured information extraction.
- Coding explanations.

**Note:** Low temperature does not guarantee factual accuracy.

### 3.2 High Temperature

A high temperature generally makes responses more varied and less predictable.

Example:

```python
temperature = 1.2
```

Example question:

```text
Write a creative story about a robot.
```

The AI might produce unusual ideas, unexpected situations, and more varied wording.

High temperature is useful for:

- Creative writing.
- Brainstorming.
- Story generation.
- Generating alternative ideas.
- Exploring different possibilities.

**Note:** Higher temperature does not necessarily mean better creativity or better answers.

### 3.3 Understanding Different Temperature Values

| Temperature | General behavior | Suitable for |
|---|---|---|
| 0.0 | Very predictable | Structured tasks |
| 0.2 | More focused | Technical answers |
| 0.5 | Balanced | General explanations |
| 0.8 | More varied | Creative writing |
| 1.0 | More random | Brainstorming |
| 1.5 | Highly varied | Experimental creativity |
| 2.0 | Very high randomness | Experimental generation |

These are illustrative starting points, not guaranteed behaviors.

### Important

Temperature does not directly control the intelligence of the model.

It changes the randomness of token selection.

---

## 4. How Does Temperature Actually Work?

An LLM does not usually generate an entire paragraph at once.

It generates text one token at a time.

A token can be:

- A complete word.
- Part of a word.
- A punctuation mark.
- A space or other text unit.

Imagine the AI is completing this sentence:

```text
The capital of India is ______
```

The model might assign probabilities to different next tokens.

Illustrative example:

| Possible token | Probability |
|---|---:|
| New Delhi | 85% |
| Mumbai | 8% |
| Kolkata | 4% |
| Chennai | 3% |

These numbers are just an educational example.

### What Happens with Low Temperature?

The model tends to favor the most likely tokens.

### What Happens with High Temperature?

The probability distribution becomes flatter, allowing less likely tokens to have a greater chance of being selected.

### Technical Understanding

Temperature is applied to model token scores (logits) before sampling.

Simplified formula:

\[
P_i = \frac{e^{z_i/T}}{\sum_j e^{z_j/T}}
\]

Where:

- `P_i` = Probability of selecting a token.
- `z_i` = Score assigned to that token.
- `T` = Temperature.

You do not need to memorize this formula. Understand that temperature changes the probability distribution used for selecting tokens.

---

## 5. What Is Top-p?

Top-p is also known as **Nucleus Sampling**.

In simple English:

Top-p controls how many possible next tokens the model considers, based on their combined probability.

Example:

```python
top_p = 0.9
```

This means the model considers a group of the most likely tokens whose cumulative probability reaches approximately 90%.

### Example

Imagine the model has these possible next tokens:

| Token | Probability |
|---|---:|
| Apple | 50% |
| Mango | 25% |
| Banana | 15% |
| Orange | 7% |
| Grapes | 3% |

If:

```python
top_p = 0.9
```

Cumulative probability:

- Apple = 50%
- Apple + Mango = 75%
- Apple + Mango + Banana = 90%

The candidate group contains:

- Apple
- Mango
- Banana

The remaining tokens are excluded from the sampling group.

### Common Top-p Values

| Top-p | General behavior |
|---:|---|
| 0.1 | Very restricted selection |
| 0.3 | Narrow selection |
| 0.5 | Moderate selection |
| 0.9 | Broad selection |
| 1.0 | All available probability mass |

### Temperature vs Top-p

| Temperature | Top-p |
|---|---|
| Controls randomness | Controls candidate token selection |
| Changes probability distribution | Limits cumulative probability mass |
| Higher values increase variation | Lower values restrict token choices |
| Example: 0.7 | Example: 0.9 |

**Professional tip:** Experiment with either Temperature or Top-p first rather than changing both simultaneously.

---

## 6. What Is Max Completion Tokens?

Imagine you ask an AI:

```text
Explain Python in detail.
```

The AI might generate a very long answer.

But what if your application only needs a short answer?

This is where `max_completion_tokens` helps.

It specifies the maximum number of tokens that can be generated in a chat completion.

Example:

```python
max_completion_tokens = 100
```

### Example Comparison

| Setting | Effect |
|---|---|
| 50 | Small output budget |
| 100 | Moderate output budget |
| 500 | Larger output budget |
| 1000 | Larger output budget |

Remember:

- A token is not necessarily one word.
- The output may end before reaching the limit.
- Reaching the limit can result in an incomplete answer.
- The input and output must also fit the model's context constraints.

### When Should We Use It?

- Chatbots with short answers.
- Summarization applications.
- Cost and usage management.
- Applications with output-size restrictions.

---

## 7. What Are Frequency Penalty and Presence Penalty?

These parameters influence repeated words and topics.

### 7.1 Frequency Penalty

Frequency penalty reduces the likelihood of generating tokens that have already appeared frequently in the generated text.

Example:

```python
frequency_penalty = 0.5
```

A positive frequency penalty generally discourages repetition.

### 7.2 Presence Penalty

Presence penalty discourages the model from reusing tokens simply because they have appeared before.

It can encourage the model to introduce different words or topics.

Example:

```python
presence_penalty = 0.5
```

### Difference Between Them

| Frequency Penalty | Presence Penalty |
|---|---|
| Considers how often tokens appeared | Considers whether tokens appeared |
| Discourages repeated usage | Encourages introducing new content |
| Focuses on repetition frequency | Focuses on token presence |

**Important for Groq:** Although these parameters are documented in its API schema, current model support may be restricted. Check the current model documentation before using them.

---

## 8. What Is Stop Sequence?

Sometimes you want the AI to stop generating when it reaches a particular word or sequence of characters.

This is called a Stop Sequence.

Example:

```python
stop = ["END"]
```

Imagine the AI generates:

```text
Python is a programming language.
END
Python is used in AI and automation.
```

When the model reaches the configured stop sequence, generation stops.

The stop sequence is generally excluded from the returned text.

### When Can We Use Stop Sequences?

- Generating structured text.
- Creating formatted outputs.
- Limiting generation to a particular section.
- Building applications with custom delimiters.

Groq supports up to four stop sequences in its Chat Completions API.

---

## 9. What Is Seed?

Seed is another useful parameter.

It helps make generation more reproducible.

Example:

```python
seed = 42
```

Imagine you send the same prompt multiple times.

Normally, the model might generate slightly different responses.

By using the same seed and generation parameters, the API can make a best effort to produce similar results.

Example:

```python
seed = 42
temperature = 0.5
```

Important:

- The same seed does not guarantee identical output.
- Model updates and backend changes can affect results.
- It is useful for testing and benchmarking.

---

## 10. Quick Revision of Generation Parameters

| Parameter | What it controls | Example |
|---|---|---|
| `temperature` | Randomness | `0.7` |
| `top_p` | Candidate token probability mass | `0.9` |
| `max_completion_tokens` | Output token budget | `500` |
| `frequency_penalty` | Repeated token frequency | `0.5` |
| `presence_penalty` | Reuse of previously seen tokens | `0.5` |
| `stop` | Stop sequences | `["END"]` |
| `seed` | Reproducibility | `42` |

Not every model or provider supports every parameter.

---

# 11. Practical Implementation Using Python and Groq AI

We will use Groq's Chat Completions API and Python SDK.

### Step 1: Install Groq

```bash
pip install groq
```

### Step 2: Import Groq

Create a file named:

```text
lesson9.py
```

Add:

```python
from groq import Groq
```

### Step 3: Create the Client

```python
client = Groq()
```

The client uses your `GROQ_API_KEY` environment variable.

### Step 4: Configure API Key

PowerShell:

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

This sets the key for the current terminal session.

Never share your API key or commit it to GitHub.

### Step 5: Create Messages

```python
messages = [
    {
        "role": "system",
        "content": "You are a helpful AI assistant. Explain everything in simple English."
    },
    {
        "role": "user",
        "content": "Explain Python in simple English."
    }
]
```

### Step 6: Add Temperature

```python
temperature = 0.2
```

This gives us a relatively focused generation setting.

### Step 7: Send the API Request

```python
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=messages,
    temperature=0.2,
    max_completion_tokens=300
)
```

The model name is an example. Check the available Groq models before running it.

### Step 8: Display the Response

```python
print(response.choices[0].message.content)
```

### Complete Practical Code

```python
from groq import Groq

# Create Groq client
client = Groq()

# Create messages
messages = [
    {
        "role": "system",
        "content": "You are a helpful AI assistant. Explain everything in simple English."
    },
    {
        "role": "user",
        "content": "Explain Python in simple English."
    }
]

# Send request with generation parameters
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=messages,
    temperature=0.2,
    max_completion_tokens=300
)

# Display AI response
print("AI Response:")
print(response.choices[0].message.content)
```

### Understanding the Important Parameters

```python
temperature=0.2
```

Controls randomness.

```python
max_completion_tokens=300
```

Limits the generated output token budget.

```python
model="llama-3.3-70b-versatile"
```

Specifies which AI model generates the response.

---

## 12. Practical Experiment: Low vs High Temperature

We will ask the same question twice, changing only the temperature.

Question:

```text
Write a short creative story about a robot.
```

### Experiment A: Low Temperature

```python
from groq import Groq

client = Groq()

response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[
        {
            "role": "user",
            "content": "Write a short creative story about a robot."
        }
    ],
    temperature=0.2,
    max_completion_tokens=300
)

print(response.choices[0].message.content)
```

### Experiment B: High Temperature

```python
from groq import Groq

client = Groq()

response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[
        {
            "role": "user",
            "content": "Write a short creative story about a robot."
        }
    ],
    temperature=1.2,
    max_completion_tokens=300
)

print(response.choices[0].message.content)
```

### What Should You Observe?

| Low Temperature | High Temperature |
|---|---|
| More predictable wording | More varied wording |
| Often more straightforward | Potentially more unusual ideas |
| Less variation | More variation |

Your actual outputs may differ.

---

## 13. Practical Experiment: Changing Max Completion Tokens

### Experiment A: Short Response

```python
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[
        {
            "role": "user",
            "content": "Explain Artificial Intelligence in detail."
        }
    ],
    temperature=0.5,
    max_completion_tokens=50
)

print(response.choices[0].message.content)
```

### Experiment B: Longer Response

```python
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[
        {
            "role": "user",
            "content": "Explain Artificial Intelligence in detail."
        }
    ],
    temperature=0.5,
    max_completion_tokens=500
)

print(response.choices[0].message.content)
```

### What Should You Observe?

The second request has a larger output budget, so the model has more room to generate a detailed answer.

Remember, the token limit is a maximum, not a target.

---

## 14. Real-World Use Cases

| Application | Suggested Starting Approach |
|---|---|
| Customer support chatbot | Low temperature |
| Coding assistant | Low to moderate temperature |
| Creative story generator | Higher temperature |
| Brainstorming application | Moderate to higher temperature |
| Data extraction | Low temperature |
| Text summarization | Low to moderate temperature |

These are starting points. Test settings against your application requirements.

**Professional Developer Tip:** Don't blindly increase temperature to make an AI smarter. Choose settings based on the type of output your application needs.

---

## 15. Common Beginner Mistakes

1. Using high temperature for everything.
2. Thinking temperature controls answer length.
3. Confusing top_p and temperature.
4. Changing every parameter at once.
5. Assuming all APIs support the same parameters.
6. Thinking seed guarantees identical results.
7. Using unsupported parameters without checking model documentation.

---

## 16. Lesson 9 Summary

| Topic | Key Takeaway |
|---|---|
| Generation Parameters | Settings that control AI output |
| Temperature | Controls randomness |
| Low Temperature | More predictable generation |
| High Temperature | More varied generation |
| Top-p | Controls cumulative probability mass |
| Max Completion Tokens | Limits output token budget |
| Frequency Penalty | Discourages frequent repetition |
| Presence Penalty | Discourages reuse of previously seen tokens |
| Stop Sequence | Stops generation at a specified sequence |
| Seed | Helps make output reproducible |

### Most Important Concepts

- Temperature = Randomness.
- Top-p = Candidate selection.
- Max completion tokens = Output limit.
- Frequency penalty = Repetition frequency.
- Presence penalty = Token presence.

---

# 17. Practical Exercises

Try solving these exercises yourself before moving to the next lesson.

### Exercise 1: Temperature

Create `temperature.py`.

Requirements:

1. Connect to Groq.
2. Ask the AI to write a short story about a robot.
3. Set temperature to `0.2`.
4. Run the program.
5. Change temperature to `1.2`.
6. Run it again.
7. Compare both outputs.

### Exercise 2: Top-p

Create `top_p.py`.

Requirements:

1. Ask the AI to suggest five startup ideas.
2. Set `top_p=0.5`.
3. Run the program.
4. Change it to `top_p=0.9`.
5. Compare the outputs.

Keep temperature fixed while testing top_p.

### Exercise 3: Token Limit

Create `token_limit.py`.

Requirements:

1. Ask the AI to explain Artificial Intelligence.
2. Set `max_completion_tokens=50`.
3. Run the program.
4. Change it to `max_completion_tokens=300`.
5. Compare the outputs.

### Exercise 4: Combined Experiment

Create `experiments.py`.

Try these settings:

```python
temperature=0.2
max_completion_tokens=100
```

Then:

```python
temperature=0.8
max_completion_tokens=300
```

Compare the results and write down your observations.

---

# 18. Interview Questions and Answers

### Q1. What are generation parameters?

**Answer:**

Generation parameters are settings that control how an LLM generates responses, including randomness, token limits, and token selection.

### Q2. What is temperature in an LLM?

**Answer:**

Temperature controls randomness during token generation. Lower values generally produce more predictable responses, while higher values produce more varied responses.

### Q3. What happens when temperature is 0.2?

**Answer:**

The model generally produces more focused and predictable responses.

### Q4. What happens when temperature is 1.5?

**Answer:**

The model generally produces more varied and less predictable responses.

### Q5. Does higher temperature mean better answers?

**Answer:**

No. Higher temperature increases variation but does not guarantee better quality or accuracy.

### Q6. What is top_p?

**Answer:**

Top_p is a sampling parameter that limits token selection to a group of candidates whose cumulative probability reaches a specified threshold. It is also called nucleus sampling.

### Q7. What is the difference between temperature and top_p?

**Answer:**

Temperature changes the probability distribution used for token selection, whereas top_p restricts the candidate tokens based on cumulative probability.

### Q8. What is max_completion_tokens?

**Answer:**

It specifies the maximum number of tokens that can be generated in a chat completion.

### Q9. What is frequency penalty?

**Answer:**

Frequency penalty discourages the model from repeatedly using tokens that have appeared frequently in the generated text.

### Q10. What is presence penalty?

**Answer:**

Presence penalty discourages the reuse of tokens that have already appeared, potentially encouraging new content.

### Q11. What is a stop sequence?

**Answer:**

A stop sequence is a predefined text sequence that tells the model to stop generating when it reaches that sequence.

### Q12. What is seed in an LLM API?

**Answer:**

Seed is a parameter used to make generation more reproducible. The same seed and settings can produce similar results, but identical output is not guaranteed.

### Q13. Which temperature is suitable for creative writing?

**Answer:**

A relatively higher temperature, such as 0.8, can be a useful starting point for creative writing.

### Q14. Which temperature is suitable for technical answers?

**Answer:**

A relatively low temperature, such as 0.2, can be a useful starting point for technical answers.

### Q15. Can we use temperature and top_p together?

**Answer:**

Yes, but it is generally better to experiment with one at a time to understand its effect.

### Q16. Are generation parameters the same across all LLM providers?

**Answer:**

No. Different providers and models support different parameters and may use different parameter names.

---

# 19. Official Documentation

Use these resources when you want to learn more:

1. [Groq API Reference](https://console.groq.com/docs/api-reference) – API parameters.
2. [Groq Text Generation](https://console.groq.com/docs/text-chat) – Python implementation.
3. [Groq Prompting Guide](https://console.groq.com/docs/prompting) – Parameter tuning recommendations.
4. [Groq Available Models](https://console.groq.com/docs/models) – Check available models.

---

# 20. Next Lesson

## Lesson 10 – Streaming Responses

Upcoming Topics:

1. What is Streaming?
2. Normal Response vs Streaming Response.
3. How Streaming Works Internally.
4. What Are Chunks?
5. Streaming Using Python and Groq.
6. Building a Real-time AI Response Experience.

---

**Lesson 9 Status: Completed**

**Module:** Module 3 – Working with LLM APIs

**Next:** Lesson 10 – Streaming Responses

**Learning Goal:** Understand how to control LLM generation and configure model output using generation parameters.

