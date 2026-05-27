# Fine-Tuned ChatBot Project

A complete end-to-end project for fine-tuning a text generation model and deploying it as a chatbot application.

## Features
- Fine-tune GPT-2 using Hugging Face Transformers
- Train on custom conversation dataset
- Flask-based chatbot API
- Modern frontend chat UI
- Ready-to-run project structure
- GPU supported training

---

## Project Structure

```
chatbot_finetune_project/
│
├── app.py
├── train.py
├── inference.py
├── requirements.txt
├── README.md
│
├── data/
│   └── conversations.txt
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
└── fine_tuned_model/
```

---

## Installation

### 1. Create Virtual Environment

```bash
python -m venv venv
```

### 2. Activate Environment

#### Windows
```bash
venv\Scripts\activate
```

#### Linux / Mac
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Training the Model

```bash
python train.py
```

The fine-tuned model will be saved in:

```
fine_tuned_model/
```

---

## Running the ChatBot

```bash
python app.py
```

Open browser:

```
http://127.0.0.1:5000
```

---

## Custom Dataset

Edit:

```
data/conversations.txt
```

Add conversations in this format:

```
User: Hello
Bot: Hi! How can I help you?

User: What is AI?
Bot: AI stands for Artificial Intelligence.
```

---

## Technologies Used

- Python
- Flask
- Hugging Face Transformers
- PyTorch
- HTML/CSS/JavaScript