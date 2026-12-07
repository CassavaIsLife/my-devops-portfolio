# URL Shortener API

A containerized URL shortener with full DevOps pipeline, demonstrating modern software development practices.

## ✨ Features

- Shorten URLs with automatic short code generation
- Redirect to original URLs (302)
- Track click statistics
- Health check endpoint
- Prometheus metrics integration
- SQLite database (zero configuration)
- Containerized with multi-stage Docker build
- Automated CI/CD pipeline

## 🏗️ Tech Stack

- **Backend**: Python 3.12, Flask, Gunicorn
- **Database**: SQLite
- **Container**: Docker (multi-stage build)
- **CI/CD**: GitHub Actions
- **Registry**: GitHub Container Registry (GHCR)
- **Deployment**: Render (PaaS)
- **Monitoring**: Prometheus, Grafana
- **Testing**: pytest

## 📋 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/shorten` | Create short URL |
| GET | `/{short_code}` | Redirect to original URL |
| GET | `/stats/{short_code}` | Get URL statistics |
| GET | `/health` | Health check |
| GET | `/metrics` | Prometheus metrics |

### Example Usage

```bash
# Create short URL
curl -X POST http://localhost:5000/shorten \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com"}'

# Response
{
  "short_code": "Ab3xY9",
  "short_url": "http://localhost:5000/Ab3xY9",
  "original_url": "https://example.com"
}
```

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Python 3.12+ (for local development)

### Run with Docker Compose
```bash
docker compose up -d
```

### Run Locally
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
python app.py
```

## 🧪 Testing

```bash
pytest -v
```

## 📊 Monitoring

The application exposes Prometheus metrics at `/metrics`:

| Metric | Type | Description |
|--------|------|-------------|
| `http_requests_total` | Counter | Requests by method, route and status |
| `http_request_duration_seconds` | Histogram | Request latency by method and route |
| `urls_shortened_total` | Counter | Short URLs created |
| `url_redirects_total` | Counter | Successful redirects |

Grafana starts with Prometheus already configured as its data source.

Access monitoring:
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (user `admin`; set the password with `GRAFANA_ADMIN_PASSWORD` in a `.env` file, see `.env.example`)

## 🔄 CI/CD Pipeline

On every pull request and push to `main`:
1. Run tests
2. Build the Docker image
3. Smoke-test the running container

On pushes to `main` only:

4. Push the image to `ghcr.io/cassavaislife/url-shortener`
5. Trigger a Render deploy (requires the `RENDER_DEPLOY_HOOK_URL` repository secret)

## 📁 Project Structure

```text
url-shortener/
├── app.py              # Main application
├── test_app.py         # Unit tests
├── Dockerfile          # Multi-stage Docker build
├── docker-compose.yml  # Local development with monitoring
├── prometheus.yml      # Prometheus configuration
├── requirements.txt    # Runtime dependencies
├── requirements-dev.txt # Test dependencies
├── grafana/            # Grafana data source provisioning
├── .env.example        # Example local settings
└── README.md           # This file
```

## 🔒 Security Features

- Non-root user in Docker container
- Multi-stage build to minimize attack surface
- Input validation for URLs
- SQLite parameterized queries (prevents SQL injection)
- Health check endpoint for orchestration (also used by the Docker `HEALTHCHECK`)
- Dependabot keeps Python packages, base images and Actions up to date

## 📈 Future Improvements

- [ ] Add Redis for caching
- [ ] Implement rate limiting
- [ ] Add authentication
- [ ] Move to PostgreSQL for production
- [ ] Add Kubernetes deployment manifests