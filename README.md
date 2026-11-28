
# NLP-Based Resume Parser & Matcher

> Rank resumes against a job description using TF-IDF and Cosine Similarity — every core algorithm written from scratch in Python.

🔗 **Live Demo:** [NLP Resume Matching](https://nlp-based-resume-matching.streamlit.app/)

---

## Overview

NLP-Based Resume Parser & Matcher is a machine learning project that helps recruiters identify the most relevant candidates for a job.

Recruiters can paste a job description, upload resumes, and instantly see candidates ranked by relevance. The system extracts skills, highlights skill gaps, and explains why each similarity score was assigned through an interactive dashboard.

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

## What Makes This Project Special?

The core NLP and machine learning algorithms are implemented from scratch using Python libraries such as `math`, `re`, and `collections`.

No scikit-learn, spaCy, or NLTK is used for the core runtime algorithms.

### Algorithms Implemented

| Algorithm | Description | Module |
|---|---|---|
| Term Frequency (TF) | Calculates the frequency of each term | `src/vectorization/tf.py` |
| Inverse Document Frequency (IDF) | Measures the importance of terms | `src/vectorization/idf.py` |
| TF-IDF | Combines TF and IDF scores | `src/vectorization/tfidf.py` |
| Cosine Similarity | Measures similarity between resumes and job descriptions | `src/similarity/cosine.py` |
| Porter Stemmer | Applies suffix-stripping rules | `src/preprocessing/stemmer.py` |
| Tokenizer | Cleans and tokenizes text | `src/preprocessing/tokenizer.py` |
| Stop Words | Removes commonly used words | `src/preprocessing/stopwords.py` |

---

## Features

- Resume parsing from PDF and DOCX files.
- Job description analysis.
- Automatic candidate ranking.
- TF-IDF vectorization from scratch.
- Cosine similarity-based matching.
- Skill extraction and analysis.
- Identification of matched and missing skills.
- Interactive Streamlit dashboard.
- Resume ranking visualizations.
- CSV export of candidate results.
- Sample resumes and job descriptions.
- Jupyter Notebook walkthrough.
- Unit tests and validation against scikit-learn.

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

Open your browser and visit:

```text
http://localhost:8501
```

### 5. Run the Flask Backend

Alternatively, run the HTML frontend with Flask:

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

## Validation

The project includes tests that validate the custom TF-IDF and cosine similarity implementation against scikit-learn.

The validation tests help verify the correctness of the algorithms and ranking results.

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

## Live Demo

Try the deployed application:

**[NLP-Based Resume Matching – Live Demo](https://nlp-based-resume-matching.streamlit.app/)**

---

## Author

**Mayank Kalra**

GitHub: [@mayank-kalra](https://github.com/mayank-kalra)

Project Repository: [NLP-Resume](https://github.com/mayank-kalra/NLP-Resume-)

---

⭐ If you find this project useful, consider giving it a star!
