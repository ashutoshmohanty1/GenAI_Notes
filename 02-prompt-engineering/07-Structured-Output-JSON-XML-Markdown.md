# Module 2: Prompt Engineering

# Lesson 7: Structured Output (JSON, XML and Markdown)

## 1. Introduction

Structured Output is a way of instructing an AI model to return information in a predefined, organised format instead of unrestricted text.

It is especially useful when developing AI applications that need to process, store, and exchange information.

### Example

Unstructured response:

```text
Ashu is 22 years old and is learning Prompt Engineering.
```

Structured response:

```json
{
  "name": "Ashu",
  "age": 22,
  "course": "Prompt Engineering"
}
```

The second response is easier for software to process.

**Important:** Structured Output controls the response format, not necessarily its factual accuracy.

---

## 2. Why Do We Need Structured Output?

Imagine building an AI-powered resume extraction application.

The application needs:

- Candidate name.
- Email address.
- Phone number.
- Skills.
- Experience.
- Education.

If AI returns a different paragraph every time, processing becomes difficult.

Structured Output provides predictable fields.

### Benefits

1. Consistency.
2. Easy processing.
3. Data storage.
4. System integration.
5. Automation.
6. Validation.

### Real-world applications

- Resume parsing.
- AI chatbots.
- E-commerce applications.
- RAG applications.
- Data extraction.
- AI agents.
- Automated reporting.

---

## 3. What Is JSON?

JSON stands for **JavaScript Object Notation**.

It is a lightweight, language-independent data format used to store and exchange information.

### Basic JSON Structure

```json
{
  "name": "Ashu",
  "age": 22,
  "language": "Python",
  "is_learning": true
}
```

### JSON Components

| Component | Meaning |
|---|---|
| `{ }` | JSON object |
| `"name"` | Key |
| `"Ashu"` | String value |
| `22` | Number |
| `:` | Separates key and value |
| `,` | Separates properties |
| `true` | Boolean |

### JSON Data Types

JSON supports six main data types.

#### 1. String

```json
{
  "name": "Ashu",
  "course": "Prompt Engineering"
}
```

#### 2. Number

```json
{
  "age": 22,
  "percentage": 85.5
}
```

#### 3. Boolean

```json
{
  "is_active": true,
  "is_completed": false
}
```

#### 4. Array

```json
{
  "skills": [
    "Python",
    "JavaScript",
    "TypeScript"
  ]
}
```

#### 5. Object

```json
{
  "student": {
    "name": "Ashu",
    "age": 22,
    "course": "AI Engineering"
  }
}
```

#### 6. Null

```json
{
  "middle_name": null
}
```

### Complete JSON Example

```json
{
  "name": "Ashu",
  "age": 22,
  "percentage": 85.5,
  "is_learning": true,
  "skills": [
    "Python",
    "JavaScript",
    "TypeScript"
  ],
  "address": {
    "city": "Bhubaneswar",
    "country": "India"
  },
  "middle_name": null
}
```

### JSON Rules

1. Use double quotes for keys and strings.
2. Every key must have a value.
3. Separate properties using commas.
4. Do not use trailing commas.
5. JSON does not support comments.
6. Use lowercase `true`, `false`, and `null`.
7. Python values such as `None` and `True` are not valid JSON values.

---

## 4. What Is XML?

XML stands for **Extensible Markup Language**.

It is a markup language used to store, structure, and transport data using custom tags.

### Basic XML Structure

```xml
<student>
    <name>Ashu</name>
    <age>22</age>
    <course>Prompt Engineering</course>
</student>
```

### XML Components

| Component | Meaning |
|---|---|
| `<student>` | Root element |
| `<name>` | Opening tag |
| `Ashu` | Element content |
| `</name>` | Closing tag |
| `</student>` | Closing root tag |

### XML Elements

An XML element generally contains:

- Opening tag.
- Content.
- Closing tag.

Example:

```xml
<name>Ashu</name>
```

### XML Attributes

Attributes provide additional information about an element.

```xml
<student id="101" status="active">
    <name>Ashu</name>
    <age>22</age>
</student>
```

Here:

- `id="101"` is an attribute.
- `status="active"` is an attribute.

### Nested XML

```xml
<student>
    <personal_details>
        <name>Ashu</name>
        <age>22</age>
    </personal_details>

    <skills>
        <skill>Python</skill>
        <skill>JavaScript</skill>
        <skill>TypeScript</skill>
    </skills>
</student>
```

### XML Rules

1. XML must have one root element.
2. Every opening tag must have a matching closing tag unless self-closing.
3. Tags are case-sensitive.
4. Elements must be properly nested.
5. Attribute values must be quoted.
6. Special characters may require escaping.

---

## 5. What Is Markdown?

Markdown is a lightweight markup language used to format readable text using simple symbols.

It is commonly used for:

- GitHub README files.
- Technical documentation.
- Project descriptions.
- AI-generated reports.
- Notes and tutorials.

### Markdown Headings

```markdown
# Heading 1

## Heading 2

### Heading 3
```

### Bold and Italic

```markdown
**This is bold text.**

*This is italic text.*
```

### Unordered Lists

```markdown
- Python
- JavaScript
- TypeScript
```

### Ordered Lists

```markdown
1. Learn Python
2. Learn JavaScript
3. Learn TypeScript
```

### Links

```markdown
[Google](https://www.google.com)
```

### Code Blocks

````markdown
```python
name = "Ashu"
print(name)
```
````

### Tables

```markdown
| Language | Level |
|---|---|
| Python | Beginner |
| JavaScript | Intermediate |
```

### Why Use Markdown for AI Output?

Markdown makes AI-generated explanations, code examples, reports, and documentation easier to read.

---

## 6. JSON vs XML vs Markdown

| Feature | JSON | XML | Markdown |
|---|---|---|---|
| Main purpose | Data exchange | Data representation | Text formatting |
| Structure | Keys and values | Tags and elements | Headings and symbols |
| Readability | Good | Good | Excellent |
| Machine processing | Easy to parse | Easy to parse | Requires format-specific parsing |
| Common usage | APIs, AI extraction | Enterprise documents, integrations | README, documentation |

### Which Format Should We Choose?

- JSON: When an application needs structured data.
- XML: When an integration or document format requires XML.
- Markdown: When the output is intended for human-readable documents.

There is no universally best format. Choose according to application requirements.

---

## 7. How to Instruct AI to Generate Structured Output

### Example 1: JSON Output

Prompt:

```text
Extract student information:

Name: Rahul
Age: 25
Skills: Python, JavaScript

Return the information in JSON format.
```

Expected output:

```json
{
  "name": "Rahul",
  "age": 25,
  "skills": [
    "Python",
    "JavaScript"
  ]
}
```

### Example 2: Specify Exact Fields

```text
Extract the following student information.

Name: Rahul
Age: 25
Skills: Python, JavaScript

Return valid JSON only.

Use exactly these fields:
- name
- age
- skills

Requirements:
1. name must be a string.
2. age must be a number.
3. skills must be an array of strings.
4. Do not include explanations outside JSON.
```

### Example 3: XML Output

```text
Extract the following information:

Name: Rahul
Age: 25
Course: Python

Return the result using XML.

Use student as the root element.
Use name, age, and course as child elements.
```

Expected output:

```xml
<student>
    <name>Rahul</name>
    <age>25</age>
    <course>Python</course>
</student>
```

### Example 4: Markdown Output

```text
Explain Python functions.

Return the answer using Markdown.

Requirements:
1. Use a main heading.
2. Explain the concept.
3. Provide a Python code example.
4. Explain the code.
5. Include a summary.
```

---

## 8. Implement Structured Output Using Python

### Project Structure

```text
PromptEngineering/
│
├── lesson_07/
│   ├── json_output.py
│   ├── json_parsing.py
│   ├── xml_output.py
│   └── markdown_output.py
│
└── README.md
```

### Approach 1: Generate JSON Using Python

File: `json_output.py`

```python
import json

student = {
    "name": "Ashu",
    "age": 22,
    "course": "Prompt Engineering",
    "skills": [
        "Python",
        "JavaScript",
        "TypeScript"
    ]
}

json_output = json.dumps(student, indent=4)

print(json_output)
```

Explanation:

- `import json` imports the JSON module.
- `student` is a Python dictionary.
- `json.dumps()` converts Python data into a JSON string.
- `indent=4` formats the JSON.
- `print()` displays the output.

### Approach 2: Parse JSON Using Python

File: `json_parsing.py`

```python
import json

json_data = """
{
    "name": "Ashu",
    "age": 22,
    "course": "Prompt Engineering",
    "skills": ["Python", "JavaScript"]
}
"""

student = json.loads(json_data)

print(student["name"])
print(student["age"])
print(student["course"])
print(student["skills"])
```

Output:

```text
Ashu
22
Prompt Engineering
['Python', 'JavaScript']
```

Important:

- `json.dumps()` converts Python objects into JSON strings.
- `json.loads()` converts JSON strings into Python objects.

### Approach 3: Generate XML Using Python

File: `xml_output.py`

```python
import xml.etree.ElementTree as ET

student = ET.Element("student")

name = ET.SubElement(student, "name")
name.text = "Ashu"

age = ET.SubElement(student, "age")
age.text = "22"

course = ET.SubElement(student, "course")
course.text = "Prompt Engineering"

xml_output = ET.tostring(
    student,
    encoding="unicode"
)

print(xml_output)
```

Explanation:

- `ET.Element()` creates the root element.
- `ET.SubElement()` creates child elements.
- `.text` assigns content.
- `ET.tostring()` converts the XML tree into a string.

### Approach 4: Generate Markdown Using Python

File: `markdown_output.py`

```python
name = "Ashu"
course = "Prompt Engineering"
skills = ["Python", "JavaScript", "TypeScript"]

markdown = f"""
# Student Information

## Personal Details

- Name: {name}
- Course: {course}

## Skills
"""

for skill in skills:
    markdown += f"\n- {skill}"

print(markdown)
```

### Run the Programs

```powershell
python lesson_07/json_output.py

python lesson_07/json_parsing.py

python lesson_07/xml_output.py

python lesson_07/markdown_output.py
```

These examples generate structured content using Python. They do not call an actual LLM API.

---

## 9. JSON Validation

JSON validation checks whether data follows the expected format and structure.

There are two important types:

1. Syntax validation.
2. Schema validation.

### Python Validation Example

```python
import json

response = """
{
    "name": "Rahul",
    "age": 25,
    "skills": ["Python", "JavaScript"]
}
"""

try:
    data = json.loads(response)

    if not isinstance(data, dict):
        raise ValueError("Expected a JSON object")

    if not isinstance(data.get("name"), str):
        raise ValueError("Name must be a string")

    if not isinstance(data.get("age"), int):
        raise ValueError("Age must be an integer")

    if not isinstance(data.get("skills"), list):
        raise ValueError("Skills must be a list")

    print("Valid student data!")
    print(data)

except (json.JSONDecodeError, ValueError) as error:
    print("Validation failed:", error)
```

### Important Differences

**Syntax validation:** Checks whether the data follows JSON grammar.

**Schema validation:** Checks whether required fields, data types, and constraints match the expected structure.

---

## 10. Structured Output in Real LLM Applications

### Example: Resume Extraction

Prompt:

```text
Extract candidate information from this resume.

Return a JSON object with these fields:

- name
- email
- skills
- experience_years

Use null for unavailable information.
Do not invent missing details.

Resume:
{resume_text}
```

Expected response:

```json
{
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "skills": [
    "Python",
    "React",
    "SQL"
  ],
  "experience_years": 2
}
```

The application can parse and validate the response before storing it.

### Application Workflow

```text
User Input
    |
    v
Prompt Instructions
    |
    v
LLM
    |
    v
Structured Response
    |
    v
JSON Parsing
    |
    v
Schema Validation
    |
    v
Database / Application
```

### Prompt-Based Formatting vs Constrained Structured Output

| Approach | Explanation |
|---|---|
| Prompt-based formatting | Ask the model to return JSON through instructions |
| Constrained structured output | Use an API feature or schema to restrict the response format |

For production applications, use supported schema-based structured output when available and still validate the returned data.

**Important:** Valid JSON does not necessarily mean factually correct information.

---

## 11. Common Mistakes and Best Practices

| Mistake | Solution |
|---|---|
| Asking only for JSON | Specify JSON-only output |
| Missing required fields | Define exact fields |
| Incorrect data types | Define expected types |
| Invalid JSON syntax | Parse and validate |
| Extra Markdown around JSON | Use constrained output or handle formatting |
| Trusting every AI response | Validate data and facts |

### Best Practices

1. Clearly specify the required format.
2. Define exact field names.
3. Define expected data types.
4. Specify how missing values should be represented.
5. Validate JSON before processing.
6. Handle parsing errors.
7. Use schema-based output where supported.
8. Never assume structured data is factually correct.
9. Avoid unnecessary fields.
10. Test prompts with different inputs.

---

## 12. Practical Exercises

### Exercise 1: Student Information (JSON)

Create a JSON object containing:

- Name.
- Age.
- Course.
- Skills.
- Is_active.

Requirements:

1. Use a Python dictionary.
2. Convert it into JSON using `json.dumps()`.
3. Use indentation of 4.
4. Print the result.

### Exercise 2: JSON Parsing

Given:

```json
{
  "product": "Laptop",
  "price": 55000,
  "brand": "Dell",
  "in_stock": true
}
```

Requirements:

1. Parse JSON using `json.loads()`.
2. Print the product.
3. Print the price.
4. Print the brand.
5. Print whether it is in stock.

### Exercise 3: XML Generation

Create an XML structure for an employee.

Required fields:

- Employee ID.
- Name.
- Department.
- Salary.

Requirements:

1. Create an `employee` root element.
2. Create child elements.
3. Add values.
4. Generate the XML string.

### Exercise 4: Markdown Generation

Create a Markdown report about your programming skills.

Requirements:

1. Add a main heading.
2. Add a personal details section.
3. Add a skills list.
4. Add a learning goals section.
5. Add a summary.

### Exercise 5: Prompt Engineering Challenge

Write a prompt for an AI resume extraction application.

Extract:

- Candidate name.
- Email.
- Phone number.
- Skills.
- Experience.
- Education.

Requirements:

1. Return JSON only.
2. Use exact field names.
3. Use arrays for skills.
4. Use a number for experience years.
5. Use `null` for missing information.
6. Never invent missing details.

---

## 13. Interview Questions and Answers

### Q1. What is Structured Output?

**Answer:** Structured Output instructs AI to return information in a predefined format such as JSON, XML, or Markdown so that applications can process it.

### Q2. What is JSON?

**Answer:** JSON stands for JavaScript Object Notation. It is a lightweight, language-independent data format used to store and exchange information.

### Q3. What are the data types supported by JSON?

**Answer:**

1. String.
2. Number.
3. Boolean.
4. Array.
5. Object.
6. Null.

### Q4. What is XML?

**Answer:** XML stands for Extensible Markup Language. It is a markup language used to store and transport structured information using tags.

### Q5. What is Markdown?

**Answer:** Markdown is a lightweight markup language used to format text using simple symbols. It is commonly used for documentation and GitHub README files.

### Q6. What is the difference between JSON and XML?

**Answer:**

- JSON represents information using keys and values.
- XML represents information using tags and elements.
- JSON is commonly used in modern APIs.
- XML is used in document-oriented and XML-based integrations.

### Q7. Why is Structured Output important?

**Answer:** It makes AI responses predictable and easier for applications to parse, validate, store, and process.

### Q8. What is the difference between `json.dumps()` and `json.loads()`?

**Answer:**

- `json.dumps()` converts Python objects into JSON strings.
- `json.loads()` converts JSON strings into Python objects.

### Q9. What is JSON validation?

**Answer:** JSON validation checks whether JSON is syntactically valid and follows the expected structure and data types.

### Q10. What is the difference between syntax validation and schema validation?

**Answer:**

- Syntax validation checks JSON grammar.
- Schema validation checks required fields, data types, and constraints.

### Q11. Does requesting JSON guarantee valid JSON output?

**Answer:** No. Developers should use parsing, validation, and constrained output features where available.

### Q12. What is constrained structured output?

**Answer:** It is an API capability that restricts model responses to a specified structure or schema, depending on supported features.

### Q13. Why should developers validate AI-generated JSON?

**Answer:** AI can generate missing fields, incorrect types, invalid values, or inaccurate information. Validation helps prevent malformed data from entering applications.

### Q14. Which format is suitable for RAG applications?

**Answer:** JSON is useful for machine-readable answers with predictable fields. Markdown is useful for human-readable responses. The choice depends on the application's requirements.

---

## 14. Lesson Summary

In this lesson, we learned:

- What Structured Output is.
- Why Structured Output is important.
- What JSON is.
- JSON data types and rules.
- What XML is.
- XML elements and attributes.
- What Markdown is.
- Differences between JSON, XML, and Markdown.
- How to instruct AI to generate structured responses.
- How to generate JSON using Python.
- How to parse JSON.
- How to generate XML and Markdown.
- JSON syntax and schema validation.
- Structured Output in real-world LLM applications.
- Prompt-based formatting versus constrained structured output.
- Practical exercises.
- Interview questions and answers.

### Important Concepts

| Concept | Meaning |
|---|---|
| Structured Output | Predefined response format |
| JSON | Key-value data format |
| XML | Tag-based markup language |
| Markdown | Lightweight text formatting language |
| `json.dumps()` | Python object to JSON string |
| `json.loads()` | JSON string to Python object |
| JSON Validation | Checks JSON syntax and expected structure |
| Schema Validation | Checks fields, types, and constraints |
| Constrained Output | API-supported output restrictions |

---

## 15. Next Lesson

# Lesson 8: Prompt Optimization and Debugging

Topics:

1. What is Prompt Optimization?
2. Why do prompts need optimization?
3. What is Prompt Debugging?
4. Common prompt failures.
5. How to identify weak prompts.
6. How to improve prompts step by step.
7. A/B testing prompts.
8. Iterative prompt improvement.
9. Token efficiency and prompt length.
10. Practical developer applications.
11. Python implementation.
12. Practical exercises.
13. Interview questions and answers.

**End of Lesson 7**