# TenderAutomation

A Python application for downloading, extracting, parsing, and analyzing tender documents with configurable AI providers and Google integrations.

## Project layout

- `main.py` contains the application entry point.
- `app/models` contains domain models.
- `app/services` contains integrations, parsers, AI providers, storage, and workflow orchestration.
- `data` stores generated tender-analysis artifacts.
- `tests` contains service-level test modules.

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

Set provider keys and Google credentials in `settings.json` before enabling external integrations. Never commit real credentials.
