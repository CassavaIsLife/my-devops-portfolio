# 🚀 DevOps Portfolio

Welcome to my DevOps portfolio! This repository showcases my skills in modern software development practices, containerization, CI/CD, and monitoring.

## 🎯 About Me

I'm a student DevOps engineer passionate about automation, reliability, and continuous improvement. This portfolio demonstrates my hands-on experience with industry-standard tools and practices.

## 🛠️ Skills

### Core Competencies
- **Containerization**: Docker, Docker Compose, multi-stage builds
- **CI/CD**: GitHub Actions, automated testing, deployment pipelines
- **Monitoring**: Prometheus, Grafana, metrics collection
- **Automation**: Dependabot for dependency and image updates
- **Programming**: Python, Bash scripting
- **Version Control**: Git, branching strategies, code review

### Tools & Technologies
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

## 📁 Projects

### 1. [URL Shortener API](projects/url-shortener/)
[![URL Shortener CI/CD](https://github.com/CassavaIsLife/my-devops-portfolio/actions/workflows/url-shortener.yml/badge.svg)](https://github.com/CassavaIsLife/my-devops-portfolio/actions/workflows/url-shortener.yml)

A full-stack DevOps project demonstrating:
- RESTful API with Flask, served by Gunicorn
- Multi-stage Docker build running as a non-root user
- Automated testing with pytest
- CI/CD with GitHub Actions: test → build → container smoke test → push to GHCR → deploy
- Monitoring with Prometheus & Grafana
- Deployment to Render (PaaS) via deploy hook

**Key Features:**
- URL shortening with custom codes
- Click tracking and statistics
- Health check endpoints
- Prometheus metrics (request count, latency, URLs created, redirects)

[View Project →](projects/url-shortener/)

## 🏗️ Architecture

```text
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   GitHub    │────▶│ GitHub Actions│────▶│    GHCR     │
│   Repo      │     │  (CI/CD)     │     │  Registry   │
└─────────────┘     └──────────────┘     └─────────────┘
                                                   │
                                                   ▼
                                           ┌─────────────┐
                                           │   Render    │
                                           │  (PaaS)     │
                                           └─────────────┘
                                                   │
                                                   ▼
                                           ┌─────────────┐
                                           │  URL Short  │
                                           │    API      │
                                           └─────────────┘
                                                   │
                           ┌───────────────────────┼───────────────────┐
                           ▼                       ▼                   ▼
                   ┌─────────────┐         ┌─────────────┐     ┌─────────────┐
                   │ Prometheus  │         │   Grafana   │     │   SQLite    │
                   │  (Metrics)  │────────▶│ (Dashboard) │     │   (DB)      │
                   └─────────────┘         └─────────────┘     └─────────────┘
```

## 🚀 Getting Started

### Prerequisites
- Docker and Docker Compose
- Python 3.12+
- Git

### Run Locally

```bash
# Clone the repository
git clone https://github.com/CassavaIsLife/my-devops-portfolio.git
cd my-devops-portfolio

# Run the URL shortener with monitoring stack
cd projects/url-shortener
docker compose up -d

# Access the services:
# API: http://localhost:5000
# Prometheus: http://localhost:9090
# Grafana: http://localhost:3000 (user: admin, password: GRAFANA_ADMIN_PASSWORD from .env, default "admin")
```

## 🧪 Testing

```bash
cd projects/url-shortener
pip install -r requirements-dev.txt
pytest -v
```

## 📊 CI/CD Pipeline

On every pull request and push to `main` that touches the project, the pipeline:
1. Runs the unit tests
2. Builds the Docker image (multi-stage, with layer caching)
3. Starts the container and smoke-tests `/health`, `/shorten`, the redirect and `/metrics`

On pushes to `main` it also:

4. Pushes the image to GitHub Container Registry (`ghcr.io/cassavaislife/url-shortener`)
5. Triggers a Render deploy (when the `RENDER_DEPLOY_HOOK_URL` secret is set)

The portfolio site is checked for broken links and published to GitHub Pages by a separate workflow.

## 🔍 Monitoring

Each project includes:
- Prometheus metrics endpoint at `/metrics`
- Grafana, with Prometheus provisioned as a data source
- Health check endpoint that verifies the database
- Request latency and throughput metrics

## 📈 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=CassavaIsLife&show_icons=true&theme=radical)

## 📫 Contact

- **Email**: [gustinchulu@gmail.com](mailto:gustinchulu@gmail.com)
- **GitHub**: [@CassavaIsLife](https://github.com/CassavaIsLife)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
⭐️ If you find this portfolio helpful, please star the repository!