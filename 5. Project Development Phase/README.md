# OptiCrop

OptiCrop is a machine learning-based agricultural recommendation system built with Python and Flask. It analyzes soil nutrients and environmental parameters to recommend the best crop for given conditions.

## Features

- Flask web application with a responsive UI
- Machine learning crop recommendation model
- Data preprocessing and model persistence using Pickle
- Input parameters: Nitrogen (N), Phosphorous (P), Potassium (K), Temperature, Humidity, pH, Rainfall
- Supports local development and testing

## Requirements

- Python 3.10+
- `venv` or similar virtual environment

## Setup

1. Open a terminal in the project folder:
   ```powershell
   cd d:\OptiCrop
   ```
2. Create and activate a virtual environment:
   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   ```
3. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```

## Train the Model

Before running the app, train the crop recommendation model and save it in the `models/` folder:

```powershell
python data_pipeline.py
```

This script will:
- load `dataset.csv`
- clean and preprocess the data
- train a Random Forest classifier
- save `models/crop_recommendation_model.pkl`
- save `models/scaler.pkl`

## Run the Application

Start the Flask app:

```powershell
python app.py
```

Open your browser at:

```text
http://127.0.0.1:5000
```

## Project Structure

- `app.py` - Flask application entry point
- `data_pipeline.py` - dataset loading, training, evaluation, and model saving
- `dataset.csv` - agricultural dataset for model training
- `templates/index.html` - user interface for crop recommendation
- `static/css/styles.css` - custom styling
- `models/` - trained model and scaler files (created after training)

## Notes

- Replace placeholder or incomplete data in `dataset.csv` with a realistic agricultural dataset for best results.
- The current model uses a Random Forest classifier. You may extend `data_pipeline.py` to compare additional algorithms such as KNN, Logistic Regression, Decision Tree, and K-Means for clustering.

## License

This project is provided as a sample implementation and can be extended for agricultural research and farm decision support.
