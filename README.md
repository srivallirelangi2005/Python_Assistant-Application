# 🐍 Python Programming Assistant

## 📌 Project Description

Python Programming Assistant is an AI-powered chatbot developed using Python, Streamlit, and Groq API. It helps users learn Python programming concepts, understand errors, write programs, and improve their coding skills through interactive conversations.

The assistant focuses exclusively on Python programming-related queries and provides simple explanations and code examples to help beginners and learners.

## 🎯 Objectives

- Help users understand Python programming concepts.
- Provide Python code examples for different problems.
- Assist users in identifying and understanding programming errors.
- Explain Python programs in simple language.
- Provide an interactive learning experience through a chatbot.

## ✨ Features

- **AI-powered Chatbot:** Answers Python programming questions.
- **Concept Explanation:** Explains Python topics in simple language.
- **Code Assistance:** Provides Python programs and examples.
- **Error Assistance:** Helps users understand and correct Python errors.
- **Chat History:** Maintains conversation history during the session.
- **Clear Chat:** Allows users to clear previous conversations.
- **Topic Restriction:** Focuses on Python programming-related questions.

## 🛠️ Technologies Used

- Python
- Streamlit
- Groq API
- Python-dotenv

## 📂 Project Structure

```text
Python-Programming-Assistant/
│
├── app.py
├── .env
├── .gitignore
├── requirements.txt
├── README.md
├── innomatics_logo.png
└── vishnu logo.jpg
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Folder

```bash
cd Python-Programming-Assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install Required Libraries

```bash
pip install streamlit python-dotenv groq
```

### 6. Configure the API Key

Create a `.env` file in the project directory and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Keep your API key private. Do not upload the `.env` file to GitHub.

### 7. Run the Application

```bash
python -m streamlit run app.py
```

The application will open in your default web browser.

## 💬 Example Questions

Users can ask questions such as:

- What are Python variables?
- Explain lists and tuples in Python.
- What is the difference between a list and a dictionary?
- Explain functions in Python with examples.
- Write a Python program to check whether a number is prime.
- How do I fix an IndexError in Python?

## 🔄 Working Process

1. The user enters a Python programming question.
2. Streamlit receives the user's input.
3. The conversation is sent to the Groq API.
4. The AI processes the question based on the system instructions.
5. The generated response is displayed in the chatbot.
6. The conversation is maintained using Streamlit session state.

## 🚀 Future Enhancements

- Add support for uploading Python files.
- Provide interactive coding exercises.
- Include a Python code execution environment.
- Add more programming examples and practice questions.
- Improve error detection and debugging assistance.

## 👩‍💻 Project Team

**Team A**

## 📄 License

This project is developed for educational purposes.
