aavail-capstone/
│
├── app/
│   ├── api.py              # API (Flask/FastAPI)
│   ├── model.py            # โหลดโมเดลและ predict
│   ├── preprocessing.py    # feature engineering
│   └── config.py
│
├── data/
│   └── raw_data.csv
│
├── models/
│   ├── baseline_model.pkl
│   └── best_model.pkl
│
├── notebooks/
│   └── EDA_analysis.ipynb
│
├── scripts/
│   ├── ingest_data.py      # data ingestion
│   └── train_model.py
│
├── tests/
│   ├── test_api.py
│   ├── test_model.py
│   └── test_logging.py
│
├── logs/
│   └── predictions.log
│
├── Dockerfile
├── requirements.txt
├── run_tests.sh
└── README.md
