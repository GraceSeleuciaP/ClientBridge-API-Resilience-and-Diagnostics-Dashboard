# ClientBridge – API Resilience and Diagnostics Dashboard

## Project Overview

ClientBridge is a Python-based internal dashboard developed as part of Week 3 of my Remote Forward Deployed Engineer Internship at SkillMe.

Building on the Week 2 version, this milestone focuses on improving the reliability, observability, and troubleshooting capabilities of a third-party API integration dashboard.

The application integrates the Open-Meteo weather API to retrieve information for multiple destinations while providing mechanisms to handle API failures, monitor application events, and investigate issues.

## Week 3 Objectives

The main objective of Week 3 was to test how an API-integrated application behaves under unreliable conditions and make troubleshooting easier.

## Key Features

- **Third-Party API Integration:** Retrieves weather information using the Open-Meteo API.
- **Configuration-Driven Dashboard:** Manages multiple destinations through a JSON configuration file.
- **API Failure Simulation:** Simulates rate limits and partial outages to test application resilience.
- **Structured JSON Logging:** Records application events in a structured format for easier investigation.
- **Diagnostics View:** Provides visibility into application and API-related issues.
- **Retry Mechanism:** Handles temporary API failures through retry logic.
- **Stale-Data Handling:** Helps users identify previously retrieved data when fresh API information is unavailable.
- **Error Isolation:** Prevents an individual destination failure from interrupting the entire dashboard.
- **Automated Testing:** Tests application behavior under normal and simulated failure conditions.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Interactive dashboard |
| Open-Meteo API | Weather data integration |
| REST API | External data communication |
| JSON | Configuration and structured logs |
| Python Logging | Application monitoring |
| Unittest | Automated testing |

## Getting Started

### Prerequisites

- Python 3.10 or newer
- pip
- Git

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd ClientBridge-API-Resilience-and-Diagnostics-Dashboard
```

### 3. Create a Virtual Environment

For Windows:

```powershell
py -3.14 -m venv .venv
```

### 4. Activate the Virtual Environment

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 6. Run Automated Tests

```bash
python -m unittest discover -s tests -v
```

### 7. Launch the Dashboard

```bash
streamlit run app.py
```

Open the local application in your browser:

`http://localhost:8501`

## Testing and Reliability

The Week 3 milestone focuses on testing application behavior under different conditions, including:

- Successful API responses.
- Simulated rate-limit responses.
- Partial API outages.
- Destination-specific failures.
- Retry and recovery behavior.
- Logging and diagnostics during failures.
- Stale-data handling when fresh data cannot be retrieved.

The automated test suite helps verify that the application handles these scenarios without allowing individual failures to crash the entire dashboard.

## Learning Outcomes

Through this milestone, I gained practical experience in:

- Understanding API rate limits and service interruptions.
- Testing application resilience through failure simulation.
- Implementing structured JSON logging.
- Using application logs for root-cause investigation.
- Building diagnostics into an internal dashboard.
- Improving error handling and recovery mechanisms.
- Writing automated tests for failure scenarios.
- Thinking from a client-support and troubleshooting perspective.

## Project Information

**Project:** ClientBridge – Third-Party API Integration Dashboard

**Organization:** SkillMe

**Program:** Remote Forward Deployed Engineer Internship

**Milestone:** Week 3

**Focus:** API Resilience, Structured Logging, Diagnostics and Root-Cause Investigation

---

Built as part of my ongoing journey in software engineering, API integration, and practical problem-solving. 🚀
