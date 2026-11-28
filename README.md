# NLP-Based Resume Parser & Matcher

> Rank resumes against a job description using TF-IDF and Cosine Similarity — every core algorithm implemented from scratch in Python.

🚀 **Live Demo:** [https://nlp-resume.onrender.com](https://nlp-resume.onrender.com)

---

## Overview

NLP-Based Resume Parser & Matcher is a machine learning project designed to help recruiters identify the most relevant candidates for a job.

Recruiters can upload resumes, enter a job description, and instantly view candidates ranked by relevance. The system extracts skills, highlights skill gaps, and explains similarity scores through an interactive dashboard.

## Core Pipeline

```text
Resume → Tokenization → Stop Word Removal → Stemming → TF-IDF
                                                        |
                                                        v
                                                Cosine Similarity
                                                        |
                                                        v
                                                   Ranked Results
                                                        ^
                                                        |
Job Description → Tokenization → Stop Word Removal → Stemming → TF-IDF
```

## Key Features

- Resume parsing from PDF and DOCX files.
- Job description analysis.
- Automatic candidate ranking.
- TF-IDF vectorization implemented from scratch.
- Cosine similarity-based resume matching.
- Skill extraction and analysis.
- Identification of matched and missing skills.
- Interactive Streamlit dashboard.
- Candidate ranking visualizations.
- CSV export of candidate results.
- Sample resumes and job descriptions.
- Jupyter Notebook walkthrough.
- Unit testing and algorithm validation.

---

## Algorithms Implemented From Scratch

The core NLP and machine learning algorithms use Python libraries such as `math`, `re`, and `collections`.

| Algorithm | Description | Module |
|---|---|---|
| Term Frequency (TF) | Calculates term frequency | `src/vectorization/tf.py` |
| Inverse Document Frequency (IDF) | Calculates term importance | `src/vectorization/idf.py` |
| TF-IDF | Combines TF and IDF | `src/vectorization/tfidf.py` |
| Cosine Similarity | Measures document similarity | `src/similarity/cosine.py` |
| Porter Stemmer | Applies stemming rules | `src/preprocessing/stemmer.py` |
| Tokenizer | Cleans and tokenizes text | `src/preprocessing/tokenizer.py` |
| Stop Words | Removes common words | `src/preprocessing/stopwords.py` |

---

## Tech Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Machine Learning | TF-IDF, Cosine Similarity |
| NLP | Tokenization, Stemming, Stop Words |
| Frontend | Streamlit, HTML, CSS, JavaScript |
| Backend | Python, Flask |
| File Parsing | pdfplumber, python-docx |
| Visualization | Plotly |
| Notebook | Jupyter Notebook |
| Testing | pytest |
| Deployment | Render |
| Version Control | Git and GitHub |

---

## Project Structure

```text
NLP-Resume/
│
├── app.py
├── server.py
├── generate_report.py
├── requirements.txt
├── README.md
├── Procfile
├── render.yaml
│
├── src/
│   ├── preprocessing/
│   ├── vectorization/
│   ├── similarity/
│   └── parsers/
│
├── data/
│   ├── sample_resumes/
│   ├── sample_job_descriptions/
│   └── skills_database.json
│
├── notebooks/
│   └── walkthrough.ipynb
│
├── tests/
│
├── frontend/
│   └── index.html
│
└── e2e/
```

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mayank-kalra/NLP-Resume-.git
```

### 2. Navigate to the Project Directory

```bash
cd NLP-Resume-
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

Open your browser:

```text
http://localhost:8501
```

### 5. Run the Flask Backend

Alternatively, run the Flask application:

```bash
python server.py
```

Open:

```text
http://localhost:5000
```

### 6. Run Tests

```bash
python -m pytest tests/ -v
```

### 7. Explore the Jupyter Notebook

```bash
jupyter notebook notebooks/walkthrough.ipynb
```

---

## Dashboard Modules

| Module | Description |
|---|---|
| Candidate Rankings | Displays candidates ranked by similarity score |
| Skills Analysis | Shows matched, missing, and bonus skills |
| How It Works | Explains TF-IDF and cosine similarity calculations |
| Visualizations | Displays candidate comparison charts |

---

## Web API Endpoints

The Flask backend provides the following endpoints:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/health` | GET | Health check |
| `/api/samples` | GET | Retrieve sample resumes and job descriptions |
| `/api/parse` | POST | Parse uploaded documents |
| `/api/analyze` | POST | Analyze and rank resumes |

---

## Validation

The project includes unit tests that validate the custom TF-IDF and cosine similarity implementations against scikit-learn.

These tests help verify algorithm correctness and ranking results.

---

## Live Deployment

<https://nlp-resume.onrender.com>

**Try the application:** [NLP Resume Parser & Matcher](https://nlp-resume.onrender.com)

The project is deployed on Render.

---

## Author

**Mayank Kalra**

- GitHub: [@mayank-kalra](https://github.com/mayank-kalra)
- Repository: [NLP-Resume](https://github.com/mayank-kalra/NLP-Resume-)
- Live Application: [https://nlp-resume.onrender.com](https://nlp-resume.onrender.com)

---

⭐ If you find this project useful, consider giving it a star!
