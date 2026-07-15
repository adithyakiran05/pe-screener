# 📈 Dealytics: Private Equity Deal Screener

Dealytics is an end-to-end Private Equity (PE) Deal Screening platform. It leverages data engineering, machine learning, and financial modeling to automate the evaluation of potential investment targets. By combining predictive growth modeling, risk assessment, public sentiment analysis, and dynamic LBO (Leveraged Buyout) returns, Dealytics provides actionable insights to accelerate the deal sourcing and triage process.

## ✨ Features

- **Automated Deal Scoring & Ranking**: Evaluates and ranks companies based on a custom `Decision_Score`, outputting actionable recommendations (`Strong Buy`, `Consider`, or other).
- **Predictive Growth Modeling**: Uses a trained Machine Learning model to forecast future growth and financial performance based on historical company data.
- **Dynamic LBO Analysis**: Performs scenario-based Leveraged Buyout modeling to calculate expected Internal Rate of Return (IRR) across various entry multiples and growth assumptions. Includes IRR sensitivity analysis and heatmaps.
- **Risk Assessment**: Highlights key risks for each potential target, assigning risk scores and identifying the primary risk factors.
- **Public Sentiment Analysis**: Incorporates alternative data sources (like news and public perception) to gauge market sentiment and confidence around potential deals.
- **Automated Investment Memos**: Generates concise, data-backed investment summaries outlining the recommendation, upside drivers, and key risks for any selected company.
- **Interactive Dashboard**: A clean, powerful Streamlit interface for analysts to filter, drill down, and explore deep-dive metrics on specific companies.

## 🛠️ Technology Stack

- **Frontend**: [Streamlit](https://streamlit.io/)
- **Data Manipulation & Analysis**: Pandas, NumPy
- **Machine Learning**: Scikit-Learn
- **Financial Modeling**: Custom Python LBO logic
- **NLP & Sentiment**: Transformers (Hugging Face), TextBlob
- **Data Sourcing**: yfinance, newsapi-python
- **Visualization**: Matplotlib, Seaborn

## 📂 Project Structure

```text
pe-deal-screener/
│
├── app/
│   └── streamlit_app.py      # Main Streamlit dashboard application
├── data/
│   ├── processed/            # Final pipeline outputs (final_output.csv, lbo_output.csv)
│   └── raw/                  # Raw ingested data
├── notebooks/                # Jupyter notebooks for EDA and prototyping
├── src/                      # Core pipeline modules
│   ├── data/                 # Data ingestion and cleaning scripts
│   ├── features/             # Feature engineering logic
│   ├── models/               # ML training, prediction, and LBO models
│   │   ├── train_model.py
│   │   ├── predict.py
│   │   └── lbo_model.py
│   ├── scoring/              # Deal scoring, risk, and upside calculation logic
│   │   ├── decision.py
│   │   ├── risk.py
│   │   └── upside.py
│   └── utils/                # Helper functions
│
├── model.pkl                 # Trained ML model artifact
├── requirements.txt          # Python package dependencies
└── README.md                 # Project documentation
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/adithyakiran05/pe-screener.git
cd pe-screener
```

### 2. Set Up a Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Pipeline (Optional)
If you need to re-run the ML models, scoring logic, and LBO analysis to generate fresh data:
```bash
# Example commands (adjust according to your exact pipeline entry points)
python src/models/train_model.py
python src/scoring/decision.py
```
*(Make sure `data/processed/final_output.csv` and `data/processed/lbo_output.csv` exist before running the app.)*

### 5. Launch the Streamlit App

```bash
streamlit run app/streamlit_app.py
```

The application will be available in your browser, typically at `http://localhost:8501`.

## 🧠 How the Scoring Works

1. **ML Prediction**: Core financials and engineered features are fed into a predictive model to estimate forward-looking growth.
2. **LBO Returns**: For each deal, an LBO model runs multiple scenarios (Base, Bull, Bear) to compute expected IRRs.
3. **Risk & Sentiment**: NLP models extract sentiment from recent news, and risk models flag operational or financial red flags.
4. **Final Decision**: The pipeline aggregates these inputs into a final `Decision_Score` and maps it to a recommendation tier.
