# Resume Matching Engine using TF-IDF & Cosine Similarity

## 🚀 Overview

This project implements a complete **AI-powered Resume Matching Engine** built for the **Redrob AI Campus Hackathon**.

The system processes noisy resume skill datasets, normalizes inconsistent skill names, generates TF-IDF vectors for resumes, creates binary vectors for Job Descriptions (JDs), computes cosine similarity scores, and ranks the most suitable candidates for each role.

The implementation strictly follows all constraints and mathematical formulas provided in the official problem statement.

---

# 🎯 Objective

The goal of this project is to simulate how modern recruitment systems intelligently match candidates with job requirements using:

- Natural Language Processing concepts
- Information Retrieval techniques
- Vector Space Models
- Similarity Scoring Algorithms

---

# 🧠 Core Concepts Used

This project demonstrates practical implementation of:

- Skill Normalization
- Alias Mapping
- Deduplication
- Vocabulary Construction
- TF (Term Frequency)
- DF (Document Frequency)
- IDF (Inverse Document Frequency)
- TF-IDF Vectorization
- Binary Vector Encoding
- Cosine Similarity
- Candidate Ranking Systems

---

# ⚙️ Problem Workflow

The engine follows the complete pipeline below:

```text
Raw Resume Skills
        ↓
Skill Normalization
        ↓
Alias Mapping
        ↓
Deduplication
        ↓
Vocabulary Construction
        ↓
TF-IDF Vector Generation
        ↓
JD Binary Vector Creation
        ↓
Cosine Similarity Computation
        ↓
Top Candidate Ranking
```

---

# 📌 Features

## ✅ Skill Normalization

The system cleans noisy and inconsistent skill data such as:

```text
Pyhton → python
Reacts → react
kubernates → kubernetes
```

---

## ✅ Alias Mapping

Multiple variations of the same skill are converted into a canonical representation.

Example:

```text
MachineLearning
machine learning
ML
sklearn
```

All become:

```text
machine_learning
```

---

## ✅ Deduplication

Duplicate skills inside a resume are automatically removed to ensure accurate TF calculation.

---

## ✅ TF-IDF Vectorization

Each resume is transformed into a numerical vector representation using the exact formulas provided in the hackathon PDF.

### TF Formula

```math
TF = 1 / N
```

Where:
- `N` = number of unique skills in the resume

---

### IDF Formula

```math
IDF(skill) = ln(10 / DF(skill))
```

Where:
- `DF(skill)` = number of resumes containing the skill

---

### TF-IDF Formula

```math
TFIDF = TF × IDF
```

---

## ✅ Binary Vector Representation for Job Descriptions

Each Job Description is represented using a binary vector:

- `1` → required skill present
- `0` → skill absent

---

## ✅ Cosine Similarity Matching

The similarity between resumes and JDs is computed using cosine similarity.

### Formula

```math
Cosine(A, B) = (A · B) / (|A| × |B|)
```

This enables intelligent ranking based on skill alignment.

---

# 📂 Project Structure

```text
resume-matching-engine/
│
├── main.py
├── README.md
└── problem_statement.pdf
```

---

# 🛠️ Technologies Used

- Python 3
- Standard Python Libraries Only
  - `math`
  - `collections`

No external libraries such as:
- NumPy
- Pandas
- Scikit-learn

were used, as per hackathon constraints.

---

# 📊 Mathematical Intuition

## 🔹 TF (Term Frequency)

Measures how strongly a skill is represented inside a resume.

---

## 🔹 DF (Document Frequency)

Measures how many resumes contain a particular skill.

---

## 🔹 IDF (Inverse Document Frequency)

Measures how rare and valuable a skill is across all resumes.

Rare skills receive higher importance scores.

---

## 🔹 Cosine Similarity

Measures how closely a candidate’s skill profile aligns with a Job Description.

Higher cosine similarity indicates better candidate-job alignment.

---

# 📈 Example Output

```text
JD-1 — Kakao (ML Engineer)
Sneha Patel(0.82), Karan Mehta(0.71), Arjun Sharma(0.66)

JD-2 — Naver (Backend Engineer)
Rahul Gupta(0.91), Ananya Krishnan(0.54), Priya Nair(0.31)

JD-3 — Line (Frontend Engineer)
Aditya Kumar(0.89), Priya Nair(0.76), Ananya Krishnan(0.58)
```

> Note: Scores above are illustrative.

---

# 🧩 Challenges Solved

This project addresses several real-world recruitment challenges:

- Noisy skill spellings
- Inconsistent technology naming
- Duplicate skills
- Skill rarity weighting
- Candidate ranking automation
- High-dimensional vector comparison

---

# 💡 Real-World Applications

This system can be extended for:

- AI Resume Screening Systems
- ATS (Applicant Tracking Systems)
- LinkedIn-style Recommendation Engines
- Talent Matching Platforms
- HR Automation Tools
- Recruitment Intelligence Systems

---

# 🔥 Key Learnings

Through this project, the following concepts were deeply explored:

- Information Retrieval Systems
- Text Vectorization
- Feature Engineering
- Vector Similarity Search
- Practical NLP Foundations
- Ranking Algorithms
- Mathematical Representation of Text Data

---

# 🏆 Hackathon Compliance

This implementation fully complies with all hackathon requirements:

✅ Exact alias mapping used  
✅ Exact TF-IDF formulas used  
✅ No smoothing in IDF  
✅ Alphabetically sorted vocabulary  
✅ Binary JD vectors  
✅ No external ML libraries  
✅ Correct tie-breaking logic  
✅ Top-3 ranking generation

---

# 👨‍💻 Author

**Ritik Verma**  
B.Tech CSE (Artificial Intelligence)  
Maharaja Agrasen Institute of Technology

---

# 🌟 Final Note

This project demonstrates how classical Information Retrieval techniques like TF-IDF and cosine similarity can be applied to build intelligent recruitment systems capable of ranking candidates based on semantic skill relevance and job alignment.