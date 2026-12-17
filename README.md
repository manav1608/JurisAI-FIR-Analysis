# JurisAI FIR Analysis

A Flask application that analyzes First Information Report (FIR) text and predicts potentially relevant Indian Penal Code (IPC) sections.

> **Important:** This is an experimental decision-support project, not legal advice or an official police system. Predictions can be wrong or incomplete; qualified legal professionals must independently verify every result. Do not enter real, identifiable, confidential, or sensitive case information.

## Features

- User registration and login backed by a local SQLite database.
- Text-based FIR analysis and IPC section prediction.
- IPC section descriptions from `data/ipc_reference.json`.
- Optional Gemini API integration for additional analysis.
- User-submitted FIR records are written to local Excel files.

## Repository contents and data handling

This public repository intentionally excludes user databases, spreadsheets, notebooks, case datasets, and serialized model files. Do not commit any case records, personal information, credentials, or model artifacts trained on data you are not authorized to share.

The application expects a compatible model package at `models/improved_ipc_model.pkl` or `models/balanced_ipc_model.pkl`. Model files are not included; without one, model-based predictions are unavailable. Training scripts are provided, but the datasets they expect are not.

## Requirements

- Python 3.10 or later
- A compatible model file for model-based predictions
- A Gemini API key only if using the optional Gemini integration

## Setup

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
```

Set `FLASK_SECRET_KEY` in `.env` to a unique random value. For example:

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
```

Set `GEMINI_API_KEY` in `.env` if you want to use Gemini. Never commit `.env` or paste secret values into issues.

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
```

Generate and set a unique `FLASK_SECRET_KEY` in `.env`:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

## Run locally

From the repository root, activate the virtual environment and run:

```bash
python app.py
```

The development server listens on `http://127.0.0.1:5050`. `FLASK_DEBUG=1` enables Flask debug mode; keep it disabled outside local development. SQLite and generated spreadsheets are stored locally and ignored by Git.

## Tests

Run the syntax check used by CI:

```bash
python -m compileall -q app.py scripts
```

## Privacy and security

- Use only synthetic or explicitly authorized data for development and model training.
- Keep credentials, databases, spreadsheets, datasets, and model files out of public commits.
- Treat predictions as unverified suggestions; this software is not a substitute for legal judgment.
