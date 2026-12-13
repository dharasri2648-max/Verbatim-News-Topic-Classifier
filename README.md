# Verbatim-News-Topic-Classifier
An AI-powered News Topic Classifier using BERT-Tiny and TF-IDF with Logistic Regression.
# Verbatim – AI-Powered News Topic Classifier
## 1. Project Overview
Verbatim is an AI-powered News Topic Classification system designed to automatically categorize news articles into different topics using Natural Language Processing (NLP) and Machine Learning techniques.
The project explores and compares two approaches:
- TF-IDF with Logistic Regression
- BERT-Tiny (Transformer-based model)
The application provides an interactive interface using Gradio, allowing users to enter news text and obtain its predicted category.
## 2. Problem Statement
With the continuous growth of digital news platforms, large amounts of news content are published every day. Manually organizing news articles into different categories can be time-consuming.
Verbatim aims to simplify this process by automatically identifying the topic of a news article using machine learning and natural language processing techniques.
## 3. Project Objectives
- To develop an automated news classification system.
- To classify news articles into predefined categories.
- To explore Natural Language Processing techniques.
- To implement and compare traditional machine learning and transformer-based approaches.
- To provide an interactive interface for news classification.
## 4. Technologies Used
| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NLP | Processing and understanding text |
| TF-IDF | Text feature extraction |
| Logistic Regression | Traditional ML classification |
| BERT-Tiny | Transformer-based text classification |
| Gradio | Interactive web interface |
| Pandas | Dataset handling |
## 5. Dataset
The project uses the AG News dataset.
It contains four main news categories:
1. World
2. Sports
3. Business
4. Sci/Tech
The dataset is used for training, testing and evaluating the classification models.
## 6. Key Features
- Automatic news topic classification.
- Classification into four predefined categories.
- Traditional machine learning approach using TF-IDF and Logistic Regression.
- Transformer-based approach using BERT-Tiny.
- Model performance comparison.
- Interactive Gradio interface.
- Exploratory data analysis and visualization.
## 7. Project Structure
- `app.py` – Main application and Gradio interface.
- `baseline.py` – Baseline classification implementation.
- `eda.py` – Exploratory Data Analysis.
- `evaluate.py` – Model evaluation.
- `train_transformer.py` – Transformer model training.
- `train.csv` – Training dataset.
- `test.csv` – Testing dataset.
- PNG files – Data visualizations and evaluation results.
## 8. How It Works
1. The user enters a news article or text.
2. The application processes the input text.
3. The selected classification model analyzes the text.
4. The model predicts the most suitable news category.
5. The predicted category is displayed through the Gradio interface.
## 9. Installation and Execution
### Prerequisites
- Python 3.x
- pip
- Required project dependencies
### Steps
1. Clone or download the repository.
2. Open the project directory.
3. Install the required dependencies using the project's dependency file or documented package requirements.
4. Run the application:
python app.py
5. Open the local Gradio URL displayed in the terminal.
**Note:** Refer to the project dependencies and configuration before running the application.
## 10. Expected Output
The application accepts news text and predicts one of the four categories:
- World
- Sports
- Business
- Sci/Tech

The project also includes visualizations and evaluation results for analyzing model performance.
## 11. Conclusion
Verbatim demonstrates how Natural Language Processing and Machine Learning can be applied to automate news topic classification.

By exploring both traditional machine learning and transformer-based approaches, the project provides an opportunity to understand different text classification techniques and their applications.

**Project Name:** Verbatim – AI-Powered News Topic Classifier

**Domain:** Artificial Intelligence, Machine Learning and Natural Language Processing

**Framework:** Gradio
