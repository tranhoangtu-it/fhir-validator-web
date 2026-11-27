# fhir-validator-web

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![HL7 FHIR](https://img.shields.io/badge/HL7%20FHIR-R4-E11D48?style=flat-square)](https://hl7.org/fhir/R4/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Web UI and Flask API for validating HL7 FHIR R4 resources (JSON & XML) against Japanese Implementation Guides (**JP-Core**, **JPFHIR Terminology**, and **JP-eCSCLINS**).

## Features

- **Official HL7 FHIR Validator Integration** — Wraps `validator_cli.jar` via Flask (`/api/validate`) for standards-compliant validation.
- **Japanese IG Bundle Support** — Pre-configured for `jp-core.r4-1.1.2-clins.tgz`, `jpfhir-terminology.r4-1.3.0.tgz`, and `jp-eCSCLINS.r4-1.10.0.tgz`.
- **Multi-Language Diagnostics** — Supports `en` (`en-US`), `ja` (`ja-JP`), and `vi` validation output formatting.
- **Zero-Build Web Frontend** — Lightweight static HTML/JS/CSS validator interface served directly by Flask.

## Architecture

```mermaid
flowchart LR
  UI[frontend/index.html + script.js] -->|POST /api/validate| Flask[backend/app.py - Flask + CORS]
  Flask -->|Write payload| Target[/app/targets/input_data.json]
  Flask -->|Subprocess| JAR[validator_cli.jar]
  IGs[(validator-data/packages/ JP-Core + JPFHIR + eCSCLINS)] --> JAR
  JAR -->|OperationOutcome JSON/Logs| Flask --> UI
```

## Project Structure

```text
fhir-validator-web/
├── backend/
│   ├── app.py               # Flask server exposing / and /api/validate
│   └── requirements.txt     # Flask & Flask-Cors dependencies
├── frontend/
│   ├── index.html           # Interactive validator UI
│   ├── script.js            # Payload submission & issue rendering
│   └── style.css            # Stylesheet
├── validator-data/          # Pre-staged HL7 base & JP-Core IG packages
└── Dockerfile               # Containerized runtime with Java + Python
```

## Quick Start

### Using Docker

```bash
docker build -t fhir-validator-web .
docker run -p 5000:5000 fhir-validator-web
```

### Local Development

```bash
pip install -r backend/requirements.txt
python backend/app.py
```

Open `http://localhost:5000` in your browser and paste a FHIR R4 JSON or XML resource to validate.

## License

See [LICENSE](./LICENSE) for details.
