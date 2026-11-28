# AI-Powered Resume Parser & Candidate Matching System

An LLM-powered application that extracts structured information from resumes and job descriptions, evaluates candidate-job compatibility, generates matching scores, and ranks candidates based on their relevance to a given job role.

Built using **Python, Groq API, Pydantic, PyPDF, and python-docx**.

---

Table of Contents

- Overview
- Problem Statement
- Key Features
- How It Works
- System Architecture
- Technology Stack
- Project Structure
- Installation and Setup
- Environment Configuration
- Execution
- Example Output
- Current Limitations
- Future Enhancements
- Security and Privacy

---

## 1. Overview

Recruiters often receive hundreds or thousands of resumes for a single job opening. Manually reviewing each resume and comparing candidates against job requirements can be time-consuming and inefficient.

This project explores how Large Language Models (LLMs) can automate parts of the recruitment screening process.

The application uses an LLM through the Groq API to:

1. Extract structured information from job descriptions.
2. Parse resumes and identify relevant candidate information.
3. Convert unstructured resume content into structured JSON data.
4. Compare candidate profiles against job requirements.
5. Generate compatibility scores and matching insights.
6. Rank candidates based on their matching scores.

The objective is to make preliminary resume screening more efficient by transforming unstructured documents into structured, machine-readable information.

## 2. Problem Statement

Traditional resume screening involves several repetitive activities:

- Reading resumes individually.
- Identifying technical and non-technical skills.
- Extracting educational qualifications and work experience.
- Understanding job requirements.
- Comparing candidate profiles against job descriptions.
- Shortlisting relevant candidates.

Performing these tasks manually can introduce inconsistencies and consume significant recruiter time.

This project addresses these challenges by using LLM-based information extraction and candidate-job matching.

## 3. Key Features

### 3.1 Job Description Parsing

The application processes a job description using an LLM and extracts structured information.

The extracted fields include:

- Job role
- Required skills
- Preferred skills
- Minimum experience
- Educational requirements
- Job responsibilities

The extracted information is validated using Pydantic models.

### 3.2 Resume Parsing

The application extracts text from supported resume formats:

- PDF using PyPDF
- DOCX using python-docx

The extracted text is passed to an LLM to identify structured candidate information.

Information includes:

- Candidate name
- Email address
- Phone number
- Total years of experience
- Technical and professional skills
- Work experience
- Educational qualifications
- Projects
- Certifications

### 3.3 Structured Data Validation

The application uses Pydantic models to define the expected structure of extracted information.

This helps ensure that the data returned by the LLM conforms to predefined fields and data types.

### 3.4 Candidate-Job Matching

The application compares parsed candidate information against the extracted job requirements.

The matching process considers:

- Required skill compatibility
- Preferred skill compatibility
- Relevant experience
- Educational requirements
- Overall relevance to the job description

### 3.5 Candidate Scoring

An LLM generates a candidate compatibility score between 0 and 100.

The result also includes matching details, missing skills, experience-related observations, and a final suitability verdict.

The score is an LLM-generated assessment, not a statistically calibrated probability of hiring success.

### 3.6 Candidate Ranking

After evaluating the resumes, the application sorts candidates in descending order based on their matching scores.

It displays the highest-ranked and lowest-ranked candidates to help understand the relative matching results.

---

## 4. How It Works

The application follows a document-processing and candidate-evaluation workflow.

### Step 1: Job Description Input

A job description is provided to the application.

Currently, the job description is defined within the Python implementation.

### Step 2: Job Description Extraction

The Groq API processes the job description and extracts relevant information.

The response is converted into JSON and validated using a Pydantic model.

### Step 3: Resume Upload and Text Extraction

The application reads resumes from the designated `resumes/` directory.

Depending on the file extension:

- PDF documents are processed using PyPDF.
- DOCX documents are processed using python-docx.

### Step 4: Resume Information Extraction

The extracted resume text is sent to the LLM.

The model identifies candidate details and converts them into structured data using the defined Resume schema.

### Step 5: Candidate Evaluation

The application compares the structured candidate profile against the job requirements.

The LLM evaluates skill compatibility, experience, education, and overall relevance.

### Step 6: Score Generation

A matching score and detailed evaluation are generated for each candidate.

### Step 7: Candidate Ranking

All evaluated candidates are sorted by their matching scores.

The application displays the top-performing and lowest-performing candidates based on the generated scores.

---

## 5. System Architecture

The current implementation follows a Python-based processing workflow.

```text
             Job Description
                    |
                    v
             Groq LLM API
                    |
                    v
          Structured JD Extraction
                    |
                    v
             Pydantic Validation
                    |
                    |
                    v
          Candidate Requirements
                    |
                    |
   ---------------------------------
   |               |               |
Resume 1         Resume 2        Resume N
   |               |               |
   v               v               v
 PDF/DOCX       PDF/DOCX        PDF/DOCX
 Extraction     Extraction      Extraction
   |               |               |
   v               v               v
 Groq LLM       Groq LLM        Groq LLM
   |               |               |
   v               v               v
Structured      Structured      Structured
Resume Data     Resume Data     Resume Data
   |               |               |
   ---------------------------------
                    |
                    v
          Candidate Evaluation
                    |
                    v
           Matching Score
                    |
                    v
            Candidate Ranking
                    |
                    v
              Final Results
```

**Architecture note:** This represents the current script-based implementation. A dedicated REST API, database, frontend, and asynchronous processing layer are not yet part of the current implementation.

---

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Groq API | LLM inference and information extraction |
| Pydantic | Structured data models and validation |
| PyPDF | Extracting text from PDF resumes |
| python-docx | Extracting text from DOCX resumes |
| python-dotenv | Loading environment variables |
| JSON | Structured LLM response processing |
| uv | Python project and dependency management |

### LLM Model

The current implementation uses:

`openai/gpt-oss-120b`

The model is accessed through the Groq API.

---

## 7. Project Structure

```text
AI-powered-ResumeParser/
│
├── resumes/
│   └── Place your PDF/DOCX resumes here
│
├── .venv/
│
├── .env                  # Local API credentials (not committed)
├── .env.example          # Environment variable template
├── .gitignore
│
├── main.py
├── resume_parser.py
│
├── pyproject.toml
├── uv.lock
├── .python-version
│
└── README.md
```

**Note:** The `.venv/` directory and `.env` file are local development resources and should not be uploaded to GitHub.

---

## 8. Installation and Setup

### Prerequisites

Before running the application, ensure that you have:

- Python installed.
- Git installed.
- A Groq API account.
- A Groq API key.
- uv installed for dependency management.

### Step 1: Clone the repository

```bash
git clone https://github.com/adityaxkullu/AI-powered-ResumeParser.git
```

Navigate into the project directory:

```bash
cd AI-powered-ResumeParser
```

### Step 2: Create a virtual environment

Using uv:

```bash
uv venv
```

### Step 3: Install dependencies

```bash
uv sync
```

This installs the dependencies defined in the project configuration.

### Step 4: Activate the virtual environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

For Linux/macOS:

```bash
source .venv/bin/activate
```

---

## 9. Environment Configuration

The application requires a Groq API key to communicate with the LLM.

Create a `.env` file in the project root directory:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Replace the placeholder with your actual API key.

The application loads the key using python-dotenv:

```python
from dotenv import load_dotenv
import os

load_dotenv()

api_key = os.getenv("GROQ_API_KEY")
```

**Important:** Never commit your actual `.env` file or API credentials to GitHub.

---

## 10. Execution

After completing the installation and environment configuration, run the resume processing script:

```bash
uv run python resume_parser.py
```

Alternatively, if your virtual environment is activated:

```bash
python resume_parser.py
```

Place the PDF or DOCX resumes you want to evaluate inside the `resumes/` directory.

The application processes the resumes, evaluates their compatibility with the configured job description, and displays the resulting candidate rankings in the terminal.

---

## 11. Example Output

The following is an illustrative representation of the type of results produced by the application, not an actual execution transcript.

```text
========================================
       CANDIDATE MATCHING RESULTS
========================================

Candidate: Candidate A
Matching Score: 88/100

Matching Skills:
- Python
- REST APIs
- SQL

Missing Skills:
- AWS

Experience Evaluation:
Relevant experience identified.

Final Verdict:
Strong Match

----------------------------------------

Candidate: Candidate B
Matching Score: 72/100

Matching Skills:
- Python
- SQL

Missing Skills:
- AWS
- Docker

Final Verdict:
Moderate Match

========================================
             TOP CANDIDATES
========================================

1. Candidate A - 88/100
2. Candidate B - 72/100
```

Actual results depend on the input resumes, job description, and LLM responses.

---

## 12. Current Limitations

The current implementation is an early-stage, script-based project.

Some existing limitations include:

- Job descriptions are currently defined within the Python implementation rather than uploaded dynamically.
- Resume processing is performed through a local directory.
- The application does not currently expose REST API endpoints.
- Candidate information and evaluation results are not persisted in a database.
- Matching scores are generated by an LLM and may vary between executions.
- The application depends on external LLM API availability.
- Fixed delays are used between API calls to manage request pacing.
- There is no dedicated frontend or recruiter dashboard.
- Comprehensive automated testing and production-grade error handling are still areas for improvement.

---

## 13. Future Enhancements

The following improvements are planned to evolve the project into a more complete resume-screening application.

### Backend Development

- Integrate FastAPI to expose reusable REST API endpoints.
- Implement resume upload and job description upload endpoints.
- Separate document parsing, extraction, and matching into independent services.
- Introduce structured exception handling and API response validation.

### Database Integration

- Integrate PostgreSQL to store candidate profiles.
- Persist job descriptions and matching results.
- Maintain candidate evaluation history.

### Improved Matching Engine

- Introduce semantic similarity using embedding models.
- Explore vector databases for efficient candidate retrieval.
- Improve explainability of matching scores.
- Develop configurable job-specific evaluation criteria.

### Performance and Reliability

- Introduce asynchronous processing for multiple resume uploads.
- Add API rate-limit handling and retry mechanisms.
- Implement logging and monitoring.
- Add automated unit and integration tests.

###  Frontend Development

- Develop a recruiter dashboard.
- Enable dynamic job description submission.
- Display candidate profiles and matching insights.
- Provide candidate filtering and ranking functionality.

---

## 14. Security and Privacy

Resumes may contain personally identifiable information, including names, email addresses, phone numbers, and employment history.

Therefore:

- Never commit API keys or secrets to version control.
- Do not publish real candidate resumes without appropriate permission.
- Use synthetic or anonymized resumes for demonstrations.
- Protect uploaded documents and extracted candidate information.
- Review third-party API data-handling policies before processing sensitive documents.

This project is intended as an educational and technical exploration of LLM-powered resume screening. Its generated scores should not be treated as the sole basis for employment decisions.

---

## 15. Contribution and Development

Contributions and suggestions for improving the project are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test the implementation.
5. Submit a pull request.

For example:

```bash
git checkout -b feature/fastapi-integration
```

---

## 16. Author

**Aditya Kulshrestha**

GitHub: [@adityaxkullu](https://github.com/adityaxkullu)

Project Repository: [AI-powered-ResumeParser](https://github.com/adityaxkullu/AI-powered-ResumeParser)

---

*Built as a learning project exploring Python, Large Language Models, structured data extraction, and AI-assisted candidate matching.*
