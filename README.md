# Housing Price Prediction API

A FastAPI regression model service that predicts housing prices from property
features (square footage, bedrooms, bathrooms, lot size, distance to city
center, and school rating). This is the shared ML model container consumed
directly or indirectly by both apps in [`property-portal`](../property-portal).

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/model-info` | Model coefficients, intercept, and performance metrics |
| POST | `/predict` | Predict housing price(s) — single object or batch list |

## Run
```
docker build -t housing-price-api .
docker run -p 8000:8000 housing-price-api
```

## Example requests

**Health check**
```bash
curl http://localhost:8000/health
```
```json
{"status": "ok", "model_loaded": true}
```

**Model info** — coefficients, intercept, hold-out test metrics, and
cross-validation scores
```bash
curl http://localhost:8000/model-info
```

**Single prediction**
```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "square_footage": 1850,
    "bedrooms": 3,
    "bathrooms": 2.0,
    "year_built": 1998,
    "lot_size": 7500,
    "distance_to_city_center": 5.6,
    "school_rating": 8.2
  }'
```

**Batch prediction**
```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '[
    {"square_footage": 1850, "bedrooms": 3, "bathrooms": 2.0, "year_built": 1998, "lot_size": 7500, "distance_to_city_center": 5.6, "school_rating": 8.2},
    {"square_footage": 1250, "bedrooms": 2, "bathrooms": 1.0, "year_built": 1985, "lot_size": 5200, "distance_to_city_center": 3.2, "school_rating": 7.1}
  ]'
```

Interactive Swagger UI is available at `http://localhost:8000/docs`.
