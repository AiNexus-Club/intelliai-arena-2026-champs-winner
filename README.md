# CodeReview AI

**IntelliAI Arena 2026 Champs Winner**

Students learning programming often submit assignments without knowing if their code is clean, efficient, or follows best practices. Waiting for teacher feedback is slow, and peer review is inconsistent. 

**CodeReview AI** is an intelligent, instant code review tool designed specifically for learners. It is a web application where students can paste or upload their code and receive instant AI-generated feedback. The feedback is explained in beginner-friendly language and covers code quality, logic errors, style issues, and specific suggestions for improvement.

---

## Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [How It Works](#how-it-works)
- [Advanced Integrations](#advanced-integrations)
  - [Google Drive Upload](#google-drive-upload)
  - [High-Demand Fallback & Local Models](#high-demand-fallback--local-models)

---

## Features

* **Multi-language Support:** Compatible with Python, Java, C++, and JavaScript.
* **AI-Driven Feedback:** Analyzes logic, structure, and style using Google Gemini.
* **Performance Scorecard:** Grades readability, efficiency, correctness, and best practices on a 0–10 scale.
* **Overall Grade:** Assigns an A+ to F grade accompanied by a color-coded badge.
* **Line-Level Issue Cards:** Flags specific code issues, categorized by severity (Critical, Warning, Suggestion).
* **AI Code Rewriting:** Provides an optimized, improved version of the submitted code.
* **Ask CodeBuddy Chatbot:** An integrated assistant that appears post-review to answer follow-up questions about the code.
* **PDF Generation:** Allows users to download a comprehensive review report.
* **Dark UI Theme:** A clean, terminal-inspired cyberpunk aesthetic.

---

## Tech Stack

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | Streamlit & CSS | Handles UI, routing, state management, and custom dark theme styling. |
| **Backend Logic** | Python | Contains modular logic for AI calls, PDF generation, and Drive uploads. |
| **AI Engine** | Gemini API | Manages prompts and structured JSON parsing from Gemini 2.5 Flash. |
| **Report Generation**| FPDF | Compiles the code, grades, and tips into a formatted PDF file. |

---

## Project Structure

```text
codereview-ai/
├── app.py                     # Main Streamlit website and UI logic
├── README.md                  # Project documentation
├── requirements.txt           # Python dependencies
├── .env.example               # Example API key format
├── .gitignore                 # Ignores private/cache files
├── .streamlit/
│   └── config.toml            # Streamlit app configuration
├── assets/
│   └── css/
│       └── style.css          # Custom CSS styling
├── src/
│   ├── __init__.py
│   └── services/
│       ├── __init__.py
│       ├── gemini_helper.py   # Gemini API review logic
│       ├── pdf_report.py      # PDF report generation
│       └── drive_uploader.py  # Google Drive upload logic
└── test_samples/              # Example code files for testing

Installation & Setup
1. Clone the repository:

Bash
git clone [https://github.com/adityaanantpatil/codereview-ai.git](https://github.com/adityaanantpatil/codereview-ai.git)
cd codereview-ai
2. Install dependencies:

Bash
pip install -r requirements.txt
3. Configure API Keys:
Create a .env file in the root directory and add your Google Gemini API key:

Code snippet
GEMINI_API_KEY=your_api_key_here
4. Launch the application:

Bash
streamlit run app.py
Cleanup Note: Python automatically creates __pycache__ folders and .pyc files. If you need to clean your directory on Windows (PowerShell), run:
Get-ChildItem -Recurse -Directory -Filter __pycache__ | Remove-Item -Recurse -Force

How It Works
When a user submits code, the platform packages the code, the selected programming language, and the requested review depth into a structured prompt. This payload is sent to Gemini 1.5 Flash (or 2.5 depending on configuration), which returns a formatted JSON response containing scores, identified issues, rewritten code, and personalized learning tips.

The Streamlit frontend parses this JSON and distributes the data across interactive tabs. Once the review is rendered, the Ask CodeBuddy chat window activates, allowing students to interrogate their review (e.g., "Why is this bug happening?").

Users can toggle the depth of the review:

Quick: A brief overview of major structural or logical issues.

Standard: A comprehensive review with detailed explanations.

Deep: Includes advanced analysis like time/space complexity (e.g., O(n) notation) and design pattern recommendations.

Advanced Integrations
Google Drive Upload
Users can save their generated PDF reports and raw JSON review data directly to Google Drive.

Enable the Google Drive API in Google Cloud Console and download the OAuth Client credentials as credential.json.

Place credential.json in the project root.

Run the setup script to authenticate:

Bash
python src/services/drive_uploader.py --setup
Restart the Streamlit app.

The app supports uploading directly to a user-provided folder link. The authenticated Google account must have edit access to the provided folder for the upload to succeed. (Note: For public deployment, user-specific OAuth flows are required).

High-Demand Fallback & Local Models
If the primary Gemini model experiences quota limits or high demand (Error 503), the application automatically steps down to alternative models to ensure uptime.

Configuring the Gemini cascade in .env:

Code snippet
GEMINI_MODELS=gemini-2.5-flash-lite,gemini-2.5-flash
Configuring Local Ollama Fallback:
For complete offline reliability, you can run a local model via Ollama. Download a coding model (e.g., ollama pull qwen2.5-coder:7b) 
