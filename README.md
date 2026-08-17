# AI Customer Sentiment & Business Insights

A high-performance **FastAPI** web application with a modern **HTML5, CSS3, and JavaScript** dashboard. Uses a fine-tuned **DistilBERT** transformer model to classify customer sentiment, detect complaint themes, analyze batch CSV datasets, and generate AI-powered business insights.

---

## Quick Start (after cloning)

```bash
# 1. Clone the repository
git clone https://github.com/saivarma77/customer-review.git

# 2. Enter the project folder
cd customer-review

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
uvicorn main:app --reload --port 8080
```

Open your browser at: **http://127.0.0.1:8080**

> **API Docs** available at: http://127.0.0.1:8080/docs

---

## Features

- **Single Review Analysis** — Real-time POSITIVE / NEGATIVE classification with confidence scores
- **Batch CSV Upload** — Drag & drop CSV files, analyze up to 50,000 reviews at once
- **Sentiment Charts** — Doughnut distribution & confidence histogram powered by Chart.js
- **Complaint Theme Detection** — Auto-detects shipping, quality, battery, support issues
- **Business Insights** — Executive situation report, recommended actions, urgency level
- **CSV Export** — Download analyzed results with sentiment labels
- **Model Performance Tab** — Fine-tuned DistilBERT benchmark (93.88% Accuracy)

---

## Project Structure

```
customer-review/
├── main.py              ← FastAPI server & all API endpoints
├── requirements.txt     ← Python dependencies
├── sample_reviews.csv   ← Demo dataset for testing
├── src/
│   ├── model.py         ← DistilBERT loader (local or HuggingFace auto-fallback)
│   ├── predictor.py     ← Single & batch sentiment inference
│   ├── analytics.py     ← Stats, confidence bins, complaint theme extraction
│   └── agent.py         ← Rule-based business insights generator
└── static/
    ├── index.html       ← Frontend dashboard UI
    ├── css/styles.css   ← Dark glassmorphism design
    └── js/app.js        ← Async client, charts, file handling
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/predict/single` | Classify a single review |
| `POST` | `/api/predict/batch` | Upload CSV for batch analysis |
| `GET` | `/api/model-info` | Model status & eval metrics |
| `GET` | `/api/download-sample` | Download `sample_reviews.csv` |
| `GET` | `/api/health` | Health check |

---

## (Optional) Use Your Own Fine-Tuned Model

Place your Colab-trained weights in `models/sentiment_model/`:

```
models/
└── sentiment_model/
    ├── config.json
    ├── model.safetensors
    ├── tokenizer.json
    └── tokenizer_config.json
```

> If no local model is found, the app automatically uses the pre-trained **DistilBERT SST-2** model from HuggingFace — no extra setup needed.

---

## Model Performance

| Metric | Score |
|--------|-------|
| Accuracy | 93.88% |
| Precision | 94.20% |
| Recall | 93.52% |
| F1 Score | 93.86% |

Trained on 20,000 Amazon reviews · Evaluated on 5,000 reviews · 2 epochs

---

## Tech Stack

- **Backend** — FastAPI, Uvicorn, PyTorch, Hugging Face Transformers, Pandas
- **Frontend** — HTML5, Vanilla CSS3, Vanilla JavaScript (ES6+), Chart.js, FontAwesome
- **Model** — DistilBERT fine-tuned for binary sentiment classification
