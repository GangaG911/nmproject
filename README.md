# NM Project - Energy Efficiency Optimizer

A simple Flask web application that suggests the most suitable energy source based on sunlight, wind speed, and rainfall. The project uses a basic rule-based model and provides two web views plus a JSON prediction API.

## Features

- Predicts Solar, Wind, or Grid as the recommended energy source
- Responsive interface built with Tailwind CSS
- Energy source overview dashboard
- Chart visualization with Chart.js
- Flask backend with a JSON API endpoint

## Tech Stack

- Python 3
- Flask
- HTML and JavaScript
- Tailwind CSS (loaded from CDN)
- Chart.js (loaded from CDN)

## Project Structure

```text
nmproject/
├── app.py
├── first.html
├── second.html
└── README.md
```

> This repository is currently a prototype. Flask template files should be placed in a `templates/` directory for consistent `render_template()` behavior.

## Rule-Based Prediction

The application recommends an energy source using these conditions:

1. **Solar** when sunlight is greater than 70% and rainfall is below 20 mm
2. **Wind** when wind speed is greater than 15 km/h
3. **Grid** for all other conditions

## Getting Started

### Prerequisites

- Python 3.9 or later
- `pip`

### 1. Clone the Repository

```bash
git clone https://github.com/GangaG911/nmproject.git
cd nmproject
```

### 2. Create and Activate a Virtual Environment

```bash
python -m venv .venv
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Flask

```bash
pip install Flask
```

### 4. Run the Application

```bash
python app.py
```

Open `http://127.0.0.1:5000/` in a browser.

> Flask's default debug server is intended for development only.

## Routes

| Route | Method | Description |
|---|---|---|
| `/` | GET | Energy prediction page |
| `/second` | GET | Energy management overview page |
| `/predict` | POST | Returns a recommended energy source as JSON |

## Prediction API

Send a JSON POST request to `/predict`:

```bash
curl -X POST http://127.0.0.1:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"sunlight": 80, "wind": 10, "rainfall": 10}'
```

Example response:

```json
{
  "result": "Recommended Source: Solar"
}
```

## Frontend and Backend

`first.html` contains a prediction form and performs the recommendation directly in browser-side JavaScript. `app.py` also provides the `/predict` JSON endpoint with the same rule-based logic.

## Future Improvements

- Move HTML files into Flask's `templates/` directory
- Move shared assets into a `static/` directory
- Add `requirements.txt` or `pyproject.toml`
- Validate API input and handle missing or invalid values
- Connect frontend predictions to `/predict`
- Replace threshold rules with a trained machine-learning model
- Add automated tests and CI
- Add deployment configuration

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Commit the changes
5. Open a pull request

## License

No license is currently included. A license should be added before the project is considered ready for unrestricted use or distribution.
