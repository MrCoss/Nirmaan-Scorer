# Nirmaan AI Communication Scorer

## Overview

This is an AI-powered tool designed to analyze and score students' spoken communication skills based on audio transcripts. It evaluates text on multiple parameters including content structure, speech rate, grammar, and user engagement.

**Live Demo:** [Link to your deployed Vercel app will go here]
**Backend API:** [Link to your Render API will go here]

## 🛠 Tech Stack

* **Frontend:** React.js, Vite, Axios
* **Backend:** Python, FastAPI, Spacy (NLP), VADER (Sentiment), LanguageTool
* **Deployment:** Vercel (Frontend), Render (Backend)

## 📊 Scoring Logic & Formula

The tool calculates a score (0-100) based on the Nirmaan Case Study Rubric:

1. **Content & Structure (40%)**

   * **Salutation (5pts):** Checks for professional greetings (e.g., "Good Morning").
   * **Keyword Presence (30pts):** Uses Sentence-Transformers (Semantic Similarity) to match user speech against required topics (Name, Age, Family, Ambition).
   * **Flow (5pts):** Verifies logical order: Salutation → Introduction → Closing.

2. **Speech Rate (10%)**

   * Calculated as `(Word Count / Duration) * 60`. Target range: **111–140 WPM**.

3. **Language & Grammar (20%)**

   * **Grammar (10pts):** Detects errors using LanguageTool.
   * **Vocabulary (10pts):** Computes Type-Token Ratio (TTR). Target: **> 0.9**.

4. **Clarity (15%)**

   * Penalizes filler words such as "um", "uh", "like". Target filler rate: **< 3%**.

5. **Engagement (15%)**

   * Uses VADER sentiment analysis to score positivity and enthusiasm. Target: **> 0.9 positivity**.

---

## 🚀 How to Run Locally

### Prerequisites

* Python 3.9+
* Node.js & npm

### 1. Backend Setup

```bash
cd backend
python -m venv venv
# Windows
.\venv\Scripts\activate
# Mac/Linux\source venv/bin/activate

pip install -r requirements.txt
python -m spacy download en_core_web_sm

# Start Server
uvicorn app.main:app --reload
```

Backend URL:

```
http://127.0.0.1:8000
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend URL:

```
http://localhost:5173
```

---

## Local Execution Guide (Extended)

### Step 1: Clone and Structure

Ensure the project folder `nirmaan-communication-tool` contains both `backend` and `frontend` directories.

### Step 2: Start the Backend

1. Open terminal in root folder.
2. Navigate to backend: `cd backend`
3. Activate environment: `.\venv\Scripts\activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Download Spacy model: `python -m spacy download en_core_web_sm`
6. Run server: `uvicorn app.main:app --reload`

**Verification:** Visit `http://127.0.0.1:8000`. Response:

```json
{"status": "API is running"}
```

### Step 3: Start the Frontend

1. Open a new terminal
2. Navigate: `cd frontend`
3. Install: `npm install`
4. Run: `npm run dev`

### Usage

Open the provided URL (usually `http://localhost:5173`).
Paste transcript → enter duration → click **Generate Score**.

---

## How to Test the System Now

### Step 1: Start Backend

```bash
D:
cd nirmaan-communication-tool\backend
.\venv\Scripts\activate
uvicorn app.main:app --reload
```

Keep this terminal running.

### Step 2: Start Frontend

```bash
D:
cd nirmaan-communication-tool\frontend
npm install
npm run dev
```

Keep this terminal running.

### Step 3: Test

1. Open the local frontend URL.
2. Paste sample transcript (e.g., Muskan's intro).
3. Enter Duration: **52** seconds.
4. Click **Generate Score**.
