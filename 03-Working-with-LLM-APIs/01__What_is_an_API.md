# Module 3 – Working with LLM APIs

# Lesson 1 – What is an API?

## 1. Introduction

API stands for **Application Programming Interface**.

An API is a way for two different software applications to communicate with each other and exchange information.

In simple words:

An API acts as a bridge between two software applications, allowing them to communicate without needing to know how each other works internally.

### Example

Imagine you are developing a Python application and want to get weather information.

Your Python application does not have its own weather database.

Instead, it can communicate with a weather service using an API.

The API receives your request, gets the required information from the server, and returns the result to your Python application.

---

## 2. Full Form of API

API = Application Programming Interface

Let's understand each word:

- **Application:** A software program.
- **Programming:** Instructions written by developers.
- **Interface:** A way for two systems to communicate.

Together, an API provides a defined interface through which software applications can communicate.

---

## 3. Real-World Example: Restaurant

We can understand APIs using a restaurant example.

Imagine visiting a restaurant.

There are three important things:

1. Customer
2. Waiter
3. Kitchen

### How does it work?

1. You look at the menu.
2. You tell the waiter what food you want.
3. The waiter communicates your order to the kitchen.
4. The kitchen prepares your food.
5. The waiter brings your food.

### Restaurant vs API

| Restaurant | Software |
|---|---|
| Customer | Python application |
| Waiter | API |
| Kitchen | Server / External service |
| Food order | API request |
| Prepared food | API response |

**Important:** The waiter acts like an API because the waiter provides a communication interface between the customer and the kitchen.

Similarly, an API provides a communication interface between two software applications.

---

## 4. How Does an API Work?

Let's understand the technical workflow.

Suppose we want to get weather information for Bhubaneswar.

Our Python application sends a request to a weather API.

The API receives the request and the server processes it.

Finally, the server returns a response.

### Four Main Steps

**Step 1 – Client**

The client is the application that sends a request.

Example: Your Python application.

**Step 2 – Request**

The client sends a request to an API.

Example:

"I want weather information for Bhubaneswar."

**Step 3 – Processing**

The server receives the request and performs the required operation.

**Step 4 – Response**

The API returns the requested information.

Example:

```json
{
    "city": "Bhubaneswar",
    "temperature": 28,
    "condition": "Cloudy"
}
```

This is an illustrative response, not actual live weather data.

Your Python application can now read and use this information.

### API Communication Flow

```text
Python Application
       |
       | Request
       v
      API
       |
       v
External Server
       |
       | Processes Request
       v
    Response
       |
       v
Python Application
```

---

## 5. Important API Terminology

Before working with APIs, we should understand some important terms.

### 5.1 API

Application Programming Interface.

It provides a defined way for software applications to communicate.

### 5.2 Client

A client is an application that sends a request to an API.

Example:
- Python application
- Web application
- Mobile application

### 5.3 Server

A server is a computer or software system that receives requests and processes them.

Example:

A weather service server processes requests for weather information.

### 5.4 Request

A request is a message sent from a client to an API.

Example:

Requesting weather information for Bhubaneswar.

### 5.5 Response

A response is the message returned by an API after processing a request.

Example:

```json
{
    "temperature": 28,
    "condition": "Cloudy"
}
```

### 5.6 Endpoint

An endpoint is a specific URL or address where an API can be accessed.

Example:

```text
https://api.example.com/weather
```

This is an illustrative URL, not a real weather API.

### 5.7 Authentication

Authentication is the process of verifying the identity of a user or application.

Some APIs require an API key or another authentication method before allowing access.

We will study API keys and authentication in Lesson 3.

### 5.8 Data

Data is the information exchanged between applications.

Examples:
- Text
- Numbers
- User information
- Weather information
- AI-generated responses

---

## 6. Where Are APIs Used in Real-World Development?

APIs are used in almost every modern software application.

### 6.1 Google Maps API

Applications can use Google Maps APIs to integrate:

- Maps
- Locations
- Directions
- Distance calculations

### 6.2 Payment APIs

Payment services such as Stripe provide APIs that applications can use to process online payments.

Examples:
- Accepting payments
- Checking payment status
- Managing transactions

### 6.3 Email APIs

Email APIs allow applications to:

- Send emails
- Read emails
- Manage email messages

### 6.4 Social Media APIs

Social media APIs allow applications to interact with supported platform features.

Examples:
- Retrieve permitted information
- Publish content where supported
- Manage certain account-related operations

### 6.5 LLM APIs

LLM APIs allow applications to communicate with Large Language Models.

Examples:

- Generate text
- Answer questions
- Summarize documents
- Build AI chatbots
- Generate code

We will study LLM APIs in the next lesson.

---

## 7. How Does an API Connect to Our LLM Project?

Our goal in Module 3 is to build a Python chatbot connected to an actual Large Language Model.

For this, we will use the OpenAI API.

Let's understand the workflow.

```text
       User
        |
        | Enters a question
        v
  Python Chatbot
        |
        | Sends API Request
        v
    OpenAI API
        |
        | Communicates with
        | an AI Model
        v
   AI Model Generates
       Response
        |
        | API Response
        v
  Python Chatbot
        |
        v
  Displays Answer
        |
        v
       User
```

### Example

User enters:

```text
What is Python?
```

Our Python application sends this question to an LLM API.

The AI model processes the question and generates an answer.

The API returns the answer to our Python application.

Our application displays the answer to the user.

**Important:** We do not need to train an entire LLM ourselves to use an existing model through its API.

---

## 8. Advantages of APIs

### 1. Reusability

Developers can use existing services instead of building everything from scratch.

### 2. Time Saving

APIs help developers integrate functionality quickly.

### 3. Easy Integration

Different applications can communicate through defined interfaces.

### 4. Scalability

Applications can use external services as their requirements grow, subject to the service's limits and pricing.

### 5. Separation of Responsibilities

Different applications can manage different tasks independently.

For example:

A Python application handles user interaction, while a payment service handles payment processing.

---

## 9. Common API Examples

| API / Service | Purpose |
|---|---|
| OpenAI API | AI model interaction |
| Google Maps API | Maps and location |
| Stripe API | Payment processing |
| Weather API | Weather information |
| Gmail API | Email operations |
| GitHub API | Repository and development operations |

---

## 10. Important Points to Remember

1. API stands for Application Programming Interface.
2. APIs allow different software applications to communicate.
3. A client sends a request.
4. A server processes the request.
5. An API returns a response.
6. An endpoint is a specific address used to access an API.
7. Authentication verifies the identity of an application or user.
8. APIs are widely used in modern software development.
9. LLM APIs allow applications to communicate with AI models.
10. Python can use APIs to build powerful applications.

---

# 11. Interview Questions and Answers

### Q1. What is an API?

**Answer:**

API stands for Application Programming Interface.

It is a defined interface that allows two different software applications to communicate and exchange information.

### Q2. Why do we use APIs?

**Answer:**

We use APIs to connect different applications and services without building every functionality ourselves.

For example, a Python application can use a payment API to process online payments.

### Q3. What is an API client?

**Answer:**

An API client is an application or program that sends requests to an API to access information or perform an operation.

Example: A Python application sending a request to an OpenAI API.

### Q4. What is an API server?

**Answer:**

An API server is a system that receives API requests, processes them, and returns responses to clients.

### Q5. What is an API request?

**Answer:**

An API request is a message sent by a client to an API asking it to retrieve information or perform a specific operation.

### Q6. What is an API response?

**Answer:**

An API response is the information returned by an API after processing a request.

### Q7. What is an API endpoint?

**Answer:**

An API endpoint is a specific URL or address through which a client accesses an API resource or operation.

Example:

```text
https://api.example.com/users
```

### Q8. What is API authentication?

**Answer:**

API authentication is the process of verifying the identity of a client or user before allowing access to protected API functionality.

An API key is one common authentication method.

### Q9. Can Python communicate with external applications using APIs?

**Answer:**

Yes. Python can communicate with external applications using APIs.

Developers commonly use libraries such as `requests` or official SDKs to send API requests and process responses.

### Q10. What is the difference between a client and a server?

**Answer:**

A client sends requests, while a server receives and processes those requests and returns responses.

### Q11. What is the relationship between an API and an LLM?

**Answer:**

An LLM API provides an interface through which applications can communicate with a Large Language Model.

For example, a Python application can send a prompt to an AI model through an API and receive a generated response.

### Q12. Do we need to train an AI model to use an LLM API?

**Answer:**

No. We can use an existing hosted AI model through its API without training the model ourselves.

### Q13. What happens when an API request fails?

**Answer:**

An API may return an error response when a request fails.

Common reasons include:
- Invalid authentication.
- Incorrect endpoint.
- Missing required parameters.
- Rate limits.
- Server problems.

Developers should handle these errors properly in their applications.

---

# 12. Practical Exercise

Try answering these questions in your own words.

1. What is an API?
2. Explain the restaurant example of an API.
3. What is the difference between an API request and response?
4. What is an API endpoint?
5. Why do Python developers use APIs?
6. How can an LLM API help us build an AI chatbot?

### Practical Thinking Task

Imagine you are developing a Python weather application.

Your application needs to display the current temperature of a city.

Explain:

1. Which application acts as the client?
2. What information will the client send?
3. What will the API server do?
4. What information will the API return?

---

# 13. Lesson Summary

In this lesson, we learned:

- What an API is.
- The full form of API.
- How APIs work.
- The restaurant analogy.
- Client and server.
- API requests and responses.
- API endpoints.
- Authentication basics.
- Real-world applications of APIs.
- How APIs connect Python applications to LLMs.

**Final Definition:**

An API (Application Programming Interface) is a defined interface that enables different software applications to communicate with each other and exchange information.

---

# 14. Next Lesson

## Lesson 2 – What is an LLM API?

In the next lesson, we will learn:

1. What is an LLM?
2. What is a Large Language Model?
3. What is an LLM API?
4. How does an LLM API work?
5. How do applications communicate with AI models?
6. What is the difference between an API and an LLM API?
7. OpenAI API introduction.
8. Real-world examples of LLM APIs.
9. How Python connects to an LLM.
10. Interview questions and answers.

**Module 3 Goal:** Build a working AI chatbot using Python and the OpenAI API.