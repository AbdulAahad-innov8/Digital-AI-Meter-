# Digital AI Meter

A utility-monitoring dashboard built with a FastAPI backend and a browser-based frontend. The application uses sample meter readings to explore consumption analytics, unusual-usage detection and short-term forecasting for electricity and water.

**Live demo:** https://digital-ai-meter.onrender.com

## Screenshots

### Usage Analytics

![Usage Analytics](Screenshot%202026-12-27%20093400.png)

### AI Insights

![AI Insights](Screenshot%202026-12-27%20093504.png)

### Consumption Trend

![Consumption trend and time-slot analysis](Screenshot%202026-12-27%20093422.png)

### Reports

![Reports and PDF export](Screenshot%202026-12-27%20093527.png)

## Features

- Dashboard summary for electricity and water consumption
- Meter-level usage data and analytics
- Detection of unusual consumption patterns
- Short-term usage and cost estimates
- Operational insights and recommendations
- PDF report export from the reports interface
- Optional Snowflake integration

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Data | CSV sample dataset |
| Analytics | Python-based statistical analysis and optional Isolation Forest support |
| Data warehouse integration | Snowflake connector |
| Deployment | Render |

## Project Structure

```text
Digital-AI-Meter-/
├── app/
│   ├── main.py
│   └── static/
│       ├── index.html
│       ├── app.js
│       └── styles.css
├── data/
├── requirements.txt
├── render.yaml
└── README.md
```

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/AbdulAahad-innov8/Digital-AI-Meter-.git
   cd Digital-AI-Meter-
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start the FastAPI server:

   ```bash
   uvicorn app.main:app --reload
   ```

5. Open http://127.0.0.1:8000 in your browser.

## Data

The repository includes sample meter readings for demonstration. The data is simulated and should not be treated as real utility or customer data.

## Author

**Abdul Aahad**  
[GitHub Profile](https://github.com/AbdulAahad-innov8)
