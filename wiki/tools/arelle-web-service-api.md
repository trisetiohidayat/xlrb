---
title: Arelle Web Service API — Deploying XBRL as REST Service
date: 2026-04-13
tags: [xbrl, web-service, api, rest, arelle, deployment, server, fastapi]
sources: [xbrl-international-web]
links: [[Arelle]], [[Arelle-Database-Integration]], [XBRL-Validation-Pipeline], [XBRL-SEC-EDGAR-API]]
---

# Arelle Web Service API — Deploying XBRL as REST Service

**Summary:** Arelle dapat di-deploy sebagai web service untuk programmatic XBRL processing via REST API. Ini memungkinkan multiple clients menggunakan centralized taxonomy cache, validation engine, dan conversion services. Use cases: internal XBRL API for fintech apps, multi-tenant XBRL-as-a-Service, automated validation webhooks.

---

## Arelle Web Service Architecture

### Deployment Modes

```
ARELLE DEPLOYMENT MODES:
│
├── Standalone Web Server
│   └── arelleCmdLine --webserver port=8080
│
├── FastAPI Wrapper (recommended for custom API)
│   └── Python FastAPI with Arelle as processing engine
│
├── Flask REST Service
│   └── Python Flask with Arelle ModelXbrl
│
├── Google App Engine
│   └── Cloud deployment via arelle/appengine/
│
└── Docker Container
    └── arelle/arelle Docker image
```

---

## Standalone Arelle Web Server

### Basic Startup

```bash
# Basic web server on port 8080
arelleCmdLine --webserver port=8080

# With authentication
arelleCmdLine --webserver port=8080 --https --authKey "my-secret-key"

# With CORS enabled
arelleCmdLine --webserver port=8080 --cors "*"

# All options
arelleCmdLine --webserver port=8080 \
  --https \
  --authKey "secret" \
  --cors "https://myapp.com" \
  --logFile /var/log/arelle.log
```

### REST Endpoints (Built-in)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/rest/` | GET | Health check |
| `/rest/xbrl/` | POST | Upload and process XBRL |
| `/rest/validate/` | POST | Validate XBRL instance |
| `/rest/facts/` | GET | Query facts |
| `/rest/concepts/` | GET | List taxonomy concepts |
| `/rest/conversion/` | POST | Convert to JSON/CSV |

### Usage Example

```bash
# Upload and validate
curl -X POST "http://localhost:8080/rest/xbrl/" \
  -F "file=@filing.xbrl" \
  -F "taxonomy=idx-taxonomy-2020.zip" \
  -F "validate=true"

# Query facts
curl "http://localhost:8080/rest/facts/?concept=Assets&period=2024-12-31"

# Health check
curl "http://localhost:8080/rest/"
```

---

## FastAPI + Arelle (Recommended)

### Full FastAPI Implementation

```python
"""
XBRL REST API using FastAPI + Arelle
Production-ready with async processing, caching, and validation
"""
import os
import uuid
import hashlib
from datetime import datetime
from typing import Optional
from contextlib import asynccontextmanager

from fastapi import FastAPI, UploadFile, File, HTTPException, Query
from fastapi.responses import JSONResponse, FileResponse
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
import tempfile

from arelle import ModelXbrl
from arelle.CntlrCmdLine import CntlrCmdLine

app = FastAPI(
    title="XBRL Processing API",
    description="REST API for XBRL validation, extraction, and conversion",
    version="1.0.0",
)

# In-memory taxonomy cache (shared across requests)
taxonomy_cache: dict[str, ModelXbrl] = {}
TEMP_DIR = tempfile.mkdtemp(prefix="xbrl-api-")

# ---- Startup / Shutdown ----

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: pre-load commonly used taxonomies
    preload_taxonomies = [
        ("idx-2020", "/opt/taxonomies/idx-taxonomy-2020.zip"),
    ]
    for name, path in preload_taxonomies:
        if os.path.exists(path):
            model = ModelXbrl.load(path)
            taxonomy_cache[name] = model
            print(f"Preloaded taxonomy: {name}")
    yield
    # Shutdown: close all cached models
    for model in taxonomy_cache.values():
        model.close()
    taxonomy_cache.clear()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# ---- Pydantic Models ----

class ValidationResult(BaseModel):
    status: str
    errors: list[str] = []
    warnings: list[str] = []
    facts_count: int = 0
    processing_time_ms: float

class FactQuery(BaseModel):
    concept_pattern: Optional[str] = None
    context_id: Optional[str] = None
    period: Optional[str] = None

class ConversionRequest(BaseModel):
    format: str  # "json", "csv", "rdf"
    include_metadata: bool = True

# ---- Health Check ----

@app.get("/health")
async def health_check():
    return {
        "status": "healthy",
        "timestamp": datetime.utcnow().isoformat(),
        "taxonomies_cached": list(taxonomy_cache.keys()),
    }

# ---- Validation Endpoint ----

@app.post("/api/v1/validate", response_model=ValidationResult)
async def validate_xbrl(
    file: UploadFile = File(...),
    taxonomy_name: Optional[str] = Query(None),
    validate_formula: bool = Query(False),
):
    """Upload and validate an XBRL instance."""
    start_time = datetime.utcnow()

    # Save uploaded file
    file_path = os.path.join(TEMP_DIR, f"{uuid.uuid4()}.xbrl")
    with open(file_path, "wb") as f:
        content = await file.read()
        f.write(content)

    try:
        # Load with taxonomy
        taxonomy = taxonomy_cache.get(taxonomy_name) if taxonomy_name else None

        model = ModelXbrl.load(
            file_path,
            taxonomy=taxonomy.path if taxonomy else None,
            validate=True,
            formula=validate_formula,
        )

        # Collect errors
        errors = []
        warnings = []

        for err in model.errors:
            err_str = str(err)
            if "warning" in err_str.lower():
                warnings.append(err_str)
            else:
                errors.append(err_str)

        facts_count = len(list(model.facts))

        # Extract validation summary
        if taxonomy:
            model.close()

        elapsed = (datetime.utcnow() - start_time).total_seconds() * 1000

        return ValidationResult(
            status="VALID" if len(errors) == 0 else "INVALID",
            errors=errors,
            warnings=warnings,
            facts_count=facts_count,
            processing_time_ms=round(elapsed, 2),
        )

    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
    finally:
        if os.path.exists(file_path):
            os.remove(file_path)

# ---- Fact Extraction Endpoint ----

@app.post("/api/v1/facts")
async def extract_facts(
    file: UploadFile = File(...),
    concept_pattern: Optional[str] = Query(None),
    unit_filter: Optional[str] = Query(None),
):
    """Extract facts from XBRL instance."""
    file_path = os.path.join(TEMP_DIR, f"{uuid.uuid4()}.xbrl")
    with open(file_path, "wb") as f:
        f.write(await file.read())

    try:
        model = ModelXbrl.load(file_path)
        facts = []

        for fact in model.facts:
            if not fact.concept:
                continue

            # Apply filters
            if concept_pattern and concept_pattern.lower() not in fact.concept.name.lower():
                continue
            if unit_filter and str(fact.unit) != unit_filter:
                continue

            # Extract fact data
            fact_data = {
                "concept": fact.concept.name,
                "qname": str(fact.concept.qname),
                "value": fact.value,
                "context_id": fact.contextID,
                "unit": str(fact.unit) if fact.unit else None,
                "decimals": fact.decimals,
            }

            # Get period info
            if fact.context and fact.context.period:
                period = fact.context.period
                if hasattr(period, "instant"):
                    fact_data["period_type"] = "instant"
                    fact_data["period_date"] = str(period.instant)
                elif hasattr(period, "startDate"):
                    fact_data["period_type"] = "duration"
                    fact_data["start_date"] = str(period.startDate)
                    fact_data["end_date"] = str(period.endDate)

            # Get entity info
            if fact.context and fact.context.entity:
                fact_data["entity"] = str(fact.context.entity.identifierValue)

            facts.append(fact_data)

        model.close()
        return {"total_facts": len(facts), "facts": facts}

    finally:
        if os.path.exists(file_path):
            os.remove(file_path)

# ---- Financial Statement Extraction ----

@app.get("/api/v1/statements/{company_code}/{report_type}")
async def get_financial_statement(
    company_code: str,
    report_type: str,  # "balance_sheet", "income", "cash_flow"
):
    """Get formatted financial statement from pre-loaded taxonomy."""
    # This would typically look up the filing from a database
    raise HTTPException(status_code=501, detail="Not yet implemented")

# ---- Conversion Endpoint ----

@app.post("/api/v1/convert")
async def convert_xbrl(
    file: UploadFile = File(...),
    output_format: str = Query("json", enum=["json", "csv", "rdf"]),
):
    """Convert XBRL to OIM format (JSON/CSV) or RDF."""
    file_path = os.path.join(TEMP_DIR, f"{uuid.uuid4()}.xbrl")
    with open(file_path, "wb") as f:
        f.write(await file.read())

    output_path = os.path.join(TEMP_DIR, f"{uuid.uuid4()}.{output_format}")

    try:
        model = ModelXbrl.load(file_path)

        if output_format == "json":
            model.exportOIM(outputfile=output_path, outputType="JSON")
        elif output_format == "csv":
            model.exportOIM(outputfile=output_path, outputType="CSV")
        elif output_format == "rdf":
            model.save(output_path, format="rdf")

        model.close()

        return FileResponse(
            output_path,
            media_type="application/json" if output_format == "json" else "text/csv",
            filename=f"converted.{output_format}",
        )

    finally:
        if os.path.exists(file_path):
            os.remove(file_path)

# ---- Taxonomy Management ----

@app.post("/api/v1/taxonomy/upload")
async def upload_taxonomy(name: str, file: UploadFile = File(...)):
    """Upload and cache a taxonomy."""
    if name in taxonomy_cache:
        taxonomy_cache[name].close()

    file_path = os.path.join(TEMP_DIR, f"taxonomy-{uuid.uuid4()}.zip")
    with open(file_path, "wb") as f:
        f.write(await file.read())

    try:
        model = ModelXbrl.load(file_path)
        taxonomy_cache[name] = model

        concept_count = len(list(model.concepts.keys()))
        return {
            "status": "cached",
            "name": name,
            "concepts": concept_count,
        }
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))

@app.get("/api/v1/taxonomy/list")
async def list_taxonomies():
    """List cached taxonomies."""
    return {
        name: {
            "concept_count": len(list(m.concepts.keys())),
            "facts_loaded": len(list(m.facts)),
        }
        for name, m in taxonomy_cache.items()
    }

# Run with: uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Running the FastAPI Server

```bash
# Install dependencies
pip install fastapi uvicorn

# Run development server
uvicorn main:app --host 0.0.0.0 --port 8000 --reload

# Production deployment
uvicorn main:app --host 0.0.0.0 --port 8000 \
  --workers 4 \
  --limit-concurrency 100 \
  --timeout-keep-alive 30

# Docker deployment
docker build -t xbrl-api .
docker run -p 8000:8000 \
  -v /opt/taxonomies:/opt/taxonomies \
  xbrl-api
```

---

## API Design Decisions

### Why FastAPI over Arelle Built-in Web Server

| Aspect | Arelle Built-in | FastAPI + Arelle |
|--------|----------------|------------------|
| **Customization** | Limited | Full Python control |
| **Authentication** | Basic (shared key) | OAuth2/JWT ready |
| **Database** | No | Full SQLAlchemy |
| **Async** | Sync only | Full async/await |
| **Documentation** | None | Auto OpenAPI/Swagger |
| **Rate limiting** | No | via middleware |
| **Webhook support** | No | Yes |

### Production Considerations

```
PRODUCTION XBRL API CHECKLIST:
│
├── Performance:
│   ├── Taxonomy caching (shared ModelXbrl across requests)
│   ├── Connection pooling for database
│   ├── Background task queue (Celery) for large files
│   └── Memory limits per request
│
├── Security:
│   ├── Rate limiting (100 req/min per API key)
│   ├── File size limits (50MB max)
│   ├── Malicious XML detection (billion laughs attack)
│   └── Authentication (API keys or OAuth2)
│
├── Reliability:
│   ├── Health check endpoint (/health)
│   ├── Graceful error handling (don't crash on bad XBRL)
│   ├── Request timeout (5 min max)
│   └── Temp file cleanup (cron job)
│
└── Monitoring:
    ├── Request logging (who, what, duration)
    ├── Error rate tracking
    └── Taxonomy cache hit rate
```

---

## Docker Deployment

### Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install Arelle and FastAPI
RUN pip install arelle fastapi uvicorn python-multipart

# Copy application code
COPY app.py .

# Pre-download common taxonomies
RUN mkdir -p /opt/taxonomies && \
    wget -q -O /opt/taxonomies/idx-2020.zip \
    "https://www.idx.co.id/xbrl/idx-taxonomy-2020.zip" || true

# Pre-load taxonomies on startup
ENV PRELOAD_TAXONOMIES=idx-2020

EXPOSE 8000

# Run with uvicorn
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

### docker-compose.yml

```yaml
version: "3.8"
services:
  xbrl-api:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./taxonomies:/opt/taxonomies
      - xbrl-temp:/tmp/xbrl
    environment:
      - PRELOAD_TAXONOMIES=idx-2020
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped

  # Optional: Redis for caching
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  xbrl-temp:
```

---

## Rate Limiting Implementation

```python
from fastapi import Request, HTTPException
from collections import defaultdict
from datetime import datetime, timedelta
import asyncio

# Simple in-memory rate limiter
request_counts: dict[str, list[datetime]] = defaultdict(list)

async def rate_limit_middleware(request: Request, call_next):
    client_ip = request.client.host
    now = datetime.utcnow()
    window = timedelta(minutes=1)
    limit = 60  # requests per minute

    # Clean old requests
    request_counts[client_ip] = [
        dt for dt in request_counts[client_ip]
        if now - dt < window
    ]

    # Check limit
    if len(request_counts[client_ip]) >= limit:
        raise HTTPException(
            status_code=429,
            detail="Rate limit exceeded. Max 60 requests/minute.",
        )

    request_counts[client_ip].append(now)
    return await call_next(request)

app.middleware("http")(rate_limit_middleware)
```

---

## Related

- [[Arelle]] — Arelle platform overview
- [[Arelle-Database-Integration]] — Database export integration
- [[XBRL-SEC-EDGAR-API]] — SEC API reference for comparison
- [[XBRL-Data-Extraction-Patterns]] — Extraction code patterns
- [[XBRL-Validation-Pipeline]] — Validation pipeline design

## Sources

- [Arelle Web Server](https://arelle.readthedocs.io/en/latest/)
- [FastAPI](https://fastapi.tiangolo.com/)