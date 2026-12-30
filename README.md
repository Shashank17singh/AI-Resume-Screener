<div align="center">

# AI Resume Screener - Structured LLM Candidate Ranking

**An LLM-powered pipeline that parses PDF and DOCX resumes and job descriptions into structured Pydantic schemas, then ranks candidates by fit**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-Schema%20Validation-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-LLM%20Inference-F55036?style=for-the-badge&logoColor=white)

</div>

---

![AI Resume Screener System Architecture](AI-Resume-Screener.jpg)

> **Live Deployments:**
> * **Interactive Streamlit App:** [screen-resumes-ai.streamlit.app](https://screen-resumes-ai.streamlit.app/)

---

## Verified scope and validation

- **Functional / data scope:** The [file readers](file_readers.py) support **2 Resume document formats** (PDF and DOCX), with validated parsing and ranking in [pipeline.py](pipeline.py).
- **Automated validation:** 11 pytest tests passed ([GitHub Actions run, 2026-12-18](https://github.com/Shashank17singh/AI-Resume-Screener/actions/runs/50376071611), commit `1fd8c63`). No measured statement or branch coverage percentage was verified.
- **Measurement limits:** Inputs are user-provided; no labelled candidate-ranking corpus or verified accuracy, fairness or inference latency benchmark is committed. Ranking is assistive, not an automated hiring decision.

## Overview

AI Resume Screener automates initial technical candidate screening by converting unstructured job descriptions and diverse candidate resumes (PDF/DOCX) into typed, validated data schemas. It evaluates candidate qualifications against role requirements, measures hard and soft skill alignment, quantifies years of relevant experience, and highlights skill gaps through an interactive Streamlit dashboard.

The engine processes resumes in concurrent batches with cryptographic hashing cache layer and resilient exponential backoff calls to Groq's inference endpoints.

---

## Architecture Overview

```mermaid
graph TD
    subgraph "Input Layer"
    A[Job Description]
    B[Candidate Resumes PDF/DOCX]
    end

    subgraph "Processing Engine"
    B -->|pypdf / python-docx| C(Raw Text Extraction)
    C --> D{Prompt Injection}
    A --> D
    D -->|Strict JSON Schema| E(Groq LLM)
    E -->|Pydantic Validation| F[Structured Candidate Profile]
    end

    subgraph "Ranking Logic"
    F --> G(Scoring Algorithm)
    A --> G
    G --> H[Ranked Shortlist with Match Details]
    H --> I[Streamlit Dashboard]
    end

    classDef io fill:#f9f0ff,stroke:#8a2be2,stroke-width:2px,color:#000;
    classDef core fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000;
    classDef logic fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#000;

    class A,B,I io;
    class C,F,H core;
    class D,E,G logic;
```

```
Job Description (text)              Resumes (PDF / DOCX)
        │                                    │
        ▼                                    ▼
   LLM → JobDescription schema      pypdf / python-docx → raw text
        │                                    │
        │                                    ▼
        │                          LLM → Resume schema (cached by SHA-256)
        │                                    │
        └───────────────┬────────────────────┘
                        ▼
             LLM → MatchResult schema
       (score, matching/missing skills, verdict)
                        │
                        ▼
             Ranked Shortlist (Streamlit)
```

---

## Features

| Feature | Description |
| ------- | ----------- |
| **Structured JD Parsing** | Extracts role title, required/preferred skills, minimum experience, education, and key responsibilities |
| **Multi-Resume Batching** | Concurrently screens candidate batches in PDF and DOCX formats |
| **Schema-Driven Extraction** | Resumes are parsed into typed Pydantic models regardless of formatting or section conventions |
| **Groq-Powered LLM** | Structured JSON extraction via Groq inference |
| **Resilient Retry with Backoff** | API requests automatically retry with exponential backoff on rate limits |
| **Content-Addressable Caching** | Resumes are cached by file hash to eliminate duplicate extraction on subsequent job runs |
| **Per-File Error Isolation** | Corrupted or image-only documents are flagged and skipped without failing the batch |
| **Ranked Shortlist Dashboard** | Interactive Streamlit interface sorted by match percentage with missing skills highlighted |

---

## Technology Stack

| Component | Technology |
| --------- | ---------- |
| User Interface | Streamlit |
| Inference Engine | Groq API |
| Data Validation | Pydantic |
| Document Extraction | pypdf, python-docx |
| Packaging & Tools | pip, setuptools, ruff, pytest |
| Containerization | Docker |

---

## Project Structure

```
AI-Resume-Screener/
├── app.py              # Streamlit UI dashboard
├── pipeline.py          # Batch screening pipeline, error isolation, and caching
├── parsing.py           # Job description and resume parsing into Pydantic models
├── scorer.py            # Candidate vs. role alignment scoring
├── llm_client.py        # Groq client wrapper with exponential backoff
├── file_readers.py      # PDF and DOCX text extraction utilities
├── models.py            # Strict Pydantic schemas
├── tests/               # Automated test suite
├── Dockerfile           # Multi-stage container build
├── requirements.txt     # Python dependencies
└── README.md
```

---

## Setup and Installation

### Prerequisites

- Python 3.11+
- A [Groq API key](https://console.groq.com/keys)

### 1. Clone the repository

```bash
git clone https://github.com/Shashank17singh/AI-Resume-Screener.git
cd AI-Resume-Screener
```

### 2. Install dependencies

```bash
pip install -e .
```

### 3. Configure environment variables

```bash
cp .env.example .env
# Edit .env and supply your API key:
# GROQ_API_KEY=your_api_key_here
```

### 4. Run the application

```bash
streamlit run app.py
```

---

## Running the Tests

Run the test suite using pytest:

```bash
pytest
```

Run static linting with ruff:

```bash
ruff check .
```

---

## Deployment

The application includes a production Dockerfile configured to run as a non-root user:

```bash
docker build -t ai-resume-screener .
docker run -p 8501:8501 -e GROQ_API_KEY=your_key ai-resume-screener
```

Live deployment is hosted on Streamlit Community Cloud at [screen-resumes-ai.streamlit.app](https://screen-resumes-ai.streamlit.app/).

---

## Operational Considerations & Limitations

- **Scoring Determinism**: Semantic matching scores incorporate qualitative LLM evaluation; low-temperature inference is enforced to maintain consistent scoring distributions across evaluations.
- **Document Preprocessing**: Scanned or rasterized PDF resumes lacking an embedded text layer require optical character recognition (OCR) preprocessing prior to text ingestion.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
