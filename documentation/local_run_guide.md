# Local Development Guide

Follow this workflow to run the Nirmaan Communication Tool locally.

---

## Prerequisites

* Python 3.9+
* Node.js 18+
* Git

---

## Step 1: Clone the Repository

```bash
git clone https://https://github.com/MrCoss/Nirmaan-Scorer
cd nirmaan-communication-tool
```

---

## Step 2: Run the Backend (FastAPI)

Navigate to backend:

```bash
cd backend
```

Create virtual environment:

### Windows

```bash
python -m venv venv
.\venv\Scripts\activate
```

### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

If Spacy model fails:

```bash
pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-3.7.1/en_core_web_sm-3.7.1-py3-none-any.whl
```

Start FastAPI server:

```bash
uvicorn app.main:app --reload
```

Backend runs at:

```
http://127.0.0.1:8000
```

---

## Step 3: Run the Frontend (React + Vite)

Open a new terminal.

Navigate:

```bash
cd frontend
```

Install packages:

```bash
npm install
```

Start dev server:

```bash
npm run dev
```

Frontend runs at:

```
http://localhost:5173
```

---

## Troubleshooting

### Backend crashes on startup

* Install Spacy model manually using the wheel above.
* If grammar tool fails, the system automatically switches to a safe dummy module.

### "API Connection Error" in UI

* Ensure FastAPI terminal is active.
* Check the browser Network tab to confirm the request is sent to the correct port.

---

# Scoring Formula & Logic

The scoring engine evaluates five competency parameters from the Nirmaan rubric.

### 1. Content & Structure (40%)

* Uses semantic similarity (SentenceTransformers) to detect required information such as Name, Age, and Hobbies, even if the phrasing differs.
* Validates greeting/salutation and checks narrative flow.

### 2. Speech Rate (10%)

* Computes Words Per Minute using transcript length and duration.
* Ideal window: **111–140 WPM**.

### 3. Language & Grammar (20%)

* Grammar: Evaluated using the LanguageTool public API.
* Vocabulary richness: Measured using Type-Token Ratio (TTR).

### 4. Clarity (15%)

* Detects filler words like "um", "uh", "like".
* Penalizes if filler words exceed 3% of total speech.

### 5. Engagement (15%)

* VADER sentiment analysis estimates enthusiasm and positive tone.
