# 📧 Email Spam Classifier

A machine learning project that uses Natural Language Processing (NLP) to classify messages as **Spam** or **Not Spam**.

This project explores how machine learning can identify patterns in text and distinguish unwanted messages from legitimate ones. It includes a Jupyter Notebook for model development and a Streamlit application for interactive predictions.

## ✨ Overview

Spam messages are a common problem in digital communication. They can contain misleading information, unwanted promotions, and potentially harmful links.

The goal of this project is to build a text classification system that learns from labeled messages and predicts whether a new message is spam or legitimate.

## 🚀 Features

- **Spam Detection:** Classifies messages as Spam or Not Spam.
- **Text Processing:** Prepares text for machine learning.
- **Machine Learning:** Uses a trained classification model to make predictions.
- **Interactive Interface:** Provides a simple Streamlit application.
- **Real-Time Prediction:** Allows users to enter a message and receive a classification.
- **Input Validation:** Checks for empty input before making predictions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning and text feature extraction |
| NLTK | Natural Language Processing |
| Jupyter Notebook | Model development and experimentation |
| Streamlit | Interactive web interface |
| Pickle | Loading saved model artifacts |

## ⚙️ How It Works

The classifier follows a text classification workflow:

**1. Data Preparation**

The dataset contains labeled messages used to train and evaluate the classification model.

**2. Text Preprocessing**

Text data is prepared for machine learning by applying the preprocessing steps implemented in the notebook.

**3. Feature Extraction**

Text is converted into numerical features so that the machine learning model can work with it.

**4. Model Training**

The processed data is used to train a classification model that learns patterns associated with spam and legitimate messages.

**5. Prediction**

When a user enters a message, the application transforms the input using the saved vectorizer and passes the resulting features to the trained model.

**6. Result**

The application displays one of two results:

- 🚫 SPAM
- ✅ NOT SPAM

## 📂 Project Structure

```text
Email-Spam/
│
├── spam.csv
├── spam_classifier.ipynb
├── app.py
├── README.md
│
└── .ipynb_checkpoints/
```

### File Description

| File | Description |
|---|---|
| `spam.csv` | Dataset used for the project |
| `spam_classifier.ipynb` | Notebook containing model development and experimentation |
| `app.py` | Streamlit application for message classification |
| `README.md` | Project documentation |

The application also expects two saved model artifacts:

- `spam_model.pkl` – trained classification model.
- `vectorizer.pkl` – fitted text vectorizer.

These files must be available in the project directory before running the application.

## 💻 Getting Started

### Prerequisites

Make sure you have Python installed on your computer.

### 1. Clone the Repository

```bash
git clone https://github.com/Hikma1/Email-Spam.git
```

### 2. Navigate to the Project Directory

```bash
cd Email-Spam
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On Linux or macOS:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install streamlit pandas numpy scikit-learn nltk jupyter
```

### 5. Prepare the Model Files

Run the notebook and complete the model training and saving steps. Ensure that `spam_model.pkl` and `vectorizer.pkl` are saved in the project root directory.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🖥️ Using the Application

1. Open the Streamlit application.
2. Enter a message in the text area.
3. Click the **Predict** button.
4. View the classification result.

## 🎯 Project Goals

Through this project, I explored:

- Applying Natural Language Processing to real-world text.
- Preparing text data for machine learning.
- Understanding how text feature extraction works.
- Training and using a classification model.
- Connecting a trained machine learning model to a web interface.
- Building an interactive application with Streamlit.

## 🔮 Future Improvements

Some possible improvements include:

- Comparing different machine learning algorithms.
- Improving model performance through hyperparameter tuning.
- Adding confidence scores to predictions.
- Improving the user interface and experience.
- Testing the classifier with a wider variety of messages.
- Exploring more advanced NLP techniques.

## 👩‍💻 Author

**Hikma Ibrahim**

Computer Science Student | Software Developer

- GitHub: [@Hikma1](https://github.com/Hikma1)

---

*Built as a hands-on project to explore machine learning, NLP, and practical software development.*
