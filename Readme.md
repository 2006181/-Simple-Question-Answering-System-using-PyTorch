# 🤖 Simple Question Answering System using PyTorch

A simple Question Answering System built using **PyTorch** and a basic **Recurrent Neural Network (RNN)**.

This project demonstrates how to build a simple NLP-based Question Answering model from scratch by converting text into numerical representations and training a neural network to predict answers.

## 🚀 Project Overview

The system takes a question as input and predicts an answer based on the vocabulary and Question-Answer dataset used during training.

### Example

```text
Question:
What is the largest planet in our solar system?

Predicted Answer:
Jupiter
```

## 📊 Dataset

The project uses a custom Question-Answer dataset:

```text
100_Unique_QA_Dataset.csv
```

The dataset contains:

* Questions
* Corresponding Answers

## 🧠 Model Architecture

```text
Question
   ↓
Tokenization
   ↓
Vocabulary Creation
   ↓
Words → Numerical Indices
   ↓
Embedding Layer
   ↓
RNN Layer
   ↓
Fully Connected Layer
   ↓
Softmax Probabilities
   ↓
Predicted Answer
```

## 🛠️ Technologies Used

* Python
* PyTorch
* Pandas
* Jupyter Notebook

## 🔍 Project Workflow

### 1. Load the Dataset

The Question-Answer dataset is loaded using Pandas.

```python
df = pd.read_csv('100_Unique_QA_Dataset.csv')
```

### 2. Tokenization

Text is converted into individual words using a custom tokenizer.

```text
"What is the capital of France?"
        ↓
["what", "is", "the", "capital", "of", "france"]
```

### 3. Vocabulary Creation

A vocabulary is created from the unique words present in the questions and answers.

An `<UNK>` token is used for unknown words.

### 4. Text to Numerical Indices

Each word is converted into a numerical index so that it can be processed by the neural network.

### 5. Custom PyTorch Dataset

A custom `QADataset` class is created using:

```python
torch.utils.data.Dataset
```

The dataset converts questions and answers into PyTorch tensors.

### 6. DataLoader

The data is loaded using PyTorch's `DataLoader` with:

* Batch Size: `1`
* Shuffle: `True`

### 7. Neural Network Architecture

The model consists of:

* Embedding Layer
* Simple RNN Layer
* Fully Connected Layer

```text
Embedding Dimension: 50
RNN Hidden Size: 64
Output Size: Vocabulary Size
```

### 8. Training

The model is trained using:

* Loss Function: Cross Entropy Loss
* Optimizer: Adam
* Learning Rate: `0.001`
* Epochs: `20`

## 📁 Project Structure

```text
Simple-Question-Answering-System-using-PyTorch/
│
├── Que_ans.ipynb
├── 100_Unique_QA_Dataset.csv
├── README.md
└── requirements.txt
```

## ▶️ How to Run

### Clone the Repository

```bash
git clone https://github.com/2006181/-Simple-Question-Answering-System-using-PyTorch.git
```

### Navigate to the Project Directory

```bash
cd -Simple-Question-Answering-System-using-PyTorch
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook
```

Open the notebook and run the cells step by step.

## 📚 Key Learnings

Through this project, I learned:

* Text tokenization
* Vocabulary creation
* Handling unknown words using `<UNK>`
* Converting text into numerical indices
* Creating custom PyTorch datasets
* Using PyTorch DataLoaders
* Word embeddings
* Working with Recurrent Neural Networks
* Understanding tensor shapes
* Training a neural network using PyTorch
* Using Cross Entropy Loss
* Using the Adam optimizer
* Converting model outputs into probabilities using Softmax
* Making predictions from a trained model

## 🔮 Future Improvements

* Use a larger Question-Answer dataset
* Implement LSTM or GRU
* Support multi-word answer generation
* Add padding for variable-length sequences
* Improve the unknown word handling
* Add a Streamlit user interface
* Improve answer confidence handling
* Use a proper sequence-to-sequence architecture

---

⭐ This project is part of my Deep Learning and NLP learning journey.
