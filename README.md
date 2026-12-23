# 🤖 AI Resume Analyzer

An AI-powered Resume Analyzer that analyzes resumes, evaluates ATS compatibility, identifies skills, education and experience, and provides intelligent suggestions for improving resume quality.

## Run locally

Clone or download this repository. From its root, create a Python 3 virtual environment:

Run `python -m venv .venv` (or `python3 -m venv .venv` on macOS/Linux).

On Windows, install dependencies with `.venv\Scripts\python.exe -m pip install -r requirements.txt` and start the app with `.venv\Scripts\python.exe app.py`.

On macOS or Linux, install dependencies with `.venv/bin/python -m pip install -r requirements.txt` and start the app with `.venv/bin/python app.py`.

Open http://127.0.0.1:5000 in a browser. The app creates local `uploads/` and `reports/` directories. The built-in server runs in debug mode and is intended for local development.

AI job matching uses `ai_engine.py`, which imports `scikit-learn` and `sentence-transformers`; these packages are not listed in `requirements.txt`. The app catches errors in this path, so additional setup is needed for the AI matching feature.

## 🚀 Features

- 📄 Resume PDF Upload
- 🤖 AI-Based Resume Analysis
- 📊 ATS Score
- ⭐ Resume Quality Evaluation
- 🛠️ Skills Detection
- 🎓 Education Detection
- 💼 Experience Detection
- ❌ Missing Skills Detection
- 💡 Resume Improvement Suggestions
- 📋 Resume Preview
- 📑 Professional PDF Report Generation
- 🌐 Web-Based Interface

## 🧠 How It Works

1. Upload your resume in PDF format.
2. The system extracts text from the resume.
3. Resume content is analyzed using the AI semantic model.
4. Important information such as skills, education and experience is detected.
5. An ATS score is calculated.
6. Missing skills and improvement areas are identified.
7. A detailed analysis is displayed.
8. A professional PDF report can be downloaded.

## 🛠️ Technologies Used

- Python
- Flask
- HTML5
- CSS3
- PyMuPDF
- ReportLab
- AI / Semantic Analysis
- Python Virtual Environment

## 📁 Project Structure

```text
AI-Resume-Analyzer/
│
├── app.py
├── ai_engine.py
├── resume_parser.py
├── report_generator.py
├── requirements.txt
├── .gitignore
│
├── static/
│   └── style.css
│
├── templates/
│   ├── index.html
│   └── result.html
│
├── uploads/
├── reports/
└── venv/
