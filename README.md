# Smart Chatbot

A Python-based NLP chatbot that answers user queries using a predefined knowledge base. The chatbot uses Natural Language Processing techniques to identify relevant questions and return appropriate responses.

## Features

* Handles user queries related to fever and common symptoms
* Detects greetings and basic conversational inputs
* Uses text similarity to identify the most relevant response
* Provides fallback responses for unknown queries
* Simple and interactive chatbot implementation

## Technologies Used

* Python
* NLTK
* Scikit-learn
* CountVectorizer
* Cosine Similarity

## How It Works

The chatbot processes the user's input using NLP techniques and converts the text into numerical representations using CountVectorizer. Cosine Similarity is then used to compare the input with questions in the knowledge base and retrieve the most relevant response.

## Project Structure

```text
smart-chatbot/
│
└── smartchatbot.ipynb
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/aaditi0227/smart-chatbot.git
```

### 2. Install the required libraries

```bash
pip install nltk scikit-learn
```

### 3. Run the Notebook

Open `smartchatbot.ipynb` in Jupyter Notebook or Google Colab and run the cells to interact with the chatbot.

## Future Improvements

* Expand the knowledge base with more health-related topics
* Improve response accuracy using advanced NLP models
* Add a web-based user interface
* Support a wider range of user queries
* Integrate the chatbot with an API for dynamic information
