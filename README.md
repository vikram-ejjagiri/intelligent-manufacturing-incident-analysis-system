# Intelligent Manufacturing Incident Assistant

A highly readable, AI-powered command-line tool for classifying manufacturing incidents, estimating risk severity, and recommending corrective actions.

## 📌 Contents

1. [Project Summary](#project-summary)
2. [Why This Project Exists](#why-this-project-exists)
3. [Who Should Use It](#who-should-use-it)
4. [Repository Contents](#repository-contents)
5. [Installation](#installation)
6. [Usage](#usage)
7. [How It Works](#how-it-works)
8. [Example Incident Flow](#example-incident-flow)
9. [Extending the Project](#extending-the-project)
10. [Dependencies](#dependencies)
11. [Future Improvements](#future-improvements)
12. [Contribution & License](#contribution--license)

## Project Summary

This project provides a simple, user-friendly incident assistant for manufacturing operations:

- Accepts an incident description typed in plain language
- Uses zero-shot natural language classification to identify the incident category
- Computes a severity level for rapid triage
- Displays an actionable recommendation aligned with the detected issue

It helps operations, maintenance, and reliability teams move from incident detection to response guidance quickly.

## Why This Project Exists

Manufacturing incidents are often reported as unstructured text from operators, technicians, or automated sources. This tool solves that problem by:

- Turning free-form incident descriptions into categorized issue types
- Reducing the time spent diagnosing recurring manufacturing problems
- Providing a clear, immediate next step for response
- Offering a low-effort way to experiment with AI in industrial settings

## Who Should Use It

This repository is useful for:

- Manufacturing engineers and plant operators
- Maintenance supervisors and incident response teams
- AI/ML practitioners exploring industrial applications
- Developers building quick prototypes for incident triage

## Repository Contents

- `app.py` — Main Python script that runs the incident assistant
- `requirements.txt` — Required Python packages
- `incident_logs/` — Placeholder folder for future incident logging or dataset storage
- `README.md` — Project documentation and instructions

## Installation

### Prerequisites

- Python 3.8 or later
- Internet access for the initial model download
- Optional: Git for cloning the repository

### Setup

1. Clone the repository:

```bash
git clone https://github.com/<your-username>/intelligent-manufacturing-incident-assistant.git
cd intelligent-manufacturing-incident-assistant
```

2. Create a virtual environment:

```bash
python -m venv venv
```

3. Activate the virtual environment (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

> If `requirements.txt` does not contain packages, run:
> `pip install transformers torch`

## Usage

Run the application from the project directory:

```bash
python app.py
```

Type an incident description when prompted. The app will analyze it and print a formatted incident report.

### Example Input

```text
The conveyor belt stopped suddenly and smoke was visible near the motor.
```

### Expected Output

```text
--- INCIDENT ANALYSIS REPORT ---
Incident: The conveyor belt stopped suddenly and smoke was visible near the motor.
Predicted Category: Overheating
Confidence Score: 88.12%
Severity Level: HIGH
Recommended Action: Inspect cooling systems and reduce operational load.
```

## How It Works

The application uses Hugging Face Transformers to perform zero-shot classification on free-form incident text.

### System Architecture

The application follows a linear incident-processing pipeline from raw text input to decision support output:

```text
Manufacturing Incident Report
                │
                ▼
      Text Preprocessing
                │
                ▼
     Transformer Pipeline
                │
                ▼
   Zero-Shot Classification
                │
                ▼
     Severity Assessment
                │
                ▼
 Engineering Recommendation
                │
                ▼
     Decision Support Output
```

This architecture shows the end-to-end flow:

- **Manufacturing Incident Report**: raw issue description entered by the user
- **Text Preprocessing**: normalizes input and prepares it for inference
- **Transformer Pipeline**: loads the `facebook/bart-large-mnli` model and performs classification
- **Zero-Shot Classification**: maps the incident to predefined categories
- **Severity Assessment**: assigns risk levels based on category
- **Engineering Recommendation**: selects a relevant response action
- **Decision Support Output**: displays the final report for the user

### Workflow

1. The user enters a manufacturing incident description.
2. The code calls `pipeline("zero-shot-classification")` with `facebook/bart-large-mnli`.
3. The model compares the text against predefined categories.
4. The top-scoring category is selected.
5. Severity is mapped based on that category.
6. A recommendation is shown.

### Supported Incident Categories

The current set of categories is:

- Mechanical Failure
- Electrical Issue
- Sensor Malfunction
- Software Error
- Overheating
- Production Delay
- Safety Risk

### Severity Logic

Severity is inferred using category risk:

- `HIGH`: Safety Risk, Overheating, Electrical Issue
- `MEDIUM`: All other categories

### Recommendation Mapping

Each category returns a concise recommended action, such as:

- Mechanical Failure → Inspect moving components and mechanical joints.
- Electrical Issue → Check wiring, voltage fluctuations, and connectors.
- Sensor Malfunction → Recalibrate or replace affected sensors.
- Software Error → Review system logs and restart control software.
- Overheating → Inspect cooling systems and reduce operational load.
- Production Delay → Analyze bottlenecks in workflow scheduling.
- Safety Risk → Immediately stop operation and inspect safety systems.

## Example Incident Flow

### Input

`Pump pressure dropped suddenly and alarm indicated a hydraulic leak.`

### Process

- The model evaluates the text against all labels.
- The highest probability label is selected.
- Severity and recommendation are derived.

### Output

- Predicted Category: `Mechanical Failure`
- Confidence Score: `90.34%`
- Severity Level: `MEDIUM`
- Recommended Action: `Inspect moving components and mechanical joints.`

## Extending the Project

### Add New Categories

Update the `labels` list in `app.py` to support more incident types.

### Improve Severity Rules

Replace the simple mapping with a numeric risk score or multi-factor severity algorithm.

### Add Logging

Use `incident_logs/` to save incident text, predictions, and recommendations for later review.

### Build a UI

Create a web or desktop interface to make the tool more accessible to non-technical users.

## Dependencies

- `transformers` — Hugging Face Transformers library
- `torch` — PyTorch runtime for model execution

## Future Improvements

Potential next steps:

- Domain-specific manufacturing classification model
- Batch processing from logs or CSV files
- Integration with maintenance or ticketing systems
- Multi-language support
- CSV/JSON export of incident reports
- Improved evaluation and accuracy monitoring

## Contribution & License

Contributions are welcome. Suggested improvements:

- richer incident taxonomy
- numeric severity scoring
- incident logging and history tracking
- graphical user interface

This repository does not yet include a formal license file. Add `MIT`, `Apache-2.0`, or another license if you want to clarify usage rights.
