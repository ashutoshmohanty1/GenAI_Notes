# Lesson 3 – API Keys and Authentication

## Module 3: Working with LLM APIs

## 1. What is an API Key?

An **API Key** is a secret code used to identify and authenticate an application when it connects to an API.

Think of an API key like a hotel key card:

- The key card identifies your access.
- The hotel checks whether the card is valid.
- If valid, you can access the permitted areas.
- If invalid, access is rejected.

Similarly, when our Python application connects to an LLM API, it sends an API key so the provider can verify the request.

Example:

```text
OPENAI_API_KEY=your_secret_api_key
```

This is an example variable name and placeholder, not a real API key.

## 2. Why Do APIs Need Authentication?

Authentication helps an API provider:

1. Identify which application or project is making a request.
2. Protect the API from unauthorized access.
3. Track API usage.
4. Apply usage limits.
5. Manage billing.
6. Control access to resources.

Without authentication, unauthorized people could potentially use your API account.

## 3. What is Authentication?

**Authentication** is the process of verifying identity.

In simple English:

Authentication answers:

**"Who are you?"**

Example:

When your Python application sends an API key, the API provider checks whether the key is valid.

### Authentication workflow

```text
Python Application
       |
       | API Request + API Key
       v
    API Server
       |
       | Validate API Key
       v
 Is the key valid?
       |
   +---+---+
   |       |
  Yes      No
   |       |
Process   Reject
Request   Request
```

## 4. What is a Secret API Key?

A secret API key is a private credential that must not be exposed publicly.

Example of a fake key:

```text
sk-example1234567890abcdef
```

Never use this example as a real key.

### What happens if someone steals your API key?

They may be able to make API requests using your account, depending on the key's permissions.

Possible consequences:

- Unexpected API usage.
- Unexpected charges.
- Unauthorized access to permitted resources.

### What should you do if your key is exposed?

1. Revoke or delete the compromised key.
2. Generate a new key.
3. Update your application's configuration.
4. Check your API usage for suspicious activity.

## 5. How Does an API Key Travel in an HTTP Request?

API keys are commonly sent through an HTTP authorization header.

Example:

```http
Authorization: Bearer YOUR_API_KEY
```

Here:

- `Authorization` is the HTTP header name.
- `Bearer` identifies the authentication scheme.
- `YOUR_API_KEY` represents the secret credential.

Illustrative request:

```http
POST /v1/responses HTTP/1.1
Host: api.openai.com
Content-Type: application/json
Authorization: Bearer YOUR_API_KEY
```

The actual API request also contains a request body.

**Important:** Always use HTTPS so credentials are protected while traveling over the network.

## 6. What is an Environment Variable?

An **environment variable** is a value stored outside your Python source code and made available to your application through its environment.

Why use it?

Because secret information should not be directly written into your Python files.

### Bad practice: Hardcoding an API key

```python
api_key = "sk-your-secret-key"
```

Problems:

- Someone reading your source code can see the key.
- You might accidentally upload it to GitHub.
- Sharing your code could expose your credentials.

### Better practice: Read an environment variable

```python
import os

api_key = os.getenv("OPENAI_API_KEY")

print("API key available:", bool(api_key))
```

`os.getenv()` reads an environment variable.

`bool(api_key)` checks whether a value exists without printing the secret itself.

## 7. What is a .env File?

A `.env` file is a convenient way to store environment variables for local development.

Example project structure:

```text
my_ai_project/
│
├── main.py
├── .env
├── .gitignore
└── requirements.txt
```

### Step 1: Create a .env file

```env
OPENAI_API_KEY=your_actual_api_key
```

Replace the placeholder with your own key locally. Never share the file publicly.

### Step 2: Install python-dotenv

```powershell
pip install python-dotenv
```

### Step 3: Load the environment variable in Python

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv("OPENAI_API_KEY")

if api_key:
    print("API key loaded successfully!")
else:
    print("API key not found!")
```

### Explanation

- `import os`: Imports Python's operating-system utilities.
- `from dotenv import load_dotenv`: Imports the function that reads a `.env` file.
- `load_dotenv()`: Loads values from the `.env` file.
- `os.getenv()`: Reads the requested environment variable.
- `if api_key`: Checks whether the key was found.

Never print the actual API key.

## 8. What is .gitignore?

`.gitignore` is a file that tells Git which files and folders it should normally ignore.

Example:

```gitignore
.env
.env.*
!.env.example
__pycache__/
*.pyc
.venv/
```

This helps prevent accidental commits of local secrets and unnecessary Python files.

**Important:** `.gitignore` does not remove a secret that has already been committed or pushed. If a key is exposed, revoke it immediately.

## 9. How to Create an OpenAI API Key

General steps:

1. Sign in to the OpenAI Developer Platform.
2. Select or create an API project.
3. Open the project's settings.
4. Go to API Keys.
5. Select Create new secret key.
6. Give the key a name.
7. Choose suitable permissions.
8. Create the key and copy it securely.

The full secret key is shown when it is created. Store it safely because you may not be able to view the same secret again.

Official documentation:

- API quickstart: https://platform.openai.com/docs/quickstart
- API key safety: https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety
- Managing API keys: https://help.openai.com/en/articles/8867743-assign-api-key-permissions

## 10. ChatGPT Subscription vs API Billing

ChatGPT subscriptions and API usage are separate services with separate billing.

For example:

- Using ChatGPT through its website is ChatGPT product usage.
- Calling an LLM through your Python application using the API is API usage.

API usage may incur separate charges according to the applicable pricing and usage.

Pricing information:

https://openai.com/api/pricing/

## 11. Authentication vs Authorization

These two terms are related but different.

| Authentication | Authorization |
|---|---|
| Verifies identity | Checks permissions |
| Who are you? | What can you access? |
| Checks credentials | Checks allowed actions |
| Example: Validate API key | Example: Check whether key can use an endpoint |

### Easy example

Imagine entering an office:

- Authentication: Your ID card confirms who you are.
- Authorization: Your access permissions determine which rooms you can enter.

## 12. API Key Permissions

API keys may support different permission levels.

Common categories include:

- **All:** Allows all supported actions.
- **Restricted:** Allows only selected actions.
- **Read only:** Allows read operations where supported.

Use the minimum permissions your application needs. This is called the **principle of least privilege**.

## 13. What is Key Rotation?

Key rotation means replacing an old API key with a new one.

Typical process:

1. Create a replacement key.
2. Update your application's environment variable.
3. Test your application using the new key.
4. Revoke the old key when it is no longer needed.

Regular rotation and immediate replacement of exposed keys help improve security.

## 14. Common Authentication Errors

| Status Code | Meaning | Possible Reason |
|---|---|---|
| 401 | Unauthorized | Missing or invalid API key |
| 403 | Forbidden | Insufficient permission or access denied |
| 429 | Too Many Requests | Rate limit or usage limit reached |

These status codes help developers identify what went wrong.

## 15. API Key Security Best Practices

Always follow these rules:

1. Never hardcode API keys in source code.
2. Never upload `.env` files to GitHub.
3. Never share your secret API key.
4. Use environment variables or a secrets manager.
5. Use restricted permissions when possible.
6. Revoke exposed keys immediately.
7. Monitor API usage and spending.
8. Use HTTPS for API requests.
9. Never expose secret keys in frontend or mobile application code.
10. Use separate keys for different applications or environments when practical.

## 16. Practical: Windows PowerShell

You are working with Python on Windows, so here are two ways to set an environment variable.

### Method A: Set a variable for the current PowerShell session

```powershell
$env:OPENAI_API_KEY="your_actual_api_key"
```

Then check it using Python:

```python
import os

api_key = os.getenv("OPENAI_API_KEY")

print("API key available:", bool(api_key))
```

This PowerShell environment variable is available to processes started from that session.

### Method B: Use a .env file

Install the package:

```powershell
pip install python-dotenv
```

Create `.env`:

```env
OPENAI_API_KEY=your_actual_api_key
```

Create `api_key_test.py`:

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv("OPENAI_API_KEY")

if api_key:
    print("API key is available.")
else:
    print("API key is missing.")
```

Run:

```powershell
python api_key_test.py
```

Expected output when the key is configured:

```text
API key is available.
```

## 17. Important Technical Terms

| Term | Meaning |
|---|---|
| API Key | Credential used to identify an application or project |
| Secret Key | Private credential that must be protected |
| Authentication | Verifying identity |
| Authorization | Checking permissions |
| Environment Variable | Value stored outside source code |
| `.env` | Local file containing environment variables |
| `python-dotenv` | Python package for loading `.env` files |
| `.gitignore` | Tells Git which files to ignore |
| Bearer Token | Credential sent using the Bearer authorization scheme |
| Key Rotation | Replacing an old key with a new key |
| Least Privilege | Giving only the permissions required |
| HTTPS | Secure HTTP communication |

## 18. Interview Questions and Answers

### Q1. What is an API key?

An API key is a credential used to identify and authenticate an application when it accesses an API.

### Q2. Why do APIs require authentication?

To protect resources, identify applications, control access, track usage, and manage billing.

### Q3. What is authentication?

Authentication is the process of verifying the identity of an application or user.

### Q4. What is authorization?

Authorization determines which resources or operations an authenticated identity is allowed to access.

### Q5. What is the difference between authentication and authorization?

Authentication verifies who you are. Authorization determines what you are allowed to do.

### Q6. Why should we not hardcode API keys?

Hardcoded keys can accidentally be exposed through source code, shared repositories, or logs.

### Q7. What is an environment variable?

An environment variable is a value stored outside source code and made available to an application through its environment.

### Q8. What is a .env file?

A `.env` file stores environment variables, commonly used for local development configuration and secrets.

### Q9. What is python-dotenv?

It is a Python package that helps load environment variables from a `.env` file.

### Q10. What is the purpose of .gitignore?

It tells Git which files and folders should normally be excluded from version control.

### Q11. What does Bearer mean in an Authorization header?

Bearer identifies an authentication scheme in which the credential is sent with the request.

### Q12. What is key rotation?

Key rotation is the process of replacing an existing API key with a new one and retiring the old key.

### Q13. What is the difference between 401 and 403?

401 generally indicates missing or invalid authentication. 403 means access is forbidden, often because the authenticated identity lacks permission.

### Q14. What should you do if your API key is accidentally uploaded to GitHub?

Immediately revoke the exposed key, create a replacement, update the application, and check API usage for suspicious activity.

### Q15. Is ChatGPT subscription billing the same as API billing?

No. ChatGPT subscription billing and API usage billing are separate.

## 19. Practice Exercises

Try these exercises yourself.

### Exercise 1: Understand API Keys

Explain in your own words:

- What is an API key?
- Why does an API need it?
- What can happen if someone steals it?

### Exercise 2: Authentication vs Authorization

Explain the difference between authentication and authorization using a real-world example.

### Exercise 3: Environment Variables

Write a Python program that reads an environment variable named `OPENAI_API_KEY`.

### Exercise 4: Create an API Key Checker

Create a file named:

```text
api_key_test.py
```

Your program should:

1. Load the `.env` file.
2. Read `OPENAI_API_KEY`.
3. Check whether the key exists.
4. Display a success or error message.
5. Never print the actual key.

### Exercise 5: Security Scenario

Imagine you accidentally uploaded your `.env` file to GitHub.

Write down the steps you should take to protect your account.

## 20. Lesson 3 – Key Takeaways

After completing this lesson, you should understand:

- What an API key is.
- Why APIs require authentication.
- The difference between authentication and authorization.
- How API keys are sent in HTTP requests.
- What environment variables are.
- How `.env` files work.
- How to use `python-dotenv`.
- Why `.gitignore` is important.
- How to protect API keys.
- How to identify common authentication errors.
- How to create and rotate API keys safely.

## 21. What Comes Next?

# Lesson 4 – HTTP Requests and Responses

In the next lesson, we will learn how Python communicates with APIs through HTTP.

Topics:

1. What is HTTP?
2. What is HTTPS?
3. What is an HTTP request?
4. What is an HTTP response?
5. HTTP methods: GET, POST, PUT, PATCH, DELETE.
6. HTTP headers.
7. Request body.
8. HTTP status codes.
9. JSON data.
10. Using Python's `requests` library.
11. Practical HTTP request examples.
12. Interview questions with answers.

**Goal:** Understand how Python sends requests to an API and receives responses before connecting to a real LLM API.