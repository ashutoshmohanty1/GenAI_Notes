# Module 2: Prompt Engineering

# Lesson 8: Prompt Optimization and Debugging

## 1. Introduction

Prompt Optimization means improving a prompt to generate more accurate, relevant, consistent, and useful responses from an AI model.

Prompt Debugging means identifying and fixing problems that cause an AI model to generate incorrect, incomplete, irrelevant, or unexpected responses.

Both concepts are important when developing real-world AI applications.

## 2. What Is Prompt Optimization?

Prompt Optimization is the process of improving prompts by making instructions clearer, adding relevant context, defining requirements, and specifying output formats.

### Weak Prompt

```text
Explain Python.
```

Problems:

- No experience level.
- No specific topic.
- No explanation requirements.
- No output format.

### Optimized Prompt

```text
Act as an experienced Python developer.

Explain Python to a complete beginner.

Requirements:
1. Start with a simple definition.
2. Explain why Python is used.
3. Explain its main features.
4. Give practical examples.
5. Use simple English.
6. End with 5 practice questions and answers.

Organize the response using headings and bullet points.
```

### Benefits

1. Better relevance.
2. Better accuracy.
3. Consistent responses.
4. Improved efficiency.
5. Better formatting.
6. Easier prompt maintenance.

**Important:** Longer prompts are not automatically better. Include relevant information without unnecessary instructions.

## 3. What Is Prompt Debugging?

Prompt Debugging is the process of identifying why a prompt produces incorrect, incomplete, irrelevant, or unexpected AI responses and fixing the underlying problem.

### Example

Original prompt:

```text
Explain functions.
```

Problem: The response is too short.

Improved prompt:

```text
Explain Python functions to a beginner.

Requirements:
1. Explain the definition.
2. Explain why functions are needed.
3. Explain function syntax.
4. Provide 3 practical examples.
5. Explain every code example.
6. Include practice questions with answers.
```

### Debugging Process

1. Identify the problem.
2. Find the cause.
3. Modify the prompt.
4. Test again.
5. Evaluate the result.

## 4. Difference Between Prompt Optimization and Prompt Debugging

| Prompt Optimization | Prompt Debugging |
|---|---|
| Improves overall prompt quality | Identifies specific problems |
| Focuses on performance improvement | Focuses on troubleshooting |
| Can improve an already working prompt | Usually starts with an unexpected result |
| Can reduce unnecessary instructions | Fixes missing or conflicting instructions |
| Often involves experiments | Often involves diagnosis and testing |

Both techniques are used together in real-world projects.

## 5. Common Prompt Failures

### 5.1 Ambiguous Instructions

Weak:

```text
Explain JavaScript.
```

Improved:

```text
Explain JavaScript variables to a beginner.

Cover:
1. What variables are.
2. let, const and var.
3. Practical examples.
4. Differences between them.

Use simple English.
```

### 5.2 Missing Context

Weak:

```text
Write a professional email.
```

Improved:

```text
Write a professional email to my project manager.

Purpose: Request a 2-day extension
for the project deadline.

Tone: Polite and professional.

Keep the email concise.
```

### 5.3 Too Many Instructions

Avoid unnecessary or conflicting requirements.

Weak:

```text
Explain Python in detail.
Make it short.
Give 100 examples.
Avoid lengthy explanations.
```

Improved:

```text
Explain Python variables to a beginner.

Include:
1. Definition.
2. Syntax.
3. Three examples.
4. Common mistakes.

Keep the explanation concise but complete.
```

### 5.4 Missing Output Format

Weak:

```text
Compare Python and JavaScript.
```

Improved:

```text
Compare Python and JavaScript.

Return the comparison in a Markdown table.

Include:
- Syntax
- Performance
- Applications
- Learning difficulty
```

### 5.5 Missing Constraints

Constraints define boundaries or conditions.

Example:

```text
Explain machine learning to a beginner.

Constraints:
1. Use simple English.
2. Maximum 300 words.
3. Include two practical examples.
4. Avoid advanced mathematical formulas.
```

### 5.6 Conflicting Instructions

Example:

```text
Explain Python in exactly 20 words.

Provide a detailed explanation with 10 examples.
```

The requirements conflict.

Improved:

```text
Explain Python in approximately 200 words.

Include two practical examples.
```

### 5.7 Unreliable or Inconsistent Responses

Possible reasons:

- Model randomness.
- Model or version changes.
- Ambiguous instructions.
- Different input context.
- Generation settings.

Solutions:

- Define evaluation criteria.
- Improve instructions.
- Use appropriate generation settings.
- Test multiple inputs.

## 6. How to Identify a Weak Prompt

Original:

```text
Create a Python program.
```

Problems:

- No clear task.
- No programming topic.
- No experience level.
- No requirements.
- No output format.

Improved:

```text
Act as an experienced Python developer.

Create a Python calculator program
for a beginner.

Requirements:
1. Support addition.
2. Support subtraction.
3. Support multiplication.
4. Support division.
5. Handle division by zero.
6. Use functions.
7. Explain the code step by step.

Output:
1. Complete Python code.
2. Code explanation.
3. Sample output.
```

### Prompt Evaluation Checklist

- Is the objective clear?
- Is sufficient context provided?
- Are instructions specific?
- Are requirements measurable?
- Are constraints reasonable?
- Is the output format defined?
- Are missing-information cases handled?
- Can the result be evaluated?

## 7. How to Improve a Prompt Step by Step

### Five-Step Process

1. Identify the goal.
2. Find the problem.
3. Improve the instructions.
4. Test the prompt.
5. Evaluate the result.

### Example

Version 1:

```text
Explain this code.
```

Version 2:

```text
Explain this Python code to a beginner.
```

Version 3:

```text
Explain this Python code to a beginner.

Requirements:
1. Explain each line.
2. Explain the syntax.
3. Explain the output.
```

Version 4:

```text
Act as an experienced Python developer.

Explain the following Python code to a beginner.

Requirements:
1. Explain each line.
2. Explain important syntax.
3. Explain the output.
4. Identify common mistakes.
5. Provide one similar example.

Output format:
- Overview
- Line-by-line explanation
- Output
- Common mistakes
- Practice example

Code:
{code}
```

## 8. Iterative Prompt Improvement

Iterative Prompt Improvement means improving a prompt through repeated cycles of testing, evaluating, and modifying.

### Workflow

```text
Version 1
    |
    v
Test Prompt
    |
    v
Evaluate Response
    |
    v
Identify Problems
    |
    v
Improve Prompt
    |
    v
Version 2
    |
    v
Repeat
```

### Example

| Version | Prompt | Result |
|---|---|---|
| V1 | Summarize this document | Too generic |
| V2 | Summarize in 200 words | Better length |
| V3 | Include key points and conclusions | More useful |
| V4 | Use headings, key points, and conclusions | More consistent |

### Prompt Version Management

```text
prompts/
│
├── summarizer_v1.txt
├── summarizer_v2.txt
├── summarizer_v3.txt
└── summarizer_v4.txt
```

Developers can use Git to track prompt changes.

## 9. A/B Testing Prompts

A/B testing compares two prompt versions using equivalent inputs and evaluation criteria.

### Prompt A

```text
Answer the customer's question.
```

### Prompt B

```text
You are a professional customer support assistant.

Answer the customer's question using
the provided company information.

Be polite, accurate and concise.

If information is unavailable,
say that you don't know.
```

### A/B Testing Workflow

1. Create Prompt A.
2. Create Prompt B.
3. Use the same test inputs.
4. Use the same model and settings.
5. Evaluate both responses.
6. Compare the results.
7. Select the better-performing prompt.

Example evaluation:

| Criteria | Prompt A | Prompt B |
|---|---:|---:|
| Relevance | 6/10 | 9/10 |
| Instruction following | 5/10 | 9/10 |
| Conciseness | 7/10 | 9/10 |

These are illustrative scores, not measured model results.

**Important:** Test multiple representative inputs instead of relying on a single example.

## 10. Token Efficiency and Prompt Length

A token is a unit of text processed by an AI model.

A token can represent:

- A complete word.
- Part of a word.
- Punctuation.
- A text fragment.

### Important Terms

| Term | Meaning |
|---|---|
| Input tokens | Tokens sent to the model |
| Output tokens | Tokens generated by the model |
| Context window | Maximum information a model can process in context |
| Token limit | Maximum supported token amount for a model or operation |

### Inefficient Prompt

```text
I want you to please explain Python functions
in a very detailed and very easy way because
I am a beginner and I really want to understand
how Python functions work, and please give me
some examples that are easy to understand.
```

### Optimized Prompt

```text
Explain Python functions to a beginner.

Include:
1. Definition.
2. Syntax.
3. Three practical examples.
4. Common mistakes.

Use simple English.
```

### Benefits of Token Efficiency

1. Lower input-token usage.
2. Potentially lower API costs.
3. Better context-window management.
4. Less unnecessary information.
5. Easier prompt maintenance.

Do not remove important context just to reduce tokens.

## 11. Advanced Prompt Optimization Techniques

### 11.1 Clear Instruction Hierarchy

```text
ROLE:
You are an experienced Python developer.

TASK:
Explain Python decorators.

CONTEXT:
The student is a beginner.

REQUIREMENTS:
1. Explain step by step.
2. Provide code examples.
3. Explain each example.

OUTPUT:
Use Markdown headings and code blocks.
```

### 11.2 Add Examples

```text
Task:
Classify customer feedback.

Example:

Input:
"The delivery was very fast."

Output:
{
  "sentiment": "positive"
}

Now classify:

Input:
"The product quality is terrible."

Return the same JSON structure.
```

### 11.3 Define Success Criteria

```text
Explain Python lists.

Success criteria:
1. Definition is correct.
2. Include list syntax.
3. Include at least three examples.
4. Explain indexing.
5. Explain common mistakes.
```

### 11.4 Use Constraints

```text
Write a product description.

Constraints:
- Maximum 100 words.
- Professional tone.
- No unsupported product claims.
- Include three key features.
```

### 11.5 Separate Context From Instructions

```text
INSTRUCTIONS:

Summarize the supplied document.

CONTEXT:

{document}

OUTPUT REQUIREMENTS:

- Main topic
- Key points
- Conclusion
```

### 11.6 Use Evaluation Datasets

Create a collection of representative test cases.

| Test ID | Input | Expected Behaviour |
|---|---|---|
| 1 | Easy Python question | Beginner-friendly answer |
| 2 | Advanced Python question | Technical answer |
| 3 | Empty question | Request clarification |
| 4 | Unrelated question | Follow application scope |
| 5 | Missing context | Explain that information is unavailable |

## 12. Practical Implementation Using Python

### Project Structure

```text
PromptEngineering/
│
├── lesson_08/
│   ├── weak_prompt.py
│   ├── optimized_prompt.py
│   ├── prompt_template.py
│   ├── prompt_testing.py
│   └── practice/
│
└── README.md
```

### Approach 1: Weak Prompt

File: `weak_prompt.py`

```python
prompt = "Explain Python."

print(prompt)
```

### Approach 2: Optimized Prompt

File: `optimized_prompt.py`

```python
prompt = """
Act as an experienced Python developer.

Explain Python variables to a beginner.

Requirements:
1. Explain what variables are.
2. Explain variable syntax.
3. Give three practical examples.
4. Explain each example.
5. Include common mistakes.

Use simple English.
"""

print(prompt)
```

### Approach 3: Dynamic Prompt Template

File: `prompt_template.py`

```python
template = """
Act as an experienced {role}.

Explain {topic} to a {level} student.

Requirements:
1. Explain the concept.
2. Provide practical examples.
3. Explain the code.
4. Give practice questions with answers.

Output Format: {format}
"""

data = {
    "role": "Python Developer",
    "topic": "Functions",
    "level": "Beginner",
    "format": "Markdown"
}

prompt = template.format(**data)

print(prompt)
```

### Approach 4: Simple Prompt Testing

File: `prompt_testing.py`

```python
prompts = {
    "A": "Explain Python.",
    "B": """
    Explain Python variables to a beginner.

    Include:
    1. Definition.
    2. Syntax.
    3. Three examples.
    4. Common mistakes.

    Use simple English.
    """
}

for version, prompt in prompts.items():

    print(f"\nPrompt Version: {version}")
    print("-" * 40)
    print(prompt)
```

This program displays two prompt versions for comparison. It does not call an LLM.

### Approach 5: Prompt Quality Checklist

```python
checks = {
    "Clear objective": True,
    "Role defined": True,
    "Context provided": True,
    "Requirements specified": True,
    "Output format defined": False,
    "Constraints included": True
}

score = sum(checks.values())
total = len(checks)

print("Prompt Quality Checklist")

for item, result in checks.items():
    status = "PASS" if result else "FAIL"
    print(f"{item}: {status}")

print(f"\nScore: {score}/{total}")
```

### Run Programs

```powershell
python lesson_08/weak_prompt.py

python lesson_08/optimized_prompt.py

python lesson_08/prompt_template.py

python lesson_08/prompt_testing.py
```

## 13. Real-World Developer Applications

### Example 1: AI Customer Support Chatbot

```text
You are a customer support assistant.

Answer using the supplied company information.

Requirements:
1. Answer the customer's actual question.
2. Be polite and professional.
3. Keep the answer under 100 words.
4. Do not invent company policies.
5. If information is unavailable, say so.
```

### Example 2: AI Code Reviewer

```text
Act as a senior software developer.

Review the following {language} code.

Requirements:
1. Identify bugs.
2. Identify security issues.
3. Explain inefficient code.
4. Suggest improvements.
5. Provide corrected code.

Code:
{code}

Output:
- Issues
- Explanation
- Improvements
- Corrected Code
```

### Example 3: RAG Application

```text
You are a company knowledge assistant.

Answer the user's question using only
the supplied context.

Context:
{context}

Question:
{question}

Instructions:
1. Use relevant context.
2. Do not invent information.
3. If the answer is unavailable, say so.
4. Keep the answer concise.
5. Include relevant supporting references
   when available.
```

### Example 4: AI Resume Summarizer

```text
Act as an experienced recruitment assistant.

Summarize the supplied resume.

Return JSON with these fields:

{
    "candidate_name": "string or null",
    "experience": "string",
    "skills": [],
    "education": "string or null",
    "summary": "string"
}

Do not invent missing information.
```

## 14. Professional Prompt Evaluation

Developers use evaluation criteria to measure prompt performance.

| Evaluation Metric | What It Measures |
|---|---|
| Accuracy | Is the information correct? |
| Relevance | Does the answer address the question? |
| Completeness | Are all required points covered? |
| Instruction following | Did the model follow instructions? |
| Format compliance | Does the output match the required format? |
| Latency | How long does the response take? |
| Token usage | How many tokens are consumed? |
| Cost | What is the model/API usage cost? |

The best prompt balances response quality, cost, speed, and application requirements.

## 15. Practical Exercises

### Exercise 1: Improve a Weak Prompt

Original:

```text
Explain JavaScript.
```

Rewrite for a complete beginner.

Requirements:

1. Explain JavaScript.
2. Explain its features.
3. Include practical examples.
4. Use simple English.
5. Include five practice questions with answers.

### Exercise 2: Prompt Debugging

Original:

```text
Write a Python program.
```

Problem: AI returns a program without explaining it.

Improve the prompt so that AI:

1. Writes a Python program.
2. Explains every important line.
3. Shows sample output.
4. Identifies common mistakes.

### Exercise 3: A/B Testing

Create two prompts for an AI summarizer.

- Prompt A: Basic summarization.
- Prompt B: Summarization with headings, key points, and conclusions.

Compare both using the same document.

Evaluate relevance and completeness.

### Exercise 4: Token Optimization

Improve this prompt:

```text
I want you to please explain Python functions
in a very detailed and very easy way because
I am a beginner and I really want to understand
how Python functions work, and please give me
some examples that are easy to understand.
```

Rewrite it using fewer unnecessary words without removing important requirements.

### Exercise 5: RAG Prompt Optimization

Improve:

```text
Answer this question.
```

Include:

- Retrieved context.
- User question.
- Instructions to use the context.
- Instructions not to invent missing information.
- Clear response format.

## 16. Interview Questions and Answers

### Q1. What is Prompt Optimization?

**Answer:** It is the process of improving prompts to generate more accurate, relevant, consistent, and useful AI responses.

### Q2. What is Prompt Debugging?

**Answer:** It is the process of identifying and fixing problems that cause AI to generate incorrect, incomplete, irrelevant, or unexpected responses.

### Q3. What is the difference between Prompt Optimization and Prompt Debugging?

**Answer:**

- Optimization focuses on improving overall prompt quality.
- Debugging focuses on identifying and fixing specific prompt problems.

### Q4. What is Iterative Prompt Improvement?

**Answer:** It is a repeated process of testing, evaluating, and modifying prompts to improve performance.

### Q5. What is A/B Testing in Prompt Engineering?

**Answer:** A/B testing compares two prompt versions using equivalent inputs and evaluation criteria to identify which performs better.

### Q6. What is Token Efficiency?

**Answer:** Token efficiency means using tokens effectively while maintaining prompt and response quality.

### Q7. Why should prompts be tested?

**Answer:** Testing helps identify weaknesses, measure response quality, check consistency, and verify requirements.

### Q8. What are common prompt failures?

**Answer:**

1. Ambiguous instructions.
2. Missing context.
3. Conflicting instructions.
4. Missing output format.
5. Too many unnecessary instructions.
6. Missing constraints.
7. Inconsistent responses.

### Q9. How can we improve a weak prompt?

**Answer:**

1. Identify the goal.
2. Find the problem.
3. Improve the instructions.
4. Test the prompt.
5. Evaluate the result.

### Q10. What is the context window?

**Answer:** A context window is the maximum amount of information a model can process within a given context.

### Q11. Does a longer prompt always produce better results?

**Answer:** No. A prompt should contain relevant context and clear instructions. Unnecessary information can increase token usage and cause confusion.

### Q12. What is Prompt Evaluation?

**Answer:** It is the process of measuring prompt performance using criteria such as accuracy, relevance, completeness, instruction following, and format compliance.

### Q13. Why is A/B testing important?

**Answer:** It helps developers compare different prompt versions objectively and select the version that performs better on representative test cases.

### Q14. What is a Prompt Evaluation Dataset?

**Answer:** It is a collection of test inputs and expected behaviours used to evaluate prompt performance systematically.

### Q15. Can Prompt Optimization eliminate hallucinations?

**Answer:** No. Better prompts can reduce unsupported responses, but they cannot guarantee hallucination-free output. Developers should also use reliable data sources, validation, retrieval, and application-level controls.

## 17. Lesson Summary

In this lesson, we learned:

- Prompt Optimization.
- Prompt Debugging.
- Difference between optimization and debugging.
- Common prompt failures.
- Identifying weak prompts.
- Improving prompts step by step.
- Iterative Prompt Improvement.
- A/B Testing.
- Token Efficiency.
- Advanced optimization techniques.
- Python implementation.
- Real-world developer applications.
- Prompt evaluation metrics.
- Practical exercises.
- Interview questions and answers.

### Important Concepts

| Concept | Meaning |
|---|---|
| Prompt Optimization | Improving prompt quality |
| Prompt Debugging | Finding and fixing prompt problems |
| Iterative Improvement | Repeatedly testing and improving prompts |
| A/B Testing | Comparing two prompt versions |
| Token Efficiency | Using tokens effectively |
| Prompt Evaluation | Measuring prompt performance |
| Evaluation Dataset | Collection of test cases |
| Context Window | Maximum information a model can process in context |

---

## 18. Next Lesson

# Lesson 9: Prompt Injection and Security Basics

Topics:

1. What is Prompt Injection?
2. Why is Prompt Injection dangerous?
3. Direct Prompt Injection.
4. Indirect Prompt Injection.
5. Jailbreak Attempts.
6. System Prompt Leakage.
7. Data Leakage.
8. Prompt Injection in RAG applications.
9. Common AI security vulnerabilities.
10. Input validation and output handling.
11. Security best practices.
12. Practical security examples.
13. Interview questions and answers.

**End of Lesson 8**