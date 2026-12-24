# Lesson 4 – HTTP Requests and Responses

## Module 3: Working with LLM APIs

## 1. What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

HTTP is a communication protocol that allows two systems to exchange information over a network.

For example:

When your Python application wants to communicate with an API:

1. Python sends a request.
2. The API server receives the request.
3. The server processes it.
4. The server sends a response.
5. Python receives and handles the response.

HTTP defines the rules for this communication.

## 2. What is HTTPS?

HTTPS stands for **Hypertext Transfer Protocol Secure**.

It is the secure version of HTTP. HTTPS uses TLS encryption to protect communication between a client and server.

| HTTP | HTTPS |
|---|---|
| Communication is not encrypted by HTTP itself | Communication is encrypted using TLS |
| Less secure | More secure |
| Uses `http://` | Uses `https://` |
| Avoid for sensitive credentials | Use for API credentials |

Example:

```text
http://example.com
https://example.com
```

**Important:** Always use HTTPS when sending API keys or other sensitive information.

## 3. What is an HTTP Request?

An HTTP request is a message sent by a client to a server asking it to perform an operation or provide information.

For example:

Your Python application sends:

```text
Explain Python in simple English.
```

The API server receives and processes the request.

An HTTP request commonly contains four important parts:

1. Method
2. URL
3. Headers
4. Body

### A. HTTP Method

An HTTP method tells the server what kind of operation the client wants to perform.

Examples:

- GET – Retrieve information.
- POST – Submit information or create something.
- PUT – Replace an existing resource.
- PATCH – Partially update a resource.
- DELETE – Delete a resource.

### B. URL

URL stands for Uniform Resource Locator.

It identifies the resource or endpoint where the request should go.

Example:

```text
https://api.example.com/users
```

Parts:

- `https://` – Protocol.
- `api.example.com` – Server domain.
- `/users` – Endpoint path.

### C. Headers

Headers provide additional information about an HTTP request.

Example:

```http
Content-Type: application/json
Authorization: Bearer YOUR_API_KEY
```

Explanation:

- `Content-Type` tells the server the format of the request body.
- `Authorization` provides authentication credentials.

### D. Request Body

The request body contains the data you want to send to the server.

Example:

```json
{
    "message": "Explain Python in simple English"
}
```

This is JSON data.

## 4. What is an HTTP Response?

An HTTP response is the message returned by a server after processing a request.

Example:

The Python application sends:

```text
Explain Python in simple English.
```

The server responds:

```text
Python is a programming language known for its simple syntax.
```

An HTTP response commonly contains three parts:

1. Status code
2. Headers
3. Body

### A. Status Code

A status code tells us whether the request was successful or whether something went wrong.

Common HTTP status codes:

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

### B. Response Headers

Response headers provide additional information about the response.

Example:

```http
Content-Type: application/json
```

This tells the client that the response body contains JSON data.

### C. Response Body

The response body contains the actual information returned by the server.

Example:

```json
{
    "status": "success",
    "message": "Python is easy to learn."
}
```

## 5. Complete HTTP Communication Flow

```text
Python Application (Client)
          |
          | HTTP Request
          | Method + URL + Headers + Body
          v
       API Server
          |
          | Processes Request
          |
          v
       API Server
          |
          | HTTP Response
          | Status Code + Headers + Body
          v
Python Application (Client)
```

This is the fundamental communication pattern behind APIs, including LLM APIs.

## 6. What is the Python requests Library?

`requests` is a Python library that makes it easier to send HTTP requests and handle responses.

It supports methods such as GET, POST, PUT, PATCH, and DELETE.

### Step 1: Install requests

Open PowerShell:

```powershell
pip install requests
```

### Step 2: Create a Python file

```text
http_practice.py
```

### Step 3: Write the code

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

response = requests.get(url)

print("Status Code:", response.status_code)

print("Response Body:")
print(response.json())
```

### Step 4: Run the file

```powershell
python http_practice.py
```

Expected output will contain:

```text
Status Code: 200

Response Body:
{
    'userId': 1,
    'id': 1,
    'title': '...',
    'body': '...'
}
```

The title and body contain sample post data from the test API.

## 7. Understanding the Python Code

### Line 1

```python
import requests
```

Imports the requests library.

### Line 2

```python
url = "https://jsonplaceholder.typicode.com/posts/1"
```

Stores the API endpoint in a variable.

### Line 3

```python
response = requests.get(url)
```

Sends an HTTP GET request to the API.

### Line 4

```python
print(response.status_code)
```

Displays the HTTP status code.

### Line 5

```python
print(response.json())
```

Converts the JSON response into Python data.

For example, a JSON object becomes a Python dictionary.

## 8. Important Methods and Properties in requests

| Code | Purpose |
|---|---|
| `requests.get(url)` | Sends a GET request |
| `requests.post(url)` | Sends a POST request |
| `requests.put(url)` | Sends a PUT request |
| `requests.patch(url)` | Sends a PATCH request |
| `requests.delete(url)` | Sends a DELETE request |
| `response.status_code` | Reads the status code |
| `response.json()` | Parses JSON response |
| `response.text` | Reads response as text |
| `response.headers` | Reads response headers |
| `response.url` | Reads final response URL |

## 9. Important Difference Between response.json() and response.text

### response.json()

```python
data = response.json()
print(data)
```

Parses a JSON response into Python objects.

For example:

JSON:

```json
{
    "name": "Ashu",
    "language": "Python"
}
```

Python representation:

```python
{
    "name": "Ashu",
    "language": "Python"
}
```

You can access individual values:

```python
print(data["name"])
print(data["language"])
```

### response.text

```python
print(response.text)
```

Returns the response body as text.

Use `.json()` when the server returns valid JSON. Use `.text` when you want the response body as text.

## 10. Practical Exercises

Create this folder in your Python project:

```text
E:\ashu\Python\code\HTTP
```

Create a file:

```text
http_practice.py
```

Use the following code:

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

response = requests.get(url)

print("Status Code:", response.status_code)

data = response.json()

print("Title:", data["title"])
print("User ID:", data["userId"])
print("Response Headers:", response.headers)
```

Run:

```powershell
python code/HTTP/http_practice.py
```

### Exercise 1

Print only the HTTP status code.

### Exercise 2

Print only the title from the response.

### Exercise 3

Print only the user ID.

### Exercise 4

Print the response headers.

### Exercise 5

Explain the difference between:

```python
response.json()
```

and

```python
response.text
```

### Exercise 6

Change the endpoint to:

```text
https://jsonplaceholder.typicode.com/posts/2
```

Run the program and observe how the response changes.

## 11. Interview Questions and Answers

### Q1. What is HTTP?

HTTP stands for Hypertext Transfer Protocol. It defines how clients and servers communicate over a network.

### Q2. What is HTTPS?

HTTPS is the secure version of HTTP. It uses TLS to encrypt communication between the client and server.

### Q3. What is an HTTP request?

An HTTP request is a message sent by a client to a server to perform an operation or retrieve information.

### Q4. What is an HTTP response?

An HTTP response is the message returned by the server after processing a request.

### Q5. What are the main parts of an HTTP request?

The main parts are method, URL, headers, and body.

### Q6. What are HTTP headers?

Headers provide additional information about a request or response, such as content type and authentication details.

### Q7. What is an HTTP request body?

The request body contains the data sent from the client to the server.

### Q8. What is an HTTP status code?

A status code is a numeric value returned by the server that indicates the result of a request.

### Q9. What does status code 200 mean?

200 means OK. The request was successfully processed.

### Q10. What does status code 404 mean?

404 means Not Found. The requested resource could not be found.

### Q11. What is the Python requests library?

It is a Python library used to send HTTP requests and handle server responses.

### Q12. What is the difference between response.json() and response.text?

`response.json()` parses a JSON response into Python data structures. `response.text` returns the response body as text.

### Q13. What is an API endpoint?

An API endpoint is a specific URL through which an application accesses an API operation or resource.

### Q14. What is the difference between HTTP and HTTPS?

HTTP does not provide encryption by itself, while HTTPS uses TLS to encrypt communication.

### Q15. Why do we use HTTPS when connecting to an LLM API?

HTTPS protects API requests and sensitive credentials while they travel across the network.

## 12. Lesson 4 – Key Takeaways

After completing this lesson, you should understand:

- What HTTP is.
- What HTTPS is.
- What an HTTP request is.
- What an HTTP response is.
- HTTP methods and their purposes.
- What URLs and API endpoints are.
- What headers and request bodies are.
- What response status codes mean.
- How to install and use Python's requests library.
- How to read JSON responses in Python.
- The difference between `response.json()` and `response.text`.

## 13. What Comes Next?

# Lesson 5 – Using Python with an LLM API

In the next lesson, we will connect Python to an actual LLM API.

Topics:

1. Understanding the OpenAI Python SDK.
2. Installing the OpenAI package.
3. Creating an API client.
4. Loading an API key securely.
5. Sending your first request to an LLM.
6. Selecting a model.
7. Receiving and displaying the AI response.
8. Understanding the complete Python-to-LLM workflow.
9. Troubleshooting common errors.
10. Interview questions with answers.

**Goal:** Build your first Python application that communicates with a real LLM API.