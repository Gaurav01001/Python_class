# Traffic Volume Prediction (Assignment 15)

Forecast highway traffic volume on Metro Interstate I-94 using historical temporal and weather observations from the **UCI Machine Learning Repository**.

## Dataset
- **Source:** [Metro Interstate Traffic Volume Dataset (UCI ML Repository #492)](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume)
- **File:** `dataset/Metro_Interstate_Traffic_Volume.csv`
- **Raw Records:** 48,204 hourly observations (Oct 2012 – Sep 2018), 9 attributes (`holiday`, `temp`, `rain_1h`, `snow_1h`, `clouds_all`, `weather_main`, `weather_description`, `date_time`, `traffic_volume`).

## Project Structure
```text
assignment_15/
├── Traffic_Volume_Prediction.ipynb   # Complete end-to-end executed notebook
├── dataset/
│   └── Metro_Interstate_Traffic_Volume.csv
├── results/                          # Generated EDA, evaluation plots & CSV metrics
├── requirements.txt
├── README.md
└── .gitignore
```

## How to Run

### Option 1: VS Code / Local Jupyter
1. Open the `assignment_15` folder in VS Code.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `Traffic_Volume_Prediction.ipynb`, select your Python kernel, and click **Run All**.

### Option 2: Google Colab
1. Upload `Traffic_Volume_Prediction.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Run all cells (`Runtime` -> `Run all`). If `dataset/Metro_Interstate_Traffic_Volume.csv` is not present in the Colab session, the notebook automatically downloads and extracts it from the UCI repository.
