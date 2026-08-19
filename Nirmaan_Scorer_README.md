# Nirmaan AI Communication Scorer

## AI-Powered Communication Assessment Platform

Nirmaan AI Communication Scorer is a full-stack application designed to evaluate and score spoken communication skills from an audio transcript.

The system analyzes a user's transcript against a structured communication rubric and generates a score based on:

- Content and structure
- Speech rate
- Grammar
- Vocabulary
- Clarity
- Engagement

The application combines a **React + Vite frontend** with a **FastAPI backend** and multiple NLP and language-analysis components.

It is designed as a practical example of integrating **NLP, semantic similarity, sentiment analysis, language-quality analysis, rule-based scoring, and full-stack application development** into a single assessment workflow.

> **Important:** The scoring system is based on the project's defined Nirmaan Case Study rubric. It should be treated as an assessment aid rather than a definitive measurement of communication ability.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Solution](#solution)
- [Key Features](#key-features)
- [Scoring Framework](#scoring-framework)
- [Scoring Breakdown](#scoring-breakdown)
- [Content and Structure](#content-and-structure)
- [Speech Rate](#speech-rate)
- [Language and Grammar](#language-and-grammar)
- [Clarity](#clarity)
- [Engagement](#engagement)
- [Semantic Similarity](#semantic-similarity)
- [System Architecture](#system-architecture)
- [Processing Workflow](#processing-workflow)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Local Installation](#local-installation)
- [Running the Backend](#running-the-backend)
- [Running the Frontend](#running-the-frontend)
- [Using the Application](#using-the-application)
- [Testing](#testing)
- [Engineering Highlights](#engineering-highlights)
- [Interview Talking Points](#interview-talking-points)
- [60-Second Interview Explanation](#60-second-interview-explanation)
- [Technical Design Considerations](#technical-design-considerations)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)
- [Screenshots and Demo](#screenshots-and-demo)
- [Security](#security)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)
- [License](#license)

---

# Overview

The application takes a communication transcript and the duration of the spoken response as input.

It then evaluates the transcript using a combination of:

```text
Rule-Based Analysis
        +
Semantic Similarity
        +
NLP Analysis
        +
Sentiment Analysis
        +
Language / Grammar Analysis
        |
        v
Weighted Communication Score
        |
        v
Assessment Results
```

The frontend provides the user interface, while the FastAPI backend performs the scoring and analysis.

---

# Problem Statement

Communication assessments can be time-consuming when performed manually.

A structured automated system can provide a consistent first-level assessment by analyzing measurable characteristics of a transcript, such as:

- Whether expected topics are covered
- Whether the response follows the expected structure
- Speaking rate
- Grammar quality
- Vocabulary diversity
- Filler-word usage
- Sentiment and engagement

Nirmaan AI Communication Scorer was developed to automate these checks and produce a standardized score using a predefined rubric.

---

# Solution

The application uses a full-stack architecture:

```text
                    User
                     |
                     v
          +----------------------+
          | React + Vite Frontend|
          +----------+-----------+
                     |
                     | HTTP / API
                     v
          +----------------------+
          | FastAPI Backend      |
          +----------+-----------+
                     |
          +----------+----------+----------+
          |          |          |          |
          v          v          v          v
      NLP /      Semantic    Grammar    Sentiment
      Rules      Similarity  Analysis   Analysis
          |          |          |          |
          +----------+----------+----------+
                     |
                     v
             Weighted Scoring
                     |
                     v
              Final Assessment
```

---

# Key Features

## Transcript-Based Assessment

Users can provide a transcript of a spoken communication sample for analysis.

---

## Duration-Based Speech Rate

The system uses transcript word count and response duration to calculate words per minute.

The documented formula is:

```text
WPM = (Word Count / Duration in Seconds) × 60
```

The target range defined by the project is:

```text
111–140 WPM
```

---

## Content and Structure Analysis

The system checks whether the response contains expected communication elements such as:

- Professional salutation
- Required topics
- Logical sequence
- Closing

---

## Semantic Similarity

The project uses **Sentence-Transformers** to perform semantic matching between the user's transcript and required topics.

This allows the system to evaluate conceptually similar wording rather than relying exclusively on exact keyword matches.

---

## Grammar Analysis

The backend uses **LanguageTool** to identify grammar issues in the transcript.

---

## Vocabulary Analysis

The project uses **Type-Token Ratio (TTR)** as a vocabulary-diversity measure.

The documented target is:

```text
TTR > 0.9
```

---

## Filler-Word Analysis

The system identifies filler words such as:

```text
um
uh
like
```

The documented target filler rate is:

```text
< 3%
```

---

## Sentiment-Based Engagement

The project uses **VADER sentiment analysis** to estimate positivity and enthusiasm.

The documented engagement target is:

```text
> 0.9 positivity
```

---

## Full-Stack Deployment

The documented deployment architecture is:

```text
Frontend → Vercel
Backend  → Render
```

---

# Scoring Framework

The project generates a score on a:

```text
0–100
```

scale.

The scoring system follows the Nirmaan Case Study Rubric.

| Category | Weight |
|---|---:|
| Content & Structure | 40% |
| Speech Rate | 10% |
| Language & Grammar | 20% |
| Clarity | 15% |
| Engagement | 15% |
| **Total** | **100%** |

---

# Scoring Breakdown

## 1. Content & Structure — 40%

The largest component of the score evaluates whether the response contains the expected content and follows a logical structure.

### Salutation — 5 points

The system checks for professional greetings such as:

```text
Good Morning
Good Afternoon
Hello
```

The project documentation specifically describes professional greetings such as `"Good Morning"`.

---

### Keyword / Topic Presence — 30 points

The application uses semantic similarity to match the transcript against required topics.

The documented topics include:

```text
Name
Age
Family
Ambition
```

This is implemented using Sentence-Transformers rather than relying only on exact keyword matching.

---

### Flow — 5 points

The system checks for the expected logical sequence:

```text
Salutation
    ↓
Introduction
    ↓
Closing
```

---

# 2. Speech Rate — 10%

Speech rate is calculated from word count and response duration.

Formula:

```text
WPM = (Word Count / Duration in Seconds) × 60
```

The target range is:

```text
111–140 WPM
```

This provides a measurable representation of speaking pace.

---

# 3. Language & Grammar — 20%

This category contains two components.

### Grammar — 10 points

The system uses:

```text
LanguageTool
```

to identify grammar errors.

### Vocabulary — 10 points

Vocabulary diversity is evaluated using:

```text
Type-Token Ratio (TTR)
```

The documented target is:

```text
TTR > 0.9
```

---

# 4. Clarity — 15%

Clarity is evaluated using filler-word analysis.

The system identifies filler expressions such as:

```text
um
uh
like
```

The documented target filler rate is:

```text
< 3%
```

Reducing unnecessary filler usage contributes positively to the clarity score.

---

# 5. Engagement — 15%

Engagement is estimated using:

```text
VADER Sentiment Analysis
```

The project uses sentiment positivity as an indicator of enthusiasm and engagement.

The documented target is:

```text
> 0.9 positivity
```

---

# Semantic Similarity

One of the more important NLP components is semantic matching.

Instead of checking only whether a specific word appears in the transcript, the application uses Sentence-Transformers to compare the meaning of the user's response with required topics.

Conceptually:

```text
Required Topic
      |
      v
Sentence Embedding
      |
      |       Similarity
      |<-------------------->
      |
User Transcript
      |
      v
Sentence Embedding
      |
      v
Semantic Match
```

This makes the topic evaluation more flexible than simple string matching.

---

# System Architecture

```text
+-----------------------------+
| React + Vite Frontend       |
|                             |
| - User Input                |
| - Transcript                |
| - Duration                  |
| - Score Display             |
+-------------+---------------+
              |
              | HTTP / Axios
              v
+-----------------------------+
| FastAPI Backend             |
|                             |
| - API Routes                |
| - Request Validation        |
| - Scoring Orchestration     |
+-------------+---------------+
              |
      +-------+-------+-------+-------+
      |       |       |       |       |
      v       v       v       v       v
   Rules   Semantic Grammar  VADER  NLP
            Model    Tool
      |       |       |       |       |
      +-------+-------+-------+-------+
              |
              v
       Weighted Score
              |
              v
       Assessment Result
```

---

# Processing Workflow

The complete processing workflow is:

```text
1. User enters transcript
             |
             v
2. User enters speech duration
             |
             v
3. Frontend sends request
             |
             v
4. FastAPI receives request
             |
             v
5. Content and structure analysis
             |
             v
6. Semantic topic matching
             |
             v
7. Speech-rate calculation
             |
             v
8. Grammar analysis
             |
             v
9. Vocabulary analysis
             |
             v
10. Filler-word analysis
             |
             v
11. Sentiment / engagement analysis
             |
             v
12. Weighted score calculation
             |
             v
13. Result returned to frontend
             |
             v
14. Score displayed to user
```

---

# Technology Stack

| Technology | Purpose |
|---|---|
| **React.js** | Frontend application |
| **Vite** | Frontend build and development tooling |
| **Axios** | Frontend HTTP communication |
| **Python** | Backend programming language |
| **FastAPI** | Backend API framework |
| **spaCy** | NLP processing |
| **Sentence-Transformers** | Semantic similarity |
| **VADER** | Sentiment analysis |
| **LanguageTool** | Grammar analysis |
| **JavaScript** | Frontend application logic |
| **Vercel** | Frontend deployment |
| **Render** | Backend deployment |

---

# Project Structure

The repository is organized into separate frontend, backend, and documentation layers:

```text
Nirmaan-Scorer/
│
├── backend/
│   ├── app/
│   │   └── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── documentation/
│
├── .vscode/
├── .gitignore
├── README.md
└── Recording 2025-11-23 171444.mp4
```

> The exact contents of the `backend/app` and `frontend/src` directories may vary depending on the current repository revision.

---

# Local Installation

## Prerequisites

Install:

- Python 3.9+
- Node.js
- npm
- Git

---

# 1. Clone the Repository

```bash
git clone https://github.com/costaspinto/Nirmaan-Scorer.git
cd Nirmaan-Scorer
```

---

# 2. Backend Setup

Navigate to the backend:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

### Windows

```bash
.\venv\Scripts\activate
```

### macOS / Linux

```bash
source venv/bin/activate
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

---

# 3. Install spaCy Language Model

The project requires the English spaCy model:

```bash
python -m spacy download en_core_web_sm
```

---

# Running the Backend

From the `backend` directory:

```bash
uvicorn app.main:app --reload
```

The backend will normally be available at:

```text
http://127.0.0.1:8000
```

The project documentation states that the root endpoint can be used to verify that the API is running.

Expected response:

```json
{
  "status": "API is running"
}
```

---

# Running the Frontend

Open a second terminal.

From the project root:

```bash
cd frontend
```

Install JavaScript dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend is normally available at:

```text
http://localhost:5173
```

---

# Using the Application

Once both services are running:

```text
Backend
http://127.0.0.1:8000

Frontend
http://localhost:5173
```

Open the frontend in your browser.

The documented workflow is:

```text
1. Paste transcript
2. Enter speech duration
3. Click "Generate Score"
4. Review assessment
```

---

# Testing

## Basic Local Test

Start the backend:

```bash
cd backend
.\venv\Scripts\activate
uvicorn app.main:app --reload
```

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Then:

1. Open the frontend URL.
2. Paste a sample transcript.
3. Enter the duration in seconds.
4. Select **Generate Score**.
5. Review the resulting score.

---

# Example Test Scenario

The original project documentation provides an example using:

```text
Sample transcript: Muskan's introduction
Duration: 52 seconds
```

The user then selects:

```text
Generate Score
```

The application processes the transcript against the scoring rubric and returns the assessment.

---

# Engineering Highlights

## Full-Stack AI Application

Nirmaan Scorer combines a modern JavaScript frontend with a Python AI/NLP backend.

```text
React
  |
  v
Axios
  |
  v
FastAPI
  |
  v
NLP Pipeline
  |
  v
Scoring Engine
```

---

## Multi-Signal Assessment

Instead of relying on one NLP technique, the system combines several signals:

```text
Content
   +
Semantic Similarity
   +
Speech Rate
   +
Grammar
   +
Vocabulary
   +
Filler Words
   +
Sentiment
```

These signals are combined into a weighted assessment score.

---

## Semantic Understanding

Sentence-Transformers provide semantic similarity rather than simple keyword matching.

This is particularly useful when users express the same concept using different wording.

---

## Rule-Based + NLP Architecture

The project demonstrates a hybrid approach:

```text
Deterministic Rules
       +
Machine-Learning-Based Semantic Similarity
       +
Statistical NLP
       +
Sentiment Analysis
       |
       v
Unified Scoring System
```

---

## Modular Backend

FastAPI separates API routing from the underlying scoring and NLP processing logic.

This provides a foundation for testing and future expansion.

---

## Independent Frontend and Backend Deployment

The architecture supports independent deployment:

```text
Frontend → Vercel
Backend  → Render
```

This separation makes it possible to scale or update the application layers independently.

---

# Interview Talking Points

This project demonstrates practical experience with:

- Python
- FastAPI
- React
- Vite
- Axios
- Natural Language Processing
- spaCy
- Sentence-Transformers
- Semantic similarity
- VADER sentiment analysis
- LanguageTool
- Type-Token Ratio
- Rule-based scoring
- API development
- Full-stack application architecture
- Frontend/backend integration
- Cloud deployment
- NLP feature engineering

---

# 60-Second Interview Explanation

> Nirmaan AI Communication Scorer is a full-stack NLP application that evaluates communication skills from a spoken-response transcript. I designed a FastAPI backend and React frontend, with the backend combining multiple NLP signals into a weighted 100-point score. Content and structure contribute 40%, speech rate 10%, language and grammar 20%, clarity 15%, and engagement 15%. For semantic topic matching, I used Sentence-Transformers rather than relying only on exact keywords. Grammar is evaluated using LanguageTool, vocabulary diversity uses Type-Token Ratio, filler words are analyzed for clarity, and VADER provides sentiment-based engagement signals. The frontend communicates with the FastAPI service through HTTP, and the documented deployment separates the frontend on Vercel from the backend on Render.

---

# Technical Design Considerations

## Why FastAPI?

FastAPI provides a lightweight, high-performance Python framework for building API services.

It also provides a clean structure for separating request handling from application logic.

---

## Why React + Vite?

React provides a component-based frontend architecture, while Vite provides a fast development and build environment.

Together they provide a responsive interface for interacting with the scoring backend.

---

## Why Sentence-Transformers?

Exact keyword matching can fail when users express the same idea using different words.

Semantic embeddings allow the system to compare meaning rather than only exact vocabulary.

---

## Why Multiple NLP Techniques?

Communication quality is multidimensional.

A transcript can have:

- Good vocabulary but poor structure.
- Good grammar but excessive filler words.
- Strong content but poor speech rate.
- Correct structure but low engagement.

Using multiple signals creates a more comprehensive assessment than relying on a single metric.

---

## Why Weighted Scoring?

The rubric gives different importance to different communication dimensions.

The weights make the scoring system explicit and reproducible:

```text
40 + 10 + 20 + 15 + 15 = 100
```

---

# Limitations

The documented system has several limitations:

- The scoring rubric is specific to the Nirmaan case-study requirements.
- Communication quality cannot be completely represented by a numerical score.
- The system evaluates the supplied transcript rather than directly measuring all characteristics of the original audio.
- Speech-rate accuracy depends on the correctness of the supplied duration.
- VADER sentiment is only an approximation of engagement or enthusiasm.
- Type-Token Ratio can be sensitive to transcript length.
- Filler-word detection depends on the configured vocabulary.
- Semantic similarity thresholds and model behavior affect topic scoring.
- Grammar tools cannot capture every aspect of natural spoken communication.
- The documented deployment depends on external hosting services.
- The repository documentation does not provide a verified benchmark dataset or independent validation study.

---

# Future Enhancements

Potential improvements include:

- [ ] Add direct audio upload
- [ ] Integrate automatic speech-to-text
- [ ] Add pronunciation analysis
- [ ] Add pause and silence detection
- [ ] Add speech-energy analysis
- [ ] Add automatic duration extraction
- [ ] Improve filler-word detection
- [ ] Add multilingual support
- [ ] Add configurable scoring rubrics
- [ ] Add user authentication
- [ ] Add assessment history
- [ ] Add progress dashboards
- [ ] Add detailed feedback recommendations
- [ ] Add automated unit and integration testing
- [ ] Add CI/CD
- [ ] Add Docker deployment
- [ ] Add model/version tracking
- [ ] Add monitoring and analytics

---

# Screenshots and Demo

The repository contains a demo recording:

```text
Recording 2025-11-23 171444.mp4
```

For a polished GitHub README, consider adding screenshots such as:

```text
docs/
└── screenshots/
    ├── home.png
    ├── transcript-input.png
    ├── scoring-results.png
    └── feedback.png
```

Example Markdown:

```markdown
![Nirmaan Scorer](docs/screenshots/scoring-results.png)
```

---

# Security

For production deployment:

- Validate all incoming API data.
- Configure CORS explicitly.
- Avoid exposing internal errors to clients.
- Use HTTPS.
- Add authentication if assessment data is private.
- Apply rate limiting.
- Avoid storing sensitive transcripts unnecessarily.
- Keep environment-specific configuration outside source control.
- Use secure dependency versions.
- Add logging and monitoring without exposing sensitive user data.

---

# Reproducibility

The documented local setup is:

```bash
git clone https://github.com/costaspinto/Nirmaan-Scorer.git
cd Nirmaan-Scorer
```

Backend:

```bash
cd backend

python -m venv venv
```

Windows:

```bash
.\venv\Scripts\activate
```

macOS / Linux:

```bash
source venv/bin/activate
```

Install:

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

Start:

```bash
uvicorn app.main:app --reload
```

Frontend:

```bash
cd ../frontend
npm install
npm run dev
```

---

# Skills Demonstrated

```text
Python
FastAPI
React
Vite
Axios
Natural Language Processing
spaCy
Sentence-Transformers
Semantic Similarity
VADER
LanguageTool
Type-Token Ratio
Sentiment Analysis
Text Analytics
Rule-Based Scoring
API Development
Full-Stack Development
Frontend / Backend Integration
Feature Engineering
Cloud Deployment
Software Architecture
```

---

# Project Summary

Nirmaan AI Communication Scorer is a full-stack NLP assessment platform that converts a communication transcript and speaking duration into a structured score.

The complete workflow is:

```text
Communication Transcript
          |
          v
     FastAPI Request
          |
          v
+-------------------------+
| Content & Structure     |
| Semantic Similarity     |
| Speech Rate             |
| Grammar                 |
| Vocabulary              |
| Filler Words            |
| Sentiment               |
+------------+------------+
             |
             v
      Weighted Scoring
             |
             v
       0–100 Score
             |
             v
      React Dashboard
```

The project is particularly valuable as an interview portfolio piece because it demonstrates the integration of **NLP, semantic similarity, sentiment analysis, deterministic scoring, API development, React, and cloud deployment** into a single end-to-end application.

---

# Author

**Costas Pinto**

MCA — Artificial Intelligence & Machine Learning

- GitHub: [Costas Pinto](https://github.com/costaspinto)

---

# License

No explicit license information was provided in the supplied repository README.

If the repository is intended for public distribution, add an appropriate `LICENSE` file after confirming the licensing requirements for the source code, dependencies, datasets, and third-party services used by the project.
