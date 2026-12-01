ipp# 🤖 Marvellous SmartHire AI Agent

An AI-powered Mock Interview Agent developed using Python and Llama 3 through Ollama. This project conducts technical mock interviews, evaluates student answers, provides feedback, calculates scores, and generates interview reports.

## 📌 Project Overview

The **Marvellous SmartHire AI Agent** is designed to simulate a technical interview environment.

It uses a Large Language Model (LLM) to evaluate student answers and provide meaningful feedback based on technical knowledge.

The system supports:
- Technical mock interviews
- Topic-wise interview sessions
- AI-based answer evaluation
- Automated scoring
- Technical feedback and suggestions
- Final interview report generation

## 🚀 Features

- **AI Interview Agent:** Conducts technical mock interviews.
- **LLM Integration:** Uses Llama 3 through Ollama.
- **Answer Evaluation:** Evaluates answers based on technical correctness.
- **Score Analysis:** Assigns marks out of 10.
- **Topic-wise Interview:** Supports Python, OOP, Machine Learning, Deep Learning, Transformers, LLM, RAG, and AI Agents.
- **Feedback Generation:** Identifies missing points and suggests improved answers.
- **Report Generation:** Automatically generates and saves interview reports.
- **Interview History:** Maintains question-wise interview details during execution.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Ollama | Local LLM execution |
| Llama 3 | Language model |
| Requests | API communication |
| DateTime | Timestamp generation |
| OS | File and folder operations |

## 📂 Project Structure

```text
Marvellous_SmartHire_AI_Agent/
│
├── main.py
├── llm_engine.py
├── interview_agent.py
├── report_generator.py
├── questions.py
│
├── reports/
│   └── Generated interview reports
│
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open Project Folder

```bash
cd Marvellous_SmartHire_AI_Agent
```

### Step 3: Install Required Python Library

```bash
pip install requests
```

### Step 4: Install Ollama

Download and install Ollama:

https://ollama.com/

### Step 5: Download Llama 3 Model

Open your terminal and execute:

```bash
ollama pull llama3
```

### Step 6: Run the Project

Make sure Ollama is running, then execute:

```bash
python main.py
```

## 💻 How It Works

1. The student enters their name.
2. The system displays interview options.
3. The student selects a full interview or topic-wise interview.
4. The AI Agent displays technical questions.
5. The student enters answers.
6. The answers are sent to the Llama 3 model through the Ollama API.
7. The AI evaluates the answers and generates feedback.
8. The system extracts scores and maintains interview history.
9. A final interview report is generated and saved in the `reports` folder.

## 📊 Evaluation Format

The AI generates feedback in the following format:

- **Score:** Marks out of 10.
- **Evaluation:** Correctness of the answer.
- **Missing Points:** Important technical concepts missing.
- **Improved Answer:** Better explanation of the answer.
- **Interview Suggestion:** Suggestions for improvement.

## 📄 Generated Reports

The system automatically creates a `reports` folder and saves interview reports as text files.

Each report includes:
- Student information
- Total questions
- Total score
- Average score
- Overall performance
- Question-wise evaluation
- AI-generated feedback

## ⚠️ Important Notes

- Ollama must be installed and running locally.
- The Llama 3 model must be downloaded before execution.
- The current implementation uses the local Ollama API at `http://localhost:11434/api/generate`.
- This is a command-line application and does not currently include a web interface.
- A local Ollama installation is required for the current implementation.

## 🔮 Future Enhancements

- Web-based user interface.
- Voice-based interview system.
- Speech-to-text integration.
- Resume-based interview questions.
- Database integration.
- Interview performance dashboard.
- Cloud deployment.

## 👨‍💻 Author

**Vaibhav Mukund Kulkarni**

AI / ML / Python Developer

Project: Marvellous SmartHire AI Agent

## ⭐ Acknowledgement

Developed as a practical Python Automation and Machine Learning project for Marvellous Infosystems.

**Keep Learning | Keep Building | Keep Growing!**
