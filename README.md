# Mental Health Score Predictor

A machine learning project that analyzes the relationship between social media usage and mental health indicators.

## Project Files

- `ML_Project.ipynb` - Data analysis and model training notebook
- `ML Project.html` - Exported HTML version of the notebook
- `Mental_Health_Model.pkl` - Trained machine learning model
- `Student Social Media And Mental Health Impact.csv` - Source dataset
- `main.py` - FastAPI prediction API
- `index.html`, `style.css`, `script.js` - Prediction form and results page
- `requirements.txt` - Python dependencies

## Getting Started

### Run the prediction app locally

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Start the API from the project directory:

```bash
python -m uvicorn main:app --host 127.0.0.1 --port 2200
```

In a second terminal, serve the web page from the same directory:

```bash
python -m http.server 5500 --bind 127.0.0.1
```

Open `http://127.0.0.1:5500/` in your browser. Keep both servers running while using the app.

### Explore the analysis

Open `ML_Project.ipynb` in Jupyter Notebook or JupyterLab to explore the analysis and reproduce the model training.