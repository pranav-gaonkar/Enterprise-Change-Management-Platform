# Enterprise Change Management Platform

A Streamlit-based system for managing infrastructure changes with secure authentication, risk analysis, SLA tracking, and CI dependency visualization.

## Tech Stack
- Python, Streamlit
- SQLite
- NetworkX, PyVis
- bcrypt (authentication)
- Pytest (testing)

## Features
- Role-based authentication with OTP
- Change request workflow with CAB approval
- Risk scoring engine
- Blackout window validation
- SLA monitoring and escalation
- CI dependency graph visualization

## Project Overview
This platform supports the end-to-end change management lifecycle for infrastructure or IT operations. Users can register or log in securely, submit change requests, and route those changes through a CAB review process. The system tracks approval status, enforces blackout windows, computes risk scores, records audit activity, and shows dependency and impact maps for configuration items.

## Key Modules
- `app.py` - Streamlit UI and page navigation
- `auth.py` - User registration, password hashing, OTP generation, and login checks
- `change_requests.py` - Change submission, risk scoring, workflow updates, and SLA deadline assignment
- `cab_approval.py` - CAB approval and rejection handling
- `blackout.py` - Blackout window management and conflict detection
- `sla_engine.py` - SLA breach checks and escalation logging
- `database.py` - SQLite schema creation and connection handling
- `utils.py` - Change ID generation and audit logging

## Getting Started
### Prerequisites
- Python 3.10+ recommended

### Install Dependencies
```bash
pip install -r requirements.txt
```

### Run the App
```bash
streamlit run app.py
```

### Run Tests
```bash
pytest
```

## Notes
- The application stores data in a local SQLite database under `data/change_management.db`.
- The first launch creates an admin account automatically with username `admin` and password `admin`.
