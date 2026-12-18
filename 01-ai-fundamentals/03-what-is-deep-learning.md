# Module 1 – AI and Generative AI Fundamentals

# Lesson 3: What is Deep Learning?

## 1. What is Deep Learning?

Deep Learning (DL) is a branch of Machine Learning that uses artificial neural networks with multiple layers to learn complex patterns from large amounts of data.

In simple words:

Deep Learning teaches computers to recognize complicated patterns by processing examples through multiple layers of a neural network.

## 2. Relationship Between AI, ML and DL

- **Artificial Intelligence (AI):** The broad field of making machines perform tasks that require intelligence.
- **Machine Learning (ML):** A way to build AI systems that learn patterns from data.
- **Deep Learning (DL):** A type of ML that uses multi-layer neural networks.

Relationship:

AI → Machine Learning → Deep Learning

Modern Generative AI systems, including LLMs, commonly use Deep Learning.

## 3. Why Do We Need Deep Learning?

Traditional programming requires developers to write rules for different situations.

For example, identifying cats and dogs using manually written rules is difficult because images can have different lighting, shapes, angles and backgrounds.

Deep Learning learns useful patterns from many examples instead of relying on manually written rules for every possibility.

Applications include:

- Face recognition
- Voice recognition
- Medical image analysis
- Self-driving vehicles
- Image classification
- Language generation

## 4. What is a Neural Network?

A neural network is a computing system loosely inspired by the connections between neurons in the human brain.

It consists of interconnected artificial neurons, also called nodes.

A basic neural network has three main parts:

### A. Input Layer

- Receives the input data.
- Example: An image represented by numerical pixel values.

### B. Hidden Layers

- Process information.
- Learn useful patterns and features.
- Multiple hidden layers allow a network to learn increasingly complex patterns.

### C. Output Layer

- Produces the final prediction.
- Example: Cat or Dog.

## 5. What is an Artificial Neuron?

An artificial neuron is a basic processing unit in a neural network.

It:

1. Receives input values.
2. Applies weights to inputs.
3. Adds a bias.
4. Applies an activation function.
5. Produces an output.

### Important Terms

**Weights:** Numerical values that determine the influence of each input.

**Bias:** An adjustable value that helps shift the neuron's output.

**Activation Function:** A mathematical function that helps a network learn non-linear relationships.

## 6. How Does Deep Learning Learn?

Deep Learning models learn through a training process.

### Step 1: Training Data

Provide examples to the neural network.

Example: Images labeled Cat and Dog.

### Step 2: Forward Propagation

The network processes the input through its layers and generates a prediction.

### Step 3: Loss Calculation

The model's prediction is compared with the correct answer.

A loss function measures the prediction error.

### Step 4: Backpropagation

The network calculates how its internal weights contributed to the error.

### Step 5: Weight Updates

An optimization algorithm adjusts the weights to reduce the loss.

### Step 6: Repeat

The process repeats across many training examples to improve the model.

Important terms:

- **Forward Propagation:** Passing information through the network to make a prediction.
- **Backpropagation:** Calculating how to adjust weights to reduce prediction errors.
- **Loss:** A measurement of prediction error.
- **Training:** The process of learning from examples.

## 7. Machine Learning vs Deep Learning

| Machine Learning | Deep Learning |
|---|---|
| Broad collection of learning techniques | A type of ML |
| Uses different algorithms | Uses multi-layer neural networks |
| May require manual feature selection | Can learn useful features automatically |
| Can work with smaller datasets | Often benefits from large datasets |
| May require less computing power | Often requires more computing power |

Deep Learning is not always better. A simpler ML algorithm can be more efficient for certain problems.

## 8. Applications of Deep Learning

1. **Face Recognition:** Identifying faces in images.
2. **Self-driving Vehicles:** Understanding roads, traffic signs and pedestrians.
3. **Medical Image Analysis:** Finding patterns in medical scans.
4. **Voice Recognition:** Converting spoken words into text.
5. **LLMs:** Processing and generating human language.

## 9. Connection Between Deep Learning, LLMs and RAG

Modern LLMs use Deep Learning and commonly use the Transformer architecture.

A simplified learning path:

Deep Learning → Transformer Architecture → LLMs → LLM Applications

RAG (Retrieval-Augmented Generation) is an application architecture that combines information retrieval with a generative model.

A RAG application retrieves relevant external information and provides it to an LLM as additional context.

Important: RAG is not itself a type of Deep Learning.

## 10. Limitations of Deep Learning

- Often requires large amounts of quality data.
- Can require expensive computing hardware.
- Training large models can take considerable time.
- Model decisions can be difficult to explain.
- Can suffer from overfitting.

## 11. Important Interview Questions and Answers

### Q1. What is Deep Learning?

Deep Learning is a subset of Machine Learning that uses multi-layer artificial neural networks to learn complex patterns from data.

### Q2. What is a neural network?

A neural network is a computing system made of interconnected artificial neurons that process information and learn patterns.

### Q3. What are the three main layers of a neural network?

- Input layer
- Hidden layer
- Output layer

### Q4. What is an artificial neuron?

An artificial neuron is a processing unit that receives inputs, applies weights and bias, uses an activation function, and produces an output.

### Q5. What is backpropagation?

Backpropagation is the process of calculating how the network's weights contributed to prediction errors so that they can be adjusted.

### Q6. What is the difference between Machine Learning and Deep Learning?

Machine Learning includes many approaches to learning from data. Deep Learning is a subset of Machine Learning that uses multi-layer neural networks.

### Q7. Why is Deep Learning useful for image recognition?

It can learn useful visual patterns from examples, such as edges, shapes, textures and more complex image features.

### Q8. Are LLMs related to Deep Learning?

Yes. Modern LLMs use Deep Learning models, commonly based on the Transformer architecture.

### Q9. Is RAG a Deep Learning model?

No. RAG is an application architecture that retrieves external information and supplies it to a generative model.

## 12. Lesson 3 Summary

- Deep Learning is a subset of Machine Learning.
- It uses artificial neural networks with multiple layers.
- Neural networks have input, hidden and output layers.
- Artificial neurons use weights, bias and activation functions.
- Forward propagation generates predictions.
- Backpropagation helps adjust weights and reduce errors.
- Modern LLMs use Deep Learning techniques.
- RAG combines retrieval with a generative model.

## 13. Learning Checklist

- [ ] Understand what Deep Learning is.
- [ ] Understand the relationship between AI, ML and DL.
- [ ] Understand neural networks.
- [ ] Understand input, hidden and output layers.
- [ ] Understand artificial neurons.
- [ ] Understand forward propagation.
- [ ] Understand backpropagation.
- [ ] Understand the connection between DL, LLMs and RAG.
- [ ] Complete the Lesson 3 quiz.

## 14. Next Lesson

**Module 1 – Lesson 4: What is Generative AI?**

In the next lesson, we will learn:

- What Generative AI means.
- Traditional AI vs Generative AI.
- How Generative AI creates new content.
- Examples of text, image, audio and code generation.
- How ChatGPT works at a high level.

---