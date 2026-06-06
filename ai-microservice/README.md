# AI Microservice Module

FastAPI Python service for machine learning models, recommendations, predictions, and chatbot.

## Project Structure

```
ai-microservice/
├── src/
│   ├── app.py            # FastAPI application setup
│   ├── config.py         # Configuration & environment
│   ├── models/           # ML model classes
│   │   ├── recommender.py
│   │   ├── predictor.py
│   │   └── chatbot.py
│   ├── routers/          # API route handlers
│   │   ├── recommendations.py
│   │   ├── predictions.py
│   │   ├── chatbot.py
│   │   └── training.py
│   ├── schemas/          # Pydantic request/response schemas
│   │   ├── recommendation_schema.py
│   │   ├── prediction_schema.py
│   │   └── chatbot_schema.py
│   ├── services/         # Business logic
│   │   ├── data_service.py      # Fetch data from backend
│   │   ├── ml_service.py        # ML operations
│   │   └── training_service.py  # Model retraining
│   ├── utils/
│   │   ├── ml_utils.py
│   │   ├── data_preprocessing.py
│   │   └── logger.py
│   ├── models_data/      # Trained model artifacts
│   │   ├── recommender_v1.pkl
│   │   ├── predictor_v1.pkl
│   │   └── chatbot_v1.bin
│   └── static/           # Static files (if needed)
├── tests/                # Pytest tests
├── docs/                 # Module-specific documentation
│   ├── MODELS.md         # Model architecture & training
│   ├── ENDPOINTS.md      # API endpoint details
│   ├── DATA_FLOW.md      # Data ingestion flow
│   └── DEPLOYMENT.md     # Deployment guidelines
├── requirements.txt      # Python dependencies
├── Dockerfile
├── .env.example
└── README.md             # This file
```

## Quick Start

```bash
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
python -m uvicorn src.app:app --reload
```

## Tech Stack
- Python 3.9+
- FastAPI
- PyTorch / scikit-learn
- Pandas / NumPy
- Hugging Face Transformers
- Uvicorn (ASGI server)

## Core Endpoints

### Recommendations
- `POST /api/ai/recommendations` - Get member recommendations

### Predictions
- `POST /api/ai/predictions/churn` - Predict churn risk
- `POST /api/ai/predictions/visits` - Forecast visit frequency

### Chatbot
- `POST /api/ai/chatbot` - Chat interface

### Admin
- `POST /api/ai/train` - Trigger model retraining
- `GET /api/ai/models/status` - Check model versions

## API Response Format

```json
{
  "success": true,
  "data": { ... },
  "timestamp": "2024-01-01T12:00:00Z"
}
```

## Data Integration
Service fetches data from Backend API (`BACKEND_API_URL`). See `services/data_service.py`.

## Model Management
- Models stored in `models_data/` with version tags
- Retraining scheduled or triggered manually
- Performance metrics tracked for each version

## Running Tests
```bash
pytest
```

## Development Notes
- All external API calls use circuit breaker pattern
- Model predictions cached for 1 hour
- Async endpoints for long-running predictions
- Comprehensive logging for debugging
