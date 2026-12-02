cd ~/projects/book-cafe-stock

cat <<'EOF' > README.md
# Page & Pour Book Cafe (`book-cafe-stock`)

**Page & Pour Book Cafe** is a containerized Python/Flask web application and REST API that manages cafe book inventory, genre-based discovery, cafe offerings, and automated reading-club restock notifications. It pairs a server-rendered Jinja2 storefront and botanical stylesheet (`style.css`) with a JSON REST API, backed by an end-to-end DevOps pipeline using GitHub Actions, GitHub Container Registry (GHCR), Trivy vulnerability scanning, and a local Kubernetes (`kind`) cluster (`cicd-lab`) driven by a self-hosted runner.

---

## Architecture & CI/CD Pipeline

```mermaid
flowchart LR
    Dev[Developer Workstation\nUbuntu Linux + Git] -->|Feature PR & Tag v1.x.y| GH[GitHub Repository\nmourine2000/book-cafe-stock]
    GH -->|Trigger CI| CI[GitHub Actions: CI Pipeline\nruff + pytest + Docker build + Trivy scan]
    CI -->|Push Tagged Image| GHCR[(GitHub Container Registry\nghcr.io/mourine2000/book-cafe-stock)]
    GH -->|Trigger CD on Release Tag| CD[GitHub Actions: CD Pipeline\nSelf-Hosted Runner: actions-runner]
    CD -->|Update Deployment & Rollout Status| K8S[Kubernetes Cluster: kind cicd-lab\n2-Replica Deployment + ClusterIP Service]
    GHCR -->|Pull Image| K8S
```
```
book-cafe-stock/
├── app/
│   ├── __init__.py
│   ├── main.py              # Flask routes (/ , /search , /about , /ui/subscribe) & REST API
│   ├── store.py             # Seed catalog, in-memory store, and restock notification logic
│   ├── static/
│   │   └── css/
│   │       └── style.css    # Botanical cream, sage-wave, and forest-green theme
│   └── templates/
│       ├── base.html        # Shared navbar, active version badge, and cafe footer
│       ├── index.html       # Storefront hero, genre filter bar, inventory, club signup
│       ├── search.html      # Keyword and genre search view
│       └── about.html       # Cafe menu, bookish goods, story, and contact details
├── k8s/
│   ├── deployment.yaml      # 2-replica Deployment with /health liveness/readiness probes
│   └── service.yaml         # ClusterIP Service exposing port 80 -> container port 8000
├── tests/
│   └── test_app.py          # Pytest suite covering API, validation, notifications, and UI/CSS
├── .github/
│   └── workflows/
│       ├── ci.yml           # Linting, unit/UI tests, Docker build, Trivy scan, GHCR push
│       └── cd.yml           # Self-hosted runner Kubernetes deployment & rollout verification
├── Dockerfile               # Container image running Gunicorn as non-root user appuser
└── requirements.txt         # Runtime and test dependencies (Flask, Gunicorn, pytest, ruff)
```

#clone and set up virtual environment, and run local checks
git clone [https://github.com/mourine2000/book-cafe-stock.git](https://github.com/mourine2000/book-cafe-stock.git)
cd book-cafe-stock

python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

# Run static linting and automated tests
ruff check .
pytest -v


#run the application directly on your machine
python -m app.main
# Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser (Ctrl+C to stop)

#Build, scan and test the container image locally
cd ~/projects/book-cafe-stock
docker build -t book-cafe-stock:local .

# Optional: run Trivy container scan if Trivy is installed
trivy image --severity HIGH,CRITICAL book-cafe-stock:local || true

# Smoke-test the container locally on port 8000
docker run --rm -d --name book-cafe-smoke -p 8000:8000 \
  -e APP_VERSION=v1.3.3 \
  -e APP_ENV=docker-local \
  book-cafe-stock:local

curl -s [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health) && echo ""
curl -s [http://127.0.0.1:8000/version](http://127.0.0.1:8000/version) && echo ""

docker stop book-cafe-smoke

#create the local kind cluster and deploy manifests
# Create kind cluster if not already running
kind get clusters | grep -q "^cicd-lab$" || kind create cluster --name cicd-lab
kubectl cluster-info --context kind-cicd-lab

# Apply Service and Deployment manifests
cd ~/projects/book-cafe-stock
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/book-cafe-stock --timeout=120s
kubectl get pods -o wide

# Trigger CI/CD via Branch merge and Semantic Version Tag
cd ~/projects/book-cafe-stock
source .venv/bin/activate
ruff check .
pytest -v

git checkout main
git pull origin main
# If merging a feature/style branch first:
# git merge --no-ff <branch-name>
git push origin main

# Push a new version tag to trigger CI (build, Trivy scan, GHCR push) and CD (kind rollout)
git tag v1.3.4
git push origin v1.3.4

# If your container does not update the image version tag automatically, point it towards the newly pushed GHCR tag
kubectl set image deployment/book-cafe-stock \
  book-cafe-stock=ghcr.io/mourine2000/book-cafe-stock:v1.3.4 \
  -n default 2>/dev/null || kubectl set image deployment/book-cafe-stock \
  book-cafe-stock=ghcr.io/mourine2000/book-cafe-stock:v1.3.4

kubectl rollout status deployment/book-cafe-stock --timeout=120s

# Access and Verify live kubernetes deployment
pkill -f "kubectl port-forward" || true
kubectl port-forward svc/book-cafe-stock 8090:80

# verify endpoints on a second terminal or browser
curl -s [http://127.0.0.1:8090/health](http://127.0.0.1:8090/health) && echo ""
curl -s [http://127.0.0.1:8090/version](http://127.0.0.1:8090/version) && echo ""
 
# RESTAPI and manual inventory examples
# List all books
curl -s [http://127.0.0.1:8090/books](http://127.0.0.1:8090/books) | python3 -m json.tool

# Search books by keyword or genre
curl -s "[http://127.0.0.1:8090/books/search?genre=fantasy](http://127.0.0.1:8090/books/search?genre=fantasy)" | python3 -m json.tool

# Add a book in stock (in_stock must be a strict JSON boolean: true or false)
curl -s -X POST [http://127.0.0.1:8090/books](http://127.0.0.1:8090/books) \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Piranesi",
    "author": "Susanna Clarke",
    "genre": "fantasy",
    "in_stock": true
  }' | python3 -m json.tool

# Update stock status on an existing book ID (triggers back-in-stock alerts when moving false -> true)
curl -s -X PATCH [http://127.0.0.1:8090/books/1/stock](http://127.0.0.1:8090/books/1/stock) \
  -H "Content-Type: application/json" \
  -d '{"in_stock": true}' | python3 -m json.tool

# Subscribe a reading-club member & view triggered notifications
curl -s -X POST [http://127.0.0.1:8090/members](http://127.0.0.1:8090/members) \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Maya Lin",
    "contact": "maya@example.com",
    "interest": "fantasy"
  }' | python3 -m json.tool

curl -s [http://127.0.0.1:8090/notifications](http://127.0.0.1:8090/notifications) | python3 -m json.tool


# Rollback and troubleshooting
kubectl rollout undo deployment/book-cafe-stock
kubectl rollout status deployment/book-cafe-stock --timeout=120s

# verify files running inside a pod
POD_NAME=$(kubectl get pods -l app=book-cafe-stock --field-selector=status.phase=Running -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$POD_NAME" -- ls -la /app/app /app/app/templates /app/app/static/css





