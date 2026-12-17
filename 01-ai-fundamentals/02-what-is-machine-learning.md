# Lesson 02 – What is Machine Learning (ML)?

## 1. What is Machine Learning?

Machine Learning (ML) is a branch of Artificial Intelligence that allows computers to learn patterns from data and make predictions or decisions without explicitly programming every rule manually.

### Simple Example

Consider an email spam detection system.

Instead of writing rules for every possible spam email, we provide thousands of examples of spam and non-spam emails.

The model learns patterns from the examples and predicts whether a new email is spam.

## 2. Why Do We Need Machine Learning?

Machine Learning is useful when problems are too complex to solve effectively using manually written rules.

### Real-world applications

1. Spam detection.
2. Fraud detection.
3. Weather prediction.
4. Product recommendations.
5. Medical image analysis.
6. Face recognition.
7. Customer segmentation.

## 3. How Does Machine Learning Work?

A typical Machine Learning workflow:

1. Data Collection – Collect the required data.
2. Data Preparation – Clean and organize the data.
3. Feature Selection – Select useful input variables.
4. Model Selection – Choose a suitable algorithm.
5. Model Training – Allow the algorithm to learn patterns.
6. Model Evaluation – Check how well the model performs.
7. Prediction – Use the trained model on new data.

![How Machine Learning Works](./images/ml-works.jpg)

## 4. Important Machine Learning Terminology

| Term | Meaning |
|---|---|
| Dataset | Collection of data |
| Features | Input information used for predictions |
| Label | Correct answer associated with training data |
| Algorithm | Mathematical method used to learn patterns |
| Model | Trained system that represents learned patterns |
| Training | Learning from data |
| Testing | Evaluating performance on unseen data |
| Prediction | Output produced by a model |
| Accuracy | Measure of prediction correctness |
| Parameters | Internal values learned by a model |

### Features and Labels Example

For house price prediction:

Features:
- House size.
- Number of bedrooms.
- Location.
- Age of property.

Label:
- House price.

## 5. Three Main Types of Machine Learning

There are three major learning approaches:

1. Supervised Learning.
2. Unsupervised Learning.
3. Reinforcement Learning.

---

## 6. Supervised Learning

### Definition

Supervised Learning is a type of Machine Learning in which a model learns from labeled training data.

Labeled data means that the input examples already contain their correct answers.

### Simple Example

Imagine teaching a child to identify fruits.

- Show an apple and say Apple.
- Show a banana and say Banana.
- Show an orange and say Orange.

After seeing many examples, the child learns to identify fruits.

Machine Learning works similarly using mathematical algorithms.

### How It Works

1. Collect labeled training data.
2. Provide input features and correct labels.
3. The algorithm learns patterns.
4. The trained model receives new input.
5. The model predicts the output.

### Example: Spam Detection

| Email | Label |
|---|---|
| Win a free prize | Spam |
| Meeting tomorrow | Not Spam |
| Claim your reward | Spam |
| Project report attached | Not Spam |

The model learns from these examples and predicts whether new emails are spam.

### Two Types of Supervised Learning

#### A. Classification

Classification predicts a category or class.

Examples:
- Spam or Not Spam.
- Cat or Dog.
- Fraud or Not Fraud.
- Positive or Negative review.

#### B. Regression

Regression predicts a numerical value.

Examples:
- House price prediction.
- Temperature prediction.
- Sales prediction.
- Salary prediction.

**Remember:**
- Classification = Category.
- Regression = Numerical value.

---

## 7. Unsupervised Learning

### Definition

Unsupervised Learning is a type of Machine Learning in which a model discovers patterns, structures, or groups in data without predefined labels.

### Simple Example

Imagine an online shopping website with 1,000 customers.

The website has customer purchasing information but does not know which customers belong to which groups.

We provide the data to an algorithm.

The algorithm discovers similarities and creates groups.

For example:

- Group 1: Customers who spend less.
- Group 2: Customers who spend more.

The algorithm discovers these groups without receiving predefined group labels.

### How It Works

1. Collect unlabeled data.
2. Provide the data to an algorithm.
3. The algorithm analyzes similarities and patterns.
4. The model discovers groups or relationships.
5. We analyze the discovered results.

### Important Technique: Clustering

Clustering means grouping similar data points together.

Applications:
- Customer segmentation.
- Grouping similar documents.
- Grouping similar products.
- Discovering unusual patterns.

**Remember:** Unsupervised Learning receives data, but it does not receive predefined correct answers for each example.

---

## 8. Reinforcement Learning

### Definition

Reinforcement Learning is a learning approach where an agent interacts with an environment and learns through rewards and penalties.

### Simple Example: Robot in a Maze

Imagine a robot learning to reach a destination inside a maze.

Initially, the robot does not know which direction to move.

It tries different actions:

- Move forward.
- Move backward.
- Turn left.
- Turn right.

It receives feedback:

- Reaching the destination: +10 reward.
- Hitting an obstacle: -5 penalty.
- Wasting a step: -1 penalty.

After many attempts, the robot learns a strategy to reach the destination efficiently.

### Five Important Terms

| Term | Meaning | Example |
|---|---|---|
| Agent | Learner or decision-maker | Robot |
| Environment | Where the agent operates | Maze |
| Action | What the agent does | Move left |
| Reward | Feedback received | +10 points |
| Policy | Strategy for selecting actions | Route selection |

### How It Works

1. Agent observes the environment.
2. Agent selects an action.
3. Environment responds.
4. Agent receives a reward or penalty.
5. Agent learns from the experience.
6. The process repeats.

### Applications

- Robotics.
- Game-playing systems.
- Autonomous control.
- Resource optimization.

**Remember:** Reinforcement Learning focuses on learning actions that maximize long-term rewards.

---

## 9. Comparison of the Three Learning Approaches

| Feature | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Learning approach | Labeled examples | Unlabeled data | Interaction and feedback |
| Correct labels | Yes | No | Not in the usual labeled-dataset sense |
| Feedback | Correct answers | No predefined labels | Rewards and penalties |
| Main objective | Predict | Discover patterns | Maximize rewards |
| Example | Spam detection | Customer grouping | Game-playing robot |

### Easy Way to Remember

- Supervised = Learning with a teacher.
- Unsupervised = Discovering patterns independently.
- Reinforcement = Learning through trial and error with rewards.

---

## 10. Training and Testing

### Training

Training is the process of teaching a model using data.

### Testing

Testing is the process of evaluating the trained model using unseen data.

A common starting split is:

- 80% Training data.
- 20% Testing data.

The exact split depends on the problem and dataset.

## 11. Overfitting and Underfitting

### Overfitting

Overfitting happens when a model learns the training data too closely, including noise and unnecessary details.

It may perform well on training data but poorly on unseen data.

### Underfitting

Underfitting happens when a model fails to learn important patterns from the data.

It performs poorly even on training data.

### Good Fit

A good model learns useful patterns and performs well on unseen data.

![Example of Overfit | goodfit | underfit](./images/under-good-over_fitExample.png)

---

## 12. Python Example

This is a simple mathematical prediction example.

```python
# House sizes in square feet
sizes = [500, 800, 1000, 1200, 1500]

# Prices in lakh rupees
prices = [20, 32, 40, 48, 60]

# Simple prediction formula
def predict_price(size):
    return size * 0.04

new_house_size = 1100

predicted_price = predict_price(new_house_size)

print("House Size:", new_house_size)
print("Predicted Price:", predicted_price, "lakh")
```

Output:

```text
House Size: 1100
Predicted Price: 44.0 lakh
```

Note: This example uses a manually supplied formula. It demonstrates prediction but does not train an ML model. A real Linear Regression model would learn its parameters from training data.

---

## 13. Connection Between ML, LLMs and RAG

Understanding Machine Learning is important for learning modern AI applications.

Conceptual relationship:

```text
Artificial Intelligence (AI)
          |
    Machine Learning (ML)
          |
     Deep Learning (DL)
          |
   Transformer Architecture
          |
  Large Language Models (LLMs)
          |
   LLM Applications and RAG
```

Important clarification:

- Machine Learning teaches us how models learn.
- Deep Learning uses neural networks.
- LLMs use deep learning to process and generate language.
- RAG combines retrieval systems with generative models.

RAG is an application architecture, not a Machine Learning model itself.

---

## 14. Interview Questions and Answers

**Q1. What is Machine Learning?**

Answer: Machine Learning is a branch of AI that allows computers to learn patterns from data and make predictions without explicitly programming every rule.

**Q2. What are the three types of Machine Learning?**

Answer:
1. Supervised Learning.
2. Unsupervised Learning.
3. Reinforcement Learning.

**Q3. What is Supervised Learning?**

Answer: Supervised Learning uses labeled training data containing inputs and their correct answers to teach a model.

**Q4. What is Unsupervised Learning?**

Answer: Unsupervised Learning discovers patterns and groups in data without predefined labels.

**Q5. What is Reinforcement Learning?**

Answer: Reinforcement Learning trains an agent through interactions with an environment and rewards or penalties.

**Q6. What is the difference between Classification and Regression?**

Answer:
- Classification predicts categories.
- Regression predicts numerical values.

**Q7. What is Overfitting?**

Answer: Overfitting occurs when a model learns training-specific details too closely and performs poorly on unseen data.

**Q8. What is Underfitting?**

Answer: Underfitting occurs when a model fails to learn important patterns from the training data.

**Q9. What is the difference between Training and Testing?**

Answer:
- Training teaches the model.
- Testing evaluates the model on unseen data.

**Q10. What is a Feature?**

Answer: A feature is an input variable used by a Machine Learning model to make predictions.

**Q11. What is a Label?**

Answer: A label is the correct target answer associated with a training example in supervised learning.

**Q12. Is ChatGPT related to Machine Learning?**

Answer: Yes. ChatGPT uses a Large Language Model built using Deep Learning techniques, which are part of Machine Learning.

---

## 15. Lesson Completion Checklist

- [x] Understand Machine Learning.
- [x] Understand why ML is needed.
- [x] Learn the ML workflow.
- [x] Understand Features and Labels.
- [x] Understand Supervised Learning.
- [x] Understand Unsupervised Learning.
- [x] Understand Reinforcement Learning.
- [x] Learn Classification and Regression.
- [x] Understand Training and Testing.
- [x] Learn Overfitting and Underfitting.
- [x] Practice Python prediction.

**Next Lesson:** Lesson 03 – What is Deep Learning (DL)?

---

*End of Lesson 02 – What is Machine Learning?*
