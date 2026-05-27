# AI-Powered DevOps Project — Complete Technical Documentation

**Document Version:** 1.0  
**Author:** Project Implementation Guide  
**Scope:** End-to-end implementation reference for a personal AI-assisted DevOps project hosted on Azure  
**Stack:** Flask · MySQL · Docker · Terraform · Azure · GitHub Actions · Prometheus · Grafana · Gemini AI · Python

---

## Table of Contents

1. [Project Overview & Goals](#1-project-overview--goals)
2. [System Architecture](#2-system-architecture)
3. [Repository Structure](#3-repository-structure)
4. [Prerequisites & Accounts Setup](#4-prerequisites--accounts-setup)
5. [Phase 1 — E-Commerce Application & Containerization](#5-phase-1--e-commerce-application--containerization)
6. [Phase 2 — Azure Infrastructure with Terraform](#6-phase-2--azure-infrastructure-with-terraform)
7. [Phase 3 — CI/CD Pipeline with GitHub Actions](#7-phase-3--cicd-pipeline-with-github-actions)
8. [Phase 4 — Observability Stack](#8-phase-4--observability-stack)
9. [Phase 5 — Chaos Engineering & Load Testing](#9-phase-5--chaos-engineering--load-testing)
10. [Phase 6 — AI DevOps Agent](#10-phase-6--ai-devops-agent)
11. [Security Considerations](#11-security-considerations)
12. [Cost Breakdown](#12-cost-breakdown)
13. [Troubleshooting Reference](#13-troubleshooting-reference)

---

## 1. Project Overview & Goals

### 1.1 What This Project Is

This project demonstrates a **production-grade DevOps pipeline** for a containerised e-commerce web application, deployed on Microsoft Azure and enriched with an AI-powered incident response agent. It is intentionally designed as a personal/learning project but uses the same patterns, tools, and workflows found in real enterprise environments.

The end state is:

- A live e-commerce website running in Docker containers on an Azure Ubuntu VM
- All infrastructure defined in Terraform (no manual portal configuration)
- Every code push to `main` automatically tested and deployed via GitHub Actions
- Full observability through Prometheus metrics, Grafana dashboards, and Alertmanager alerts
- An AI agent that receives alerts, gathers context from logs and metrics, queries Google Gemini, and presents a root-cause analysis with remediation steps

### 1.2 Why Each Technology Was Chosen

| Technology | Why |
|---|---|
| **Flask (Python)** | Lightweight, easy to add Prometheus metrics, minimal boilerplate |
| **MySQL** | Widely used relational database, excellent Docker image, real SQL skills |
| **Docker + Compose** | Portable, reproducible environments; industry standard |
| **Terraform** | Industry standard IaC for Azure; declarative, version-controlled |
| **Azure** | Free $200 credit for new accounts; strong VM/networking support |
| **GitHub Actions** | Native to GitHub, free for public repos, self-hosted runner support |
| **Prometheus + Grafana** | Industry standard observability stack; both open source |
| **Google Gemini Free Tier** | 1,500 free requests/day, no credit card, excellent reasoning quality |
| **FastAPI** | Async Python web framework; perfect for the AI agent webhook receiver |

### 1.3 Learning Outcomes

By completing this project you will have hands-on experience with:

- Infrastructure as Code (Terraform on Azure)
- Containerisation and Docker Compose orchestration
- CI/CD pipeline design and self-hosted runner configuration
- Metrics collection, dashboard creation, and threshold alerting
- Controlled chaos/load testing to validate monitoring
- LLM prompt engineering for technical SRE tasks
- Webhook-based microservice integration

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        GitHub Repository                         │
│  ┌─────────────┐   push to main   ┌──────────────────────────┐  │
│  │  Your Code  │ ─────────────────▶  GitHub Actions Pipeline  │  │
│  └─────────────┘                  └──────────┬───────────────┘  │
└─────────────────────────────────────────────┼───────────────────┘
                                              │ self-hosted runner
                                              ▼
┌─────────────────────────── Azure (Resource Group) ──────────────┐
│                                                                   │
│  ┌──────────── VNet (10.0.0.0/16) ──────────────────────────┐   │
│  │  ┌──────── Public Subnet (10.0.1.0/24) ─────────────┐    │   │
│  │  │                                                    │    │   │
│  │  │   Ubuntu 22.04 VM (Standard_B2s)                  │    │   │
│  │  │   Public IP: <vm-public-ip>                        │    │   │
│  │  │                                                    │    │   │
│  │  │   Docker Containers:                               │    │   │
│  │  │   ┌────────────┐  ┌───────────┐                   │    │   │
│  │  │   │ flask-app  │  │  mysql-db │  (app network)    │    │   │
│  │  │   │  :5000     │  │  :3306    │                   │    │   │
│  │  │   └────────────┘  └───────────┘                   │    │   │
│  │  │   ┌────────────┐  ┌───────────┐  ┌────────────┐  │    │   │
│  │  │   │ prometheus │  │  grafana  │  │alertmanager│  │    │   │
│  │  │   │  :9090     │  │  :3000    │  │  :9093     │  │    │   │
│  │  │   └────────────┘  └───────────┘  └────────────┘  │    │   │
│  │  │   ┌────────────┐  ┌───────────┐                   │    │   │
│  │  │   │node-export │  │  ai-agent │                   │    │   │
│  │  │   │  :9100     │  │  :8000    │                   │    │   │
│  │  │   └────────────┘  └───────────┘                   │    │   │
│  │  └────────────────────────────────────────────────────┘    │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                   │
│  Azure Blob Storage (Terraform remote state)                     │
└───────────────────────────────────────────────────────────────────┘
                              │
                              │ webhook + LLM query
                              ▼
                    Google AI Studio (Gemini 2.5 Flash)
                    Free tier: 1,500 requests/day
```

### 2.2 Docker Network Layout

All containers share a single user-defined bridge network called `app-network`. This gives them DNS resolution by container name (e.g., `flask-app` can reach the database at hostname `mysql-db`). Ports are only exposed to the host where explicitly needed for external access.

```
app-network (internal Docker bridge)
├── flask-app      → exposed: 0.0.0.0:5000
├── mysql-db       → internal only (3306 not published to host)
├── prometheus     → exposed: 0.0.0.0:9090
├── grafana        → exposed: 0.0.0.0:3000
├── alertmanager   → exposed: 0.0.0.0:9093
├── node-exporter  → exposed: 0.0.0.0:9100
└── ai-agent       → exposed: 0.0.0.0:8000
```

### 2.3 Data Flow: Alert → AI Agent → Response

```
1. Load test floods flask-app:5000 with HTTP requests
2. CPU/error metrics spike → Prometheus detects threshold breach
3. Prometheus fires alert rule → Alertmanager receives alert
4. Alertmanager sends POST webhook to ai-agent:8000/webhook
5. AI agent:
   a. Parses alert JSON (name, severity, labels, annotations)
   b. Runs: docker logs --tail 100 flask-app
   c. Runs: docker logs --tail 100 mysql-db
   d. Queries Prometheus HTTP API for current CPU, memory, error rate
   e. Formats everything into a structured LLM prompt
   f. POSTs prompt to Google Gemini 2.5 Flash API
6. Gemini responds with: root cause + 3 remediation steps + confidence
7. AI agent stores response and serves it via /incidents endpoint
8. You view the analysis in the Streamlit UI or Discord channel
```

---

## 3. Repository Structure

```
my-devops-project/
│
├── .github/
│   └── workflows/
│       ├── deploy.yml          # Main CI/CD pipeline (push to main)
│       └── pr-check.yml        # PR validation (lint + test, no deploy)
│
├── app/                        # Flask e-commerce application
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py                 # App entry point
│   ├── config.py               # Config from environment variables
│   ├── models.py               # SQLAlchemy models
│   ├── routes/
│   │   ├── products.py
│   │   ├── cart.py
│   │   └── checkout.py
│   ├── templates/              # Jinja2 HTML templates
│   └── static/                 # CSS, JS
│
├── ai-agent/                   # AI incident response microservice
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py                 # FastAPI webhook receiver
│   ├── context_gatherer.py     # Pulls logs + metrics
│   ├── llm_client.py           # Gemini API integration
│   ├── prompt_templates.py     # LLM prompt engineering
│   └── ui/
│       └── app.py              # Streamlit dashboard
│
├── terraform/                  # All infrastructure as code
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── terraform.tfvars        # Your values (gitignored)
│   ├── terraform.tfvars.example
│   └── modules/
│       ├── networking/
│       └── vm/
│
├── monitoring/                 # Observability configuration
│   ├── prometheus/
│   │   ├── prometheus.yml
│   │   └── alert.rules.yml
│   ├── grafana/
│   │   ├── provisioning/
│   │   │   ├── datasources/
│   │   │   │   └── prometheus.yml
│   │   │   └── dashboards/
│   │   │       └── dashboard.yml
│   │   └── dashboards/
│   │       ├── system.json
│   │       └── application.json
│   └── alertmanager/
│       └── alertmanager.yml
│
├── scripts/                    # Utility scripts
│   ├── bootstrap.sh            # cloud-init VM setup
│   ├── test_integration.sh     # CI integration test
│   ├── load_test/
│   │   └── locustfile.py
│   └── chaos/
│       ├── cpu_spike.sh
│       ├── db_killer.sh
│       └── cleanup.sh
│
├── sql/
│   └── init.sql                # Database schema + seed data
│
├── docker-compose.yml          # Full stack orchestration
├── docker-compose.override.yml # Local dev overrides
├── .env.example                # Environment variable template
├── .gitignore
└── README.md
```

---

## 4. Prerequisites & Accounts Setup

### 4.1 Required Accounts (all free)

| Account | Purpose | URL |
|---|---|---|
| GitHub | Source code, CI/CD | github.com |
| Microsoft Azure | Cloud infrastructure | portal.azure.com |
| Google AI Studio | Gemini API key | aistudio.google.com |
| Docker Hub | (Optional) image registry | hub.docker.com |

### 4.2 Local Tools Installation

Install the following on your local development machine:

```bash
# 1. Docker Desktop (includes Docker Compose)
# Download from: https://www.docker.com/products/docker-desktop

# 2. Terraform
# Download from: https://developer.hashicorp.com/terraform/install
# Verify:
terraform --version   # should show >= 1.6.0

# 3. Azure CLI
# Install via: https://learn.microsoft.com/en-us/cli/azure/install-azure-cli
# Verify:
az --version

# 4. Git
git --version

# 5. Python 3.11+
python3 --version
```

### 4.3 Azure Account Setup

**Step 1: Create Azure account and get free credits**

Go to portal.azure.com → Create free account. New accounts receive $200 credit valid for 30 days plus 12 months of free services.

**Step 2: Install and authenticate Azure CLI**

```bash
az login
# This opens a browser for authentication

# Verify your subscription is active:
az account show
# Note the "id" field — this is your subscription ID, needed for Terraform
```

**Step 3: Create a Service Principal for Terraform**

Terraform needs permission to create Azure resources on your behalf. A service principal is a non-interactive identity for this purpose.

```bash
# Replace <subscription-id> with your actual subscription ID
az ad sp create-for-rbac \
  --name "terraform-devops-sp" \
  --role "Contributor" \
  --scopes "/subscriptions/<subscription-id>" \
  --output json
```

This outputs a JSON object. Save all four values — you will never see the password again:

```json
{
  "appId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",      ← ARM_CLIENT_ID
  "displayName": "terraform-devops-sp",
  "password": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx", ← ARM_CLIENT_SECRET
  "tenant": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"       ← ARM_TENANT_ID
}
```

Your `ARM_SUBSCRIPTION_ID` is the subscription ID from Step 2.

**Step 4: Create a storage account for Terraform remote state**

```bash
# Variables — change the storage account name (must be globally unique, lowercase only)
RESOURCE_GROUP="rg-terraform-state"
STORAGE_ACCOUNT="tfstate<yourname>001"   # e.g., tfstaterahul001
CONTAINER_NAME="tfstate"
LOCATION="eastus"

# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION

# Create storage account
az storage account create \
  --name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku Standard_LRS

# Create blob container
az storage container create \
  --name $CONTAINER_NAME \
  --account-name $STORAGE_ACCOUNT
```

### 4.4 Google Gemini API Key

1. Go to aistudio.google.com
2. Click "Get API key" → "Create API key"
3. Copy the key — store it as `GEMINI_API_KEY` in your GitHub Secrets and `.env` file

### 4.5 SSH Key Generation

The VM will only accept SSH key-based authentication.

```bash
# Generate a dedicated key pair for this project
ssh-keygen -t ed25519 -C "devops-project-vm" -f ~/.ssh/devops_project_key

# View your public key (you will paste this into terraform.tfvars)
cat ~/.ssh/devops_project_key.pub
```

---

## 5. Phase 1 — E-Commerce Application & Containerization

### 5.1 The Flask Application

The application is a minimal e-commerce store with four main areas: product listing, product detail, shopping cart (session-based), and checkout (writes an order to MySQL). It is intentionally simple — the complexity in this project is in the infrastructure, not the business logic.

**File: `app/requirements.txt`**

```
Flask==3.0.3
Flask-SQLAlchemy==3.1.1
PyMySQL==1.1.1
cryptography==42.0.8
prometheus-flask-exporter==0.23.1
python-dotenv==1.0.1
gunicorn==22.0.0
```

**File: `app/config.py`**

```python
import os

class Config:
    # Database — reads from environment variables injected by Docker Compose
    DB_HOST     = os.environ.get("DB_HOST", "mysql-db")
    DB_PORT     = int(os.environ.get("DB_PORT", 3306))
    DB_NAME     = os.environ.get("DB_NAME", "ecommerce")
    DB_USER     = os.environ.get("DB_USER", "appuser")
    DB_PASSWORD = os.environ.get("DB_PASSWORD", "changeme")

    SQLALCHEMY_DATABASE_URI = (
        f"mysql+pymysql://{DB_USER}:{DB_PASSWORD}@{DB_HOST}:{DB_PORT}/{DB_NAME}"
    )
    SQLALCHEMY_TRACK_MODIFICATIONS = False

    SECRET_KEY = os.environ.get("FLASK_SECRET_KEY", "dev-secret-change-in-prod")

    # Prometheus metrics namespace
    PROMETHEUS_NAMESPACE = "ecommerce"
```

**File: `app/models.py`**

```python
from flask_sqlalchemy import SQLAlchemy
from datetime import datetime

db = SQLAlchemy()

class Product(db.Model):
    __tablename__ = "products"
    id          = db.Column(db.Integer, primary_key=True)
    name        = db.Column(db.String(200), nullable=False)
    description = db.Column(db.Text)
    price       = db.Column(db.Numeric(10, 2), nullable=False)
    stock       = db.Column(db.Integer, default=0)
    created_at  = db.Column(db.DateTime, default=datetime.utcnow)

class Order(db.Model):
    __tablename__ = "orders"
    id         = db.Column(db.Integer, primary_key=True)
    total      = db.Column(db.Numeric(10, 2), nullable=False)
    status     = db.Column(db.String(50), default="pending")
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    items      = db.relationship("OrderItem", backref="order", lazy=True)

class OrderItem(db.Model):
    __tablename__ = "order_items"
    id         = db.Column(db.Integer, primary_key=True)
    order_id   = db.Column(db.Integer, db.ForeignKey("orders.id"), nullable=False)
    product_id = db.Column(db.Integer, db.ForeignKey("products.id"), nullable=False)
    quantity   = db.Column(db.Integer, nullable=False)
    unit_price = db.Column(db.Numeric(10, 2), nullable=False)
```

**File: `app/main.py`**

```python
from flask import Flask
from prometheus_flask_exporter import PrometheusMetrics
from config import Config
from models import db

def create_app():
    app = Flask(__name__)
    app.config.from_object(Config)

    # Initialise SQLAlchemy
    db.init_app(app)

    # Initialise Prometheus — this auto-instruments every route
    # and exposes /metrics endpoint
    metrics = PrometheusMetrics(app, group_by="endpoint")
    metrics.info("app_info", "E-commerce application", version="1.0.0")

    # Register blueprints
    from routes.products import products_bp
    from routes.cart     import cart_bp
    from routes.checkout import checkout_bp

    app.register_blueprint(products_bp)
    app.register_blueprint(cart_bp,     url_prefix="/cart")
    app.register_blueprint(checkout_bp, url_prefix="/checkout")

    # Health check endpoint — used by Docker and CI
    @app.route("/health")
    def health():
        try:
            db.session.execute(db.text("SELECT 1"))
            return {"status": "healthy", "database": "connected"}, 200
        except Exception as e:
            return {"status": "unhealthy", "error": str(e)}, 503

    return app

app = create_app()

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=False)
```

**File: `app/routes/products.py`**

```python
from flask import Blueprint, render_template, abort
from models import Product

products_bp = Blueprint("products", __name__)

@products_bp.route("/")
def index():
    products = Product.query.filter(Product.stock > 0).all()
    return render_template("products/index.html", products=products)

@products_bp.route("/product/<int:product_id>")
def detail(product_id):
    product = Product.query.get_or_404(product_id)
    return render_template("products/detail.html", product=product)
```

**File: `app/routes/cart.py`**

```python
from flask import Blueprint, session, redirect, url_for, jsonify, request
from models import Product

cart_bp = Blueprint("cart", __name__)

def get_cart():
    return session.get("cart", {})

@cart_bp.route("/add/<int:product_id>", methods=["POST"])
def add(product_id):
    product = Product.query.get_or_404(product_id)
    cart = get_cart()
    cart[str(product_id)] = cart.get(str(product_id), 0) + 1
    session["cart"] = cart
    return redirect(url_for("products.index"))

@cart_bp.route("/")
def view():
    cart   = get_cart()
    items  = []
    total  = 0
    for pid, qty in cart.items():
        p = Product.query.get(int(pid))
        if p:
            items.append({"product": p, "quantity": qty, "subtotal": p.price * qty})
            total += p.price * qty
    return render_template("cart/view.html", items=items, total=total)
```

**File: `app/routes/checkout.py`**

```python
from flask import Blueprint, session, redirect, url_for, render_template
from models import db, Order, OrderItem, Product

checkout_bp = Blueprint("checkout", __name__)

@checkout_bp.route("/", methods=["POST"])
def process():
    cart = session.get("cart", {})
    if not cart:
        return redirect(url_for("cart.view"))

    total = 0
    order = Order(total=0)
    db.session.add(order)

    for pid, qty in cart.items():
        product = Product.query.get(int(pid))
        if product and product.stock >= qty:
            item = OrderItem(
                order=order,
                product_id=product.id,
                quantity=qty,
                unit_price=product.price
            )
            total           += product.price * qty
            product.stock   -= qty
            db.session.add(item)

    order.total    = total
    order.status   = "confirmed"
    db.session.commit()

    session.pop("cart", None)
    return render_template("checkout/success.html", order=order)
```

### 5.2 Database Initialisation Script

**File: `sql/init.sql`**

```sql
-- Create database and user
CREATE DATABASE IF NOT EXISTS ecommerce CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'appuser'@'%' IDENTIFIED BY '${DB_PASSWORD}';
GRANT ALL PRIVILEGES ON ecommerce.* TO 'appuser'@'%';
FLUSH PRIVILEGES;

USE ecommerce;

-- Products table
CREATE TABLE IF NOT EXISTS products (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(200)   NOT NULL,
    description TEXT,
    price       DECIMAL(10,2)  NOT NULL,
    stock       INT            DEFAULT 0,
    created_at  DATETIME       DEFAULT CURRENT_TIMESTAMP
);

-- Orders table
CREATE TABLE IF NOT EXISTS orders (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    total      DECIMAL(10,2)  NOT NULL,
    status     VARCHAR(50)    DEFAULT 'pending',
    created_at DATETIME       DEFAULT CURRENT_TIMESTAMP
);

-- Order items table
CREATE TABLE IF NOT EXISTS order_items (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    order_id   INT            NOT NULL,
    product_id INT            NOT NULL,
    quantity   INT            NOT NULL,
    unit_price DECIMAL(10,2)  NOT NULL,
    FOREIGN KEY (order_id)   REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

-- Seed data
INSERT INTO products (name, description, price, stock) VALUES
  ('Wireless Keyboard',    'Compact Bluetooth keyboard',                  49.99, 50),
  ('USB-C Hub',            '7-in-1 multiport adapter',                   35.99, 30),
  ('Mechanical Keyboard',  'TKL layout with brown switches',              89.99, 20),
  ('Webcam 1080p',         'Full HD webcam with built-in microphone',     45.99, 40),
  ('LED Desk Lamp',        'Touch-controlled lamp with USB charging',     29.99, 60),
  ('Mouse Pad XL',         'Extra-large gaming mouse pad',               19.99, 80),
  ('HDMI Cable 2m',        '4K@60Hz high-speed cable',                    9.99, 100),
  ('Laptop Stand',         'Adjustable aluminium laptop stand',           39.99, 35);
```

### 5.3 Dockerfile

**File: `app/Dockerfile`**

```dockerfile
# ── Stage 1: dependency builder ─────────────────────────────────────────────
FROM python:3.11-slim AS builder

WORKDIR /build

# Install build tools needed for some Python packages
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    default-libmysqlclient-dev \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ── Stage 2: runtime image ───────────────────────────────────────────────────
FROM python:3.11-slim

# Create non-root user for security
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

# Copy installed packages from builder
COPY --from=builder /install /usr/local

# Copy application code
COPY . .

# Fix permissions
RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 5000

# Use gunicorn for production — 4 worker processes
# gunicorn handles graceful shutdown, request queuing, worker recycling
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "4", \
     "--timeout", "60", "--access-logfile", "-", "--error-logfile", "-", \
     "main:app"]
```

**Why gunicorn instead of Flask's built-in server?**

Flask's development server is single-threaded and not suitable for concurrent load. Gunicorn spawns multiple worker processes, handles graceful restarts, and is what every production Flask deployment uses.

### 5.4 Docker Compose — Full Stack

**File: `docker-compose.yml`**

```yaml
version: "3.9"

# Named volumes — data persists across container restarts
volumes:
  mysql_data:
  prometheus_data:
  grafana_data:

# Internal network — containers communicate by service name
networks:
  app-network:
    driver: bridge

services:

  # ── E-commerce Flask application ────────────────────────────────
  flask-app:
    build:
      context: ./app
      dockerfile: Dockerfile
    container_name: flask-app
    restart: unless-stopped
    networks: [app-network]
    ports:
      - "5000:5000"
    environment:
      DB_HOST:         mysql-db
      DB_PORT:         "3306"
      DB_NAME:         ecommerce
      DB_USER:         appuser
      DB_PASSWORD:     ${DB_PASSWORD}
      FLASK_SECRET_KEY: ${FLASK_SECRET_KEY}
    depends_on:
      mysql-db:
        condition: service_healthy   # Wait until MySQL passes its healthcheck
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s   # Give gunicorn + DB connection time to initialise

  # ── MySQL database ───────────────────────────────────────────────
  mysql-db:
    image: mysql:8.0
    container_name: mysql-db
    restart: unless-stopped
    networks: [app-network]
    # Note: port 3306 is NOT published to the host for security.
    # Only containers on app-network can reach the database.
    volumes:
      - mysql_data:/var/lib/mysql
      - ./sql/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE:      ecommerce
      MYSQL_USER:          appuser
      MYSQL_PASSWORD:      ${DB_PASSWORD}
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "appuser", "-p${DB_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  # ── Prometheus metrics collection ───────────────────────────────
  prometheus:
    image: prom/prometheus:v2.53.0
    container_name: prometheus
    restart: unless-stopped
    networks: [app-network]
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./monitoring/prometheus/alert.rules.yml:/etc/prometheus/alert.rules.yml:ro
      - prometheus_data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--storage.tsdb.retention.time=15d"   # Keep 15 days of metrics
      - "--web.enable-lifecycle"               # Allow hot config reload via POST /-/reload

  # ── Grafana dashboards ───────────────────────────────────────────
  grafana:
    image: grafana/grafana:11.1.0
    container_name: grafana
    restart: unless-stopped
    networks: [app-network]
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning:ro
      - ./monitoring/grafana/dashboards:/var/lib/grafana/dashboards:ro
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP:     "false"
      GF_SERVER_DOMAIN:           ${VM_PUBLIC_IP}

  # ── Alertmanager ────────────────────────────────────────────────
  alertmanager:
    image: prom/alertmanager:v0.27.0
    container_name: alertmanager
    restart: unless-stopped
    networks: [app-network]
    ports:
      - "9093:9093"
    volumes:
      - ./monitoring/alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro

  # ── Node Exporter (OS-level metrics) ────────────────────────────
  node-exporter:
    image: prom/node-exporter:v1.8.1
    container_name: node-exporter
    restart: unless-stopped
    networks: [app-network]
    ports:
      - "9100:9100"
    # These mounts give node-exporter read access to host OS metrics
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - "--path.procfs=/host/proc"
      - "--path.rootfs=/rootfs"
      - "--path.sysfs=/host/sys"
      - "--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)"

  # ── AI Agent (webhook receiver + LLM integration) ───────────────
  ai-agent:
    build:
      context: ./ai-agent
      dockerfile: Dockerfile
    container_name: ai-agent
    restart: unless-stopped
    networks: [app-network]
    ports:
      - "8000:8000"   # FastAPI webhook
      - "8501:8501"   # Streamlit UI
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock  # Allow agent to run docker commands
    environment:
      GEMINI_API_KEY:     ${GEMINI_API_KEY}
      PROMETHEUS_URL:     http://prometheus:9090
      FLASK_CONTAINER:    flask-app
      MYSQL_CONTAINER:    mysql-db
```

**File: `.env.example`** (copy to `.env` and fill in values; `.env` is gitignored)

```bash
# Database
DB_PASSWORD=SuperSecurePassword123!
MYSQL_ROOT_PASSWORD=RootPassword456!

# Flask
FLASK_SECRET_KEY=a-very-long-random-string-here

# Grafana
GRAFANA_PASSWORD=GrafanaAdmin789!

# AI Agent
GEMINI_API_KEY=AIzaSy...your-key-here

# VM public IP (update after Terraform apply)
VM_PUBLIC_IP=0.0.0.0
```

### 5.5 Integration Test Script

This script is called by the CI pipeline to verify the app works before deploying.

**File: `scripts/test_integration.sh`**

```bash
#!/bin/bash
set -e   # Exit immediately on any error

BASE_URL="http://localhost:5000"
PASS=0
FAIL=0

echo "=============================="
echo "  Integration Test Suite"
echo "=============================="

run_test() {
  local name=$1
  local result=$2   # 0 = pass, 1 = fail
  if [ "$result" -eq 0 ]; then
    echo "  ✓ PASS: $name"
    PASS=$((PASS + 1))
  else
    echo "  ✗ FAIL: $name"
    FAIL=$((FAIL + 1))
  fi
}

# Wait for the app to be ready (up to 60 seconds)
echo "Waiting for application to be ready..."
for i in $(seq 1 12); do
  if curl -sf "$BASE_URL/health" > /dev/null 2>&1; then
    echo "Application is ready."
    break
  fi
  echo "  Attempt $i/12 — waiting 5s..."
  sleep 5
  if [ "$i" -eq 12 ]; then
    echo "Application did not become ready in 60 seconds."
    exit 1
  fi
done

# Test 1: Health endpoint returns 200 with database connected
HEALTH=$(curl -sf "$BASE_URL/health")
if echo "$HEALTH" | grep -q '"status": "healthy"'; then
  run_test "Health endpoint — database connected" 0
else
  run_test "Health endpoint — database connected" 1
fi

# Test 2: Products page returns 200
HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$BASE_URL/")
run_test "Products page returns 200" $([ "$HTTP_STATUS" == "200" ] && echo 0 || echo 1)

# Test 3: Metrics endpoint is exposed
METRICS=$(curl -sf "$BASE_URL/metrics")
if echo "$METRICS" | grep -q "flask_http_request_duration_seconds"; then
  run_test "Prometheus /metrics endpoint exposed" 0
else
  run_test "Prometheus /metrics endpoint exposed" 1
fi

# Test 4: Database write — place an order via POST
# First get a product ID from the page
PRODUCT_CHECK=$(curl -sf "$BASE_URL/" | grep -o 'product/[0-9]*' | head -1)
if [ -n "$PRODUCT_CHECK" ]; then
  run_test "Products loaded from database" 0
else
  run_test "Products loaded from database" 1
fi

# Summary
echo "=============================="
echo "  Results: $PASS passed, $FAIL failed"
echo "=============================="

if [ "$FAIL" -gt 0 ]; then
  exit 1
fi
```

---

## 6. Phase 2 — Azure Infrastructure with Terraform

### 6.1 Terraform Project Overview

Terraform reads `.tf` files, builds a dependency graph, and creates/updates/destroys Azure resources to match the declared state. The state file tracks what currently exists — never edit it manually.

**Key concepts for this project:**

- `terraform init` — downloads the Azure provider plugin and configures the remote state backend
- `terraform plan` — shows what will be created/changed/destroyed (no changes made)
- `terraform apply` — executes the plan
- `terraform destroy` — tears everything down (remember to do this when done to avoid charges)

### 6.2 Backend Configuration (Remote State)

**File: `terraform/main.tf`** (backend block at top)

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.110.0"
    }
  }

  # Remote state stored in Azure Blob Storage
  # This allows Terraform to safely lock state during applies
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "tfstate<yourname>001"   # change this
    container_name       = "tfstate"
    key                  = "devops-project.tfstate"
  }
}

provider "azurerm" {
  features {}
  # Credentials come from environment variables:
  # ARM_CLIENT_ID, ARM_CLIENT_SECRET, ARM_TENANT_ID, ARM_SUBSCRIPTION_ID
  # Set these in your shell before running terraform commands
}
```

### 6.3 Variables

**File: `terraform/variables.tf`**

```hcl
variable "project_name" {
  description = "Short name prefix for all resources"
  type        = string
  default     = "devops-proj"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "eastus"
}

variable "vm_size" {
  description = "Azure VM SKU"
  type        = string
  default     = "Standard_B2s"   # 2 vCPU, 4GB RAM — sufficient for all containers
}

variable "admin_username" {
  description = "Linux VM admin username"
  type        = string
  default     = "azureuser"
}

variable "ssh_public_key_path" {
  description = "Path to your SSH public key file"
  type        = string
  default     = "~/.ssh/devops_project_key.pub"
}

variable "allowed_ssh_ip" {
  description = "Your public IP address — SSH is restricted to this IP only"
  type        = string
  # Find your IP: curl https://api.ipify.org
}
```

**File: `terraform/terraform.tfvars`** (gitignored)

```hcl
project_name        = "devops-proj"
location            = "eastus"
vm_size             = "Standard_B2s"
admin_username      = "azureuser"
ssh_public_key_path = "~/.ssh/devops_project_key.pub"
allowed_ssh_ip      = "YOUR.PUBLIC.IP.HERE"   # curl https://api.ipify.org
```

### 6.4 Networking Resources

**File: `terraform/main.tf`** (networking section)

```hcl
# Resource group — logical container for all project resources
resource "azurerm_resource_group" "main" {
  name     = "rg-${var.project_name}"
  location = var.location

  tags = {
    Project     = var.project_name
    Environment = "dev"
    ManagedBy   = "terraform"
  }
}

# Virtual Network — the private network address space
resource "azurerm_virtual_network" "main" {
  name                = "vnet-${var.project_name}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  address_space       = ["10.0.0.0/16"]  # 65,534 usable addresses
}

# Public subnet — VM lives here and gets a public IP
resource "azurerm_subnet" "public" {
  name                 = "subnet-public"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.1.0/24"]  # 254 usable addresses
}

# Public IP address — static so it doesn't change across VM restarts
resource "azurerm_public_ip" "vm" {
  name                = "pip-${var.project_name}-vm"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  allocation_method   = "Static"
  sku                 = "Standard"
}

# Network Security Group — Azure's firewall for the VM
resource "azurerm_network_security_group" "vm" {
  name                = "nsg-${var.project_name}-vm"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location

  # Rule: Allow SSH only from your IP
  security_rule {
    name                       = "AllowSSH"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = var.allowed_ssh_ip
    destination_address_prefix = "*"
  }

  # Rule: Allow HTTP traffic for Flask app
  security_rule {
    name                       = "AllowHTTPApp"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "5000"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  # Rule: Allow Grafana dashboards
  security_rule {
    name                       = "AllowGrafana"
    priority                   = 120
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "3000"
    source_address_prefix      = var.allowed_ssh_ip   # Restrict to your IP
    destination_address_prefix = "*"
  }

  # Rule: Allow Prometheus UI
  security_rule {
    name                       = "AllowPrometheus"
    priority                   = 130
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "9090"
    source_address_prefix      = var.allowed_ssh_ip
    destination_address_prefix = "*"
  }

  # Rule: Allow Alertmanager UI
  security_rule {
    name                       = "AllowAlertmanager"
    priority                   = 140
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "9093"
    source_address_prefix      = var.allowed_ssh_ip
    destination_address_prefix = "*"
  }

  # Rule: Allow AI Agent + Streamlit UI
  security_rule {
    name                       = "AllowAIAgent"
    priority                   = 150
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_ranges    = ["8000", "8501"]
    source_address_prefix      = var.allowed_ssh_ip
    destination_address_prefix = "*"
  }

  # Default: deny all other inbound traffic
  # (Azure NSGs have implicit deny-all at priority 65500)
}

# Network Interface Card — connects VM to subnet
resource "azurerm_network_interface" "vm" {
  name                = "nic-${var.project_name}-vm"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.public.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.vm.id
  }
}

# Associate NSG with Network Interface
resource "azurerm_network_interface_security_group_association" "vm" {
  network_interface_id      = azurerm_network_interface.vm.id
  network_security_group_id = azurerm_network_security_group.vm.id
}
```

### 6.5 Virtual Machine

```hcl
# Linux Virtual Machine
resource "azurerm_linux_virtual_machine" "main" {
  name                = "vm-${var.project_name}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  size                = var.vm_size
  admin_username      = var.admin_username

  # Disable password authentication — SSH keys only
  disable_password_authentication = true

  admin_ssh_key {
    username   = var.admin_username
    public_key = file(var.ssh_public_key_path)
  }

  network_interface_ids = [azurerm_network_interface.vm.id]

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
    disk_size_gb         = 30   # 30GB is sufficient; can expand later
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts-gen2"
    version   = "latest"
  }

  # cloud-init script — runs ONCE on first boot
  # base64encode() wraps the script for safe transmission
  custom_data = base64encode(file("${path.module}/../scripts/bootstrap.sh"))

  tags = {
    Project   = var.project_name
    ManagedBy = "terraform"
  }
}
```

### 6.6 Cloud-Init Bootstrap Script

This script runs automatically on the first VM boot, configuring everything needed to host Docker containers.

**File: `scripts/bootstrap.sh`**

```bash
#!/bin/bash
# cloud-init bootstrap script
# Runs as root on first VM boot
# Installs Docker, Docker Compose, and prepares the working directory

set -euxo pipefail
# -e: exit on error
# -u: treat unset variables as errors
# -x: print each command before executing (visible in cloud-init logs)
# -o pipefail: catch errors in piped commands

LOG="/var/log/bootstrap.log"
exec > >(tee -a $LOG) 2>&1

echo "=============================="
echo "  Bootstrap started at $(date)"
echo "=============================="

# 1. System update
apt-get update -y
apt-get upgrade -y

# 2. Install dependencies
apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    git \
    htop \
    unzip \
    jq \
    net-tools

# 3. Install Docker Engine (official Docker install method)
# Remove any old/conflicting packages
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
    apt-get remove -y $pkg 2>/dev/null || true
done

# Add Docker's official GPG key
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
apt-get update -y
apt-get install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin

# 4. Enable Docker to start on boot
systemctl enable docker
systemctl start docker

# 5. Add the VM admin user to the docker group
# This allows running docker commands without sudo
usermod -aG docker azureuser

# 6. Create working directory for the application
mkdir -p /app
chown azureuser:azureuser /app

# 7. Create directory for the GitHub Actions runner
mkdir -p /home/azureuser/actions-runner
chown azureuser:azureuser /home/azureuser/actions-runner

# 8. Configure system limits for production workloads
# Increase file descriptor limits for Docker containers
cat >> /etc/security/limits.conf <<EOF
azureuser soft nofile 65536
azureuser hard nofile 65536
EOF

# 9. Install stress-ng for chaos testing
apt-get install -y stress-ng

echo "=============================="
echo "  Bootstrap completed at $(date)"
echo "=============================="

# cloud-init completion signal
touch /var/log/bootstrap-complete
```

**How to verify cloud-init ran successfully:**

```bash
# SSH into the VM after it boots
ssh -i ~/.ssh/devops_project_key azureuser@<vm-public-ip>

# Check cloud-init logs
sudo cat /var/log/cloud-init-output.log
sudo cat /var/log/bootstrap.log

# Verify Docker is installed
docker --version
docker compose version
```

### 6.7 Terraform Outputs

**File: `terraform/outputs.tf`**

```hcl
output "vm_public_ip" {
  description = "Public IP of the VM — use this to SSH and access services"
  value       = azurerm_public_ip.vm.ip_address
}

output "vm_private_ip" {
  description = "Private IP within the VNet"
  value       = azurerm_network_interface.vm.private_ip_address
}

output "resource_group_name" {
  description = "Resource group name — needed for Azure CLI commands"
  value       = azurerm_resource_group.main.name
}

output "ssh_command" {
  description = "Ready-to-use SSH command"
  value       = "ssh -i ~/.ssh/devops_project_key ${var.admin_username}@${azurerm_public_ip.vm.ip_address}"
}
```

### 6.8 Deploying the Infrastructure

```bash
# Navigate to the terraform directory
cd terraform

# Set Azure credentials as environment variables
export ARM_CLIENT_ID="<appId from service principal>"
export ARM_CLIENT_SECRET="<password from service principal>"
export ARM_TENANT_ID="<tenant from service principal>"
export ARM_SUBSCRIPTION_ID="<your subscription id>"

# Step 1: Initialise Terraform (downloads providers, configures backend)
terraform init

# Step 2: Validate your configuration syntax
terraform validate

# Step 3: Preview what will be created (always review before applying)
terraform plan

# Step 4: Create all resources (~3-5 minutes)
terraform apply
# Type 'yes' when prompted

# Step 5: Get the VM's IP address
terraform output vm_public_ip

# IMPORTANT: Update .env file with the VM public IP
# Update terraform.tfvars if your public IP changes (run terraform apply again)
```

---

## 7. Phase 3 — CI/CD Pipeline with GitHub Actions

### 7.1 Self-Hosted Runner Setup

A self-hosted runner is a process running on the VM that listens for GitHub Actions jobs and executes them locally. This gives the pipeline direct access to Docker, the filesystem, and all running containers.

**On the VM:**

```bash
# SSH into the VM
ssh -i ~/.ssh/devops_project_key azureuser@<vm-public-ip>

# Create runner directory (already created by cloud-init)
cd /home/azureuser/actions-runner

# Download the runner package
# Find the exact URL at: github.com/<your-repo>/settings/actions/runners/new
# Select: Linux, x64
curl -o actions-runner-linux-x64-2.319.0.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.319.0/actions-runner-linux-x64-2.319.0.tar.gz

# Extract
tar xzf ./actions-runner-linux-x64-2.319.0.tar.gz

# Configure — you need the token from GitHub:
# Go to: github.com/<your-repo>/settings/actions/runners/new
# Copy the token shown on that page
./config.sh \
  --url https://github.com/<your-username>/<your-repo> \
  --token <REGISTRATION_TOKEN> \
  --name "azure-vm" \
  --labels "azure-vm,linux,x64" \
  --work "_work" \
  --unattended

# Install and start as a systemd service (survives VM reboots)
sudo ./svc.sh install
sudo ./svc.sh start

# Verify it's running
sudo ./svc.sh status
```

**Verify in GitHub:** Go to your repo → Settings → Actions → Runners. You should see `azure-vm` listed as Idle (green).

### 7.2 GitHub Repository Secrets

Go to your repo → Settings → Secrets and variables → Actions → New repository secret. Add each of the following:

| Secret Name | Value | Used In |
|---|---|---|
| `DB_PASSWORD` | Your database password | docker-compose |
| `MYSQL_ROOT_PASSWORD` | MySQL root password | docker-compose |
| `FLASK_SECRET_KEY` | Random string (32+ chars) | Flask sessions |
| `GRAFANA_PASSWORD` | Grafana admin password | Grafana login |
| `GEMINI_API_KEY` | From aistudio.google.com | AI agent |
| `VM_PUBLIC_IP` | From terraform output | Grafana config |

### 7.3 Main Deployment Pipeline

**File: `.github/workflows/deploy.yml`**

```yaml
name: Build, Test, and Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:   # Allows manual trigger from GitHub UI

# Prevent multiple deploys running at the same time
concurrency:
  group: production-deploy
  cancel-in-progress: false   # Never cancel an in-progress deploy

jobs:
  deploy:
    name: Deploy to Azure VM
    # This job runs on our self-hosted runner (the Azure VM itself)
    runs-on: [self-hosted, azure-vm]

    steps:
      # Step 1: Pull the latest code onto the VM
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          path: /app   # Check out directly into the working directory

      # Step 2: Write environment variables from GitHub Secrets to a .env file
      # The .env file is read by docker-compose
      - name: Write .env file
        working-directory: /app
        run: |
          cat > .env << EOF
          DB_PASSWORD=${{ secrets.DB_PASSWORD }}
          MYSQL_ROOT_PASSWORD=${{ secrets.MYSQL_ROOT_PASSWORD }}
          FLASK_SECRET_KEY=${{ secrets.FLASK_SECRET_KEY }}
          GRAFANA_PASSWORD=${{ secrets.GRAFANA_PASSWORD }}
          GEMINI_API_KEY=${{ secrets.GEMINI_API_KEY }}
          VM_PUBLIC_IP=${{ secrets.VM_PUBLIC_IP }}
          EOF
          echo ".env file written (values hidden)"

      # Step 3: Build fresh Docker images
      - name: Build Docker images
        working-directory: /app
        run: |
          docker compose build --no-cache --parallel
          echo "Build completed successfully"

      # Step 4: Start services in detached mode for integration testing
      # We only start the app and database for tests — not full observability stack
      - name: Start services for testing
        working-directory: /app
        run: |
          docker compose up -d flask-app mysql-db
          echo "Services starting..."

      # Step 5: Run integration tests
      - name: Run integration tests
        working-directory: /app
        run: |
          chmod +x scripts/test_integration.sh
          bash scripts/test_integration.sh

      # Step 6: Deploy full stack (only if tests pass)
      - name: Deploy full stack
        working-directory: /app
        run: |
          # Bring up ALL services
          # --remove-orphans cleans up containers from previous compose versions
          docker compose up -d --remove-orphans
          echo "Full stack deployed"

      # Step 7: Verify deployment health
      - name: Verify deployment
        working-directory: /app
        run: |
          # Wait 30 seconds for containers to fully start
          sleep 30

          # Check all critical containers are running
          for container in flask-app mysql-db prometheus grafana alertmanager ai-agent; do
            STATUS=$(docker inspect --format='{{.State.Status}}' $container 2>/dev/null || echo "missing")
            if [ "$STATUS" != "running" ]; then
              echo "FAIL: Container $container is $STATUS"
              docker compose logs $container --tail 50
              exit 1
            fi
            echo "OK: $container is running"
          done

      # Step 8: Clean up dangling Docker images to save disk space
      - name: Clean up Docker
        if: always()   # Run even if previous steps failed
        run: |
          docker image prune -f
          echo "Docker cleanup complete"

      # Step 9: Notify on failure
      - name: Report failure
        if: failure()
        run: |
          echo "::error::Deployment failed. Check logs above for details."
          # You can add Discord webhook or email notification here
```

### 7.4 PR Validation Pipeline

**File: `.github/workflows/pr-check.yml`**

```yaml
name: PR Validation

on:
  pull_request:
    branches: [main]

jobs:
  lint-and-test:
    name: Lint and Unit Test
    runs-on: [self-hosted, azure-vm]

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install Python dependencies
        working-directory: app
        run: pip install -r requirements.txt flake8 pytest

      - name: Lint with flake8
        working-directory: app
        run: |
          # Stop the build if there are Python syntax errors or undefined names
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
          # Treat all other issues as warnings
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics

      - name: Validate docker-compose syntax
        run: docker compose config --quiet

      - name: Validate Terraform
        working-directory: terraform
        run: |
          terraform init -backend=false   # Skip backend init for validation
          terraform validate
```

---

## 8. Phase 4 — Observability Stack

### 8.1 Prometheus Configuration

**File: `monitoring/prometheus/prometheus.yml`**

```yaml
global:
  scrape_interval:     15s   # Collect metrics every 15 seconds
  evaluation_interval: 15s   # Evaluate alert rules every 15 seconds
  scrape_timeout:      10s

# Load alert rules
rule_files:
  - "/etc/prometheus/alert.rules.yml"

# Send alerts to Alertmanager
alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

# Scrape targets
scrape_configs:

  # Prometheus monitors itself
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  # Node Exporter — OS-level metrics (CPU, RAM, disk, network)
  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
    relabel_configs:
      - target_label: instance
        replacement: "azure-vm"   # Human-readable instance name

  # Flask application — custom app metrics via /metrics
  - job_name: "flask-app"
    static_configs:
      - targets: ["flask-app:5000"]
    metrics_path: "/metrics"
    relabel_configs:
      - target_label: instance
        replacement: "ecommerce-app"

  # MySQL Exporter (optional — requires mysql-exporter container)
  # Uncomment if you add the mysql-exporter service
  # - job_name: "mysql"
  #   static_configs:
  #     - targets: ["mysql-exporter:9104"]
```

### 8.2 Alert Rules

**File: `monitoring/prometheus/alert.rules.yml`**

```yaml
groups:

  - name: system_alerts
    rules:

      # Alert when CPU has been above 85% for 2 minutes
      - alert: HighCPUUsage
        expr: |
          100 - (avg by(instance)
            (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 85
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is {{ $value | humanize }}% (threshold: 85%)"

      # Alert when memory usage is above 90%
      - alert: HighMemoryUsage
        expr: |
          (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 90
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage"
          description: "Memory usage is {{ $value | humanize }}%"

      # Alert when disk is above 85% full
      - alert: DiskSpaceRunningLow
        expr: |
          (node_filesystem_avail_bytes{mountpoint="/"} /
           node_filesystem_size_bytes{mountpoint="/"}) * 100 < 15
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Low disk space"
          description: "Only {{ $value | humanize }}% disk space remaining"

  - name: application_alerts
    rules:

      # Alert when Flask app returns 5xx errors
      - alert: HighErrorRate
        expr: |
          rate(flask_http_request_duration_seconds_count{status=~"5.."}[5m]) /
          rate(flask_http_request_duration_seconds_count[5m]) > 0.05
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "High HTTP error rate"
          description: "{{ $value | humanizePercentage }} of requests are failing"

      # Alert when Flask app is down (no metrics received)
      - alert: AppDown
        expr: up{job="flask-app"} == 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "E-commerce application is down"
          description: "No metrics received from flask-app for 30 seconds"

      # Alert when request latency p95 is above 2 seconds
      - alert: HighLatency
        expr: |
          histogram_quantile(0.95,
            rate(flask_http_request_duration_seconds_bucket[5m])) > 2
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High request latency"
          description: "95th percentile latency is {{ $value }}s"

  - name: database_alerts
    rules:

      # Alert when database connection fails (app health check reports unhealthy)
      - alert: DatabaseConnectionFailed
        expr: |
          flask_http_request_duration_seconds_count{endpoint="/health", status="503"} > 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "Database connection failure"
          description: "Flask app health check is returning 503 — database may be down"
```

### 8.3 Alertmanager Configuration

**File: `monitoring/alertmanager/alertmanager.yml`**

```yaml
global:
  resolve_timeout: 5m
  # How long to wait before sending a "resolved" notification

route:
  # Default receiver for all alerts
  receiver: "ai-agent-webhook"

  # Group alerts by alertname to avoid alert floods
  group_by: ["alertname", "severity"]

  # Wait 30 seconds before sending grouped alert (collects related alerts)
  group_wait: 30s

  # Wait 5 minutes before sending another alert for the same group
  group_interval: 5m

  # Resend if alert is still firing after 4 hours
  repeat_interval: 4h

  # Route critical alerts immediately with no grouping wait
  routes:
    - match:
        severity: critical
      group_wait: 10s
      receiver: "ai-agent-webhook"

receivers:
  - name: "ai-agent-webhook"
    webhook_configs:
      - url: "http://ai-agent:8000/webhook"
        send_resolved: true   # Also notify when alert resolves
        timeout: 30s
        # The JSON payload Alertmanager sends:
        # {
        #   "receiver": "ai-agent-webhook",
        #   "status": "firing",
        #   "alerts": [{
        #     "status": "firing",
        #     "labels": {"alertname": "HighCPUUsage", "severity": "warning", ...},
        #     "annotations": {"summary": "...", "description": "..."},
        #     "startsAt": "2024-01-01T00:00:00Z"
        #   }],
        #   "commonLabels": {...},
        #   "commonAnnotations": {...}
        # }

inhibit_rules:
  # If AppDown is firing, suppress other app alerts (they're symptoms, not causes)
  - source_match:
      alertname: "AppDown"
    target_match_re:
      alertname: "HighErrorRate|HighLatency"
    equal: ["instance"]
```

### 8.4 Grafana Provisioning

**File: `monitoring/grafana/provisioning/datasources/prometheus.yml`**

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      timeInterval: "15s"
```

**File: `monitoring/grafana/provisioning/dashboards/dashboard.yml`**

```yaml
apiVersion: 1

providers:
  - name: "default"
    type: file
    disableDeletion: false
    updateIntervalSeconds: 30
    allowUiUpdates: true
    options:
      path: /var/lib/grafana/dashboards
      foldersFromFilesStructure: false
```

### 8.5 Key Grafana Dashboard Panels

Rather than showing the full 300-line JSON, here are the key PromQL queries for the most important panels. Enter these when building your Grafana dashboards manually:

**CPU Usage (%):**
```promql
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
```

**Memory Usage (%):**
```promql
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```

**Disk Usage (%):**
```promql
100 - ((node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100)
```

**HTTP Requests Per Second:**
```promql
rate(flask_http_request_duration_seconds_count[1m])
```

**HTTP Error Rate (%):**
```promql
(rate(flask_http_request_duration_seconds_count{status=~"5.."}[5m]) / rate(flask_http_request_duration_seconds_count[5m])) * 100
```

**Request Latency p95 (seconds):**
```promql
histogram_quantile(0.95, rate(flask_http_request_duration_seconds_bucket[5m]))
```

---

## 9. Phase 5 — Chaos Engineering & Load Testing

### 9.1 Load Test with Locust

**File: `scripts/load_test/locustfile.py`**

```python
from locust import HttpUser, task, between
import random

class EcommerceUser(HttpUser):
    """
    Simulates a realistic e-commerce user session.
    Each virtual user waits 1-3 seconds between actions,
    mimicking real browsing behaviour.
    """
    wait_time = between(1, 3)

    def on_start(self):
        """Called when a virtual user starts. Browse the homepage first."""
        self.client.get("/")

    @task(5)   # Weight 5: most common action — browse products
    def browse_products(self):
        self.client.get("/", name="browse_products")

    @task(3)   # Weight 3: view a specific product
    def view_product(self):
        product_id = random.randint(1, 8)
        self.client.get(f"/product/{product_id}", name="view_product")

    @task(2)   # Weight 2: add to cart
    def add_to_cart(self):
        product_id = random.randint(1, 8)
        self.client.post(
            f"/cart/add/{product_id}",
            name="add_to_cart",
            allow_redirects=True
        )

    @task(1)   # Weight 1: least common — view cart
    def view_cart(self):
        self.client.get("/cart/", name="view_cart")

    @task(1)   # Weight 1: health check (simulates monitoring probes)
    def health_check(self):
        self.client.get("/health", name="health_check")
```

**Running the load test:**

```bash
# Install Locust
pip install locust

# Run headless — 200 users ramping up over 30 seconds for 3 minutes
cd scripts/load_test
locust \
  --headless \
  --users 200 \
  --spawn-rate 10 \
  --run-time 3m \
  --host http://<vm-public-ip>:5000 \
  --csv results \
  --html report.html

# Alternatively, run the web UI (open browser at localhost:8089)
locust --host http://<vm-public-ip>:5000
```

### 9.2 Chaos Scripts

**File: `scripts/chaos/cpu_spike.sh`**

```bash
#!/bin/bash
# Spike CPU to 95%+ for 3 minutes
# This should trigger the HighCPUUsage alert

echo "Starting CPU spike (3 minutes)..."
echo "Watch Grafana: http://<vm-ip>:3000"
echo "Watch Alertmanager: http://<vm-ip>:9093"

# stress-ng: 4 workers (matches vCPU count), run for 180 seconds
stress-ng --cpu 4 --timeout 180s --metrics-brief

echo "CPU spike complete. Alerts should be in RESOLVED state within 2 minutes."
```

**File: `scripts/chaos/db_killer.sh`**

```bash
#!/bin/bash
# Stop MySQL container for 60 seconds
# This should trigger DatabaseConnectionFailed alert

echo "Stopping MySQL container..."
docker stop mysql-db

echo "MySQL stopped. Watching for alert..."
echo "Flask /health will return 503."

sleep 60

echo "Restarting MySQL..."
docker start mysql-db

echo "Waiting for MySQL to be ready..."
until docker exec mysql-db mysqladmin ping -h localhost -u appuser -p"${DB_PASSWORD}" --silent 2>/dev/null; do
    echo "  MySQL not ready yet..."
    sleep 3
done

echo "MySQL is back online. Alert should resolve shortly."
```

**File: `scripts/chaos/cleanup.sh`**

```bash
#!/bin/bash
# Emergency cleanup — kill any stress processes and restart all containers
pkill stress-ng 2>/dev/null || true
docker compose down
docker compose up -d
echo "All containers restarted."
```

---

## 10. Phase 6 — AI DevOps Agent

### 10.1 Agent Overview

The AI agent is a containerised Python microservice with three responsibilities:

1. **Webhook receiver** — listens for POST requests from Alertmanager
2. **Context gatherer** — pulls logs and metrics to form a complete picture of what is happening
3. **LLM interface** — formats the context into a prompt, queries Gemini, and stores the response

### 10.2 FastAPI Webhook Receiver

**File: `ai-agent/requirements.txt`**

```
fastapi==0.111.0
uvicorn[standard]==0.30.1
pydantic==2.7.3
httpx==0.27.0
google-generativeai==0.7.2
streamlit==1.36.0
python-dateutil==2.9.0
```

**File: `ai-agent/main.py`**

```python
from fastapi import FastAPI, BackgroundTasks
from pydantic import BaseModel
from typing import List, Dict, Any, Optional
from datetime import datetime
import uvicorn
import json
import logging

from context_gatherer import gather_context
from llm_client import query_gemini
from prompt_templates import build_sre_prompt

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI(
    title="AI DevOps Agent",
    description="Webhook receiver that analyses alerts using LLMs",
    version="1.0.0"
)

# In-memory incident store (for the demo)
# In production you would use a database
incidents: List[Dict[str, Any]] = []

# ── Pydantic models matching Alertmanager's webhook payload ────────────────

class AlertLabel(BaseModel):
    alertname: str
    severity: Optional[str] = "unknown"
    instance: Optional[str] = "unknown"
    job: Optional[str] = "unknown"

class AlertAnnotation(BaseModel):
    summary: Optional[str] = ""
    description: Optional[str] = ""

class Alert(BaseModel):
    status: str            # "firing" or "resolved"
    labels: Dict[str, str]
    annotations: Dict[str, str]
    startsAt: str

class AlertmanagerPayload(BaseModel):
    receiver: str
    status: str            # "firing" or "resolved"
    alerts: List[Alert]
    commonLabels: Dict[str, str]
    commonAnnotations: Dict[str, str]

# ── Endpoints ──────────────────────────────────────────────────────────────

@app.post("/webhook")
async def receive_alert(
    payload: AlertmanagerPayload,
    background_tasks: BackgroundTasks
):
    """
    Receives Alertmanager webhook payload.
    Immediately returns 200 so Alertmanager doesn't retry,
    then processes the alert asynchronously in the background.
    """
    logger.info(f"Webhook received: {payload.status} — {len(payload.alerts)} alert(s)")

    # Only analyse firing alerts (not resolved ones)
    firing_alerts = [a for a in payload.alerts if a.status == "firing"]

    if firing_alerts:
        # Process asynchronously so the response is immediate
        background_tasks.add_task(analyse_alerts, payload, firing_alerts)

    return {"status": "accepted", "alerts_received": len(payload.alerts)}


@app.get("/incidents")
async def list_incidents(limit: int = 20):
    """Returns the most recent incidents and their AI analyses."""
    return {"incidents": incidents[-limit:]}


@app.get("/incidents/{incident_id}")
async def get_incident(incident_id: str):
    """Returns a single incident by ID."""
    for incident in incidents:
        if incident["id"] == incident_id:
            return incident
    return {"error": "Incident not found"}, 404


@app.get("/health")
async def health():
    return {"status": "healthy"}


# ── Background processing ──────────────────────────────────────────────────

async def analyse_alerts(payload: AlertmanagerPayload, firing_alerts: List[Alert]):
    """
    For each firing alert:
    1. Gather context (logs + metrics)
    2. Build prompt
    3. Query Gemini
    4. Store incident record
    """
    for alert in firing_alerts:
        alert_name = alert.labels.get("alertname", "UnknownAlert")
        logger.info(f"Analysing alert: {alert_name}")

        incident_id = f"{alert_name}-{datetime.utcnow().strftime('%Y%m%d-%H%M%S')}"

        # Create incident record
        incident = {
            "id":          incident_id,
            "alert_name":  alert_name,
            "severity":    alert.labels.get("severity", "unknown"),
            "description": alert.annotations.get("description", ""),
            "started_at":  alert.startsAt,
            "received_at": datetime.utcnow().isoformat(),
            "status":      "analysing",
            "context":     None,
            "ai_analysis": None,
            "error":       None
        }
        incidents.append(incident)

        try:
            # Step 1: Gather context
            logger.info(f"Gathering context for {incident_id}...")
            context = await gather_context(alert_name, alert.labels)
            incident["context"] = context
            incident["status"] = "context_gathered"

            # Step 2: Build prompt
            prompt = build_sre_prompt(alert, context)

            # Step 3: Query LLM
            logger.info(f"Querying Gemini for {incident_id}...")
            analysis = await query_gemini(prompt)
            incident["ai_analysis"] = analysis
            incident["status"] = "analysed"

            logger.info(f"Analysis complete for {incident_id}")

        except Exception as e:
            logger.error(f"Failed to analyse {incident_id}: {str(e)}")
            incident["status"] = "error"
            incident["error"] = str(e)


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### 10.3 Context Gatherer

**File: `ai-agent/context_gatherer.py`**

```python
import asyncio
import subprocess
import httpx
import os
import logging
from typing import Dict, Any

logger = logging.getLogger(__name__)

PROMETHEUS_URL  = os.environ.get("PROMETHEUS_URL", "http://prometheus:9090")
FLASK_CONTAINER = os.environ.get("FLASK_CONTAINER", "flask-app")
MYSQL_CONTAINER = os.environ.get("MYSQL_CONTAINER", "mysql-db")


async def gather_context(alert_name: str, labels: Dict[str, str]) -> Dict[str, Any]:
    """
    Gathers comprehensive context for an alert:
    - Last 100 lines of flask-app container logs
    - Last 100 lines of mysql-db container logs
    - Current CPU, memory, error rate from Prometheus
    """
    logger.info(f"Starting context gathering for {alert_name}")

    # Run all context gathering concurrently
    flask_logs_task   = asyncio.create_task(get_container_logs(FLASK_CONTAINER, 100))
    mysql_logs_task   = asyncio.create_task(get_container_logs(MYSQL_CONTAINER, 50))
    metrics_task      = asyncio.create_task(get_current_metrics())

    flask_logs, mysql_logs, metrics = await asyncio.gather(
        flask_logs_task,
        mysql_logs_task,
        metrics_task,
        return_exceptions=True  # Don't fail if one source is unavailable
    )

    return {
        "alert_name":  alert_name,
        "labels":      labels,
        "flask_logs":  flask_logs if not isinstance(flask_logs, Exception) else f"Error: {flask_logs}",
        "mysql_logs":  mysql_logs if not isinstance(mysql_logs, Exception) else f"Error: {mysql_logs}",
        "metrics":     metrics    if not isinstance(metrics, Exception)    else {},
    }


async def get_container_logs(container_name: str, lines: int) -> str:
    """Gets the last N lines of logs from a Docker container."""
    try:
        result = await asyncio.create_subprocess_exec(
            "docker", "logs", "--tail", str(lines), "--timestamps", container_name,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.STDOUT  # Docker logs go to stderr by default
        )
        stdout, _ = await asyncio.wait_for(result.communicate(), timeout=15.0)
        logs = stdout.decode("utf-8", errors="replace")
        logger.info(f"Got {len(logs.splitlines())} log lines from {container_name}")
        return logs or "(no log output)"
    except asyncio.TimeoutError:
        return f"(timeout getting logs from {container_name})"
    except Exception as e:
        return f"(error getting logs from {container_name}: {e})"


async def get_current_metrics() -> Dict[str, Any]:
    """Queries Prometheus for current key metrics."""
    queries = {
        "cpu_percent":    '100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)',
        "memory_percent": "(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100",
        "disk_percent":   '100 - ((node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100)',
        "rps":            "rate(flask_http_request_duration_seconds_count[5m])",
        "error_rate_pct": "(rate(flask_http_request_duration_seconds_count{status=~'5..'}[5m]) / rate(flask_http_request_duration_seconds_count[5m])) * 100",
        "latency_p95":    "histogram_quantile(0.95, rate(flask_http_request_duration_seconds_bucket[5m]))",
    }

    metrics = {}
    async with httpx.AsyncClient(timeout=10.0) as client:
        for metric_name, query in queries.items():
            try:
                response = await client.get(
                    f"{PROMETHEUS_URL}/api/v1/query",
                    params={"query": query}
                )
                data = response.json()
                if data["status"] == "success" and data["data"]["result"]:
                    value = data["data"]["result"][0]["value"][1]
                    metrics[metric_name] = round(float(value), 2)
                else:
                    metrics[metric_name] = "no data"
            except Exception as e:
                metrics[metric_name] = f"error: {e}"

    return metrics
```

### 10.4 Prompt Engineering

**File: `ai-agent/prompt_templates.py`**

```python
from typing import Dict, Any

SYSTEM_PROMPT = """You are a Senior Site Reliability Engineer (SRE) with 10 years of experience.
You specialise in diagnosing production incidents in containerised applications running on cloud infrastructure.

When given alert information, container logs, and system metrics, you:
1. Identify the ROOT CAUSE (not just symptoms)
2. Provide EXACTLY 3 actionable remediation steps with specific commands
3. Rate your CONFIDENCE LEVEL (High / Medium / Low) based on the evidence

Format your response as follows:

## Root Cause Analysis
[1-2 sentences identifying the most likely root cause]

## Evidence
- [Key piece of evidence from the logs or metrics]
- [Key piece of evidence from the logs or metrics]

## Remediation Steps

**Step 1: [Action Title]**
```
[exact command or action to take]
```
[Brief explanation of why this helps]

**Step 2: [Action Title]**
```
[exact command or action]
```
[Brief explanation]

**Step 3: [Action Title]**
```
[exact command or action]
```
[Brief explanation]

## Confidence Level
**[High / Medium / Low]** — [One sentence explaining your confidence]

## Preventive Measure
[One actionable recommendation to prevent this in future]"""


def build_sre_prompt(alert, context: Dict[str, Any]) -> str:
    """
    Builds a detailed prompt from the alert data and gathered context.
    Keeps the prompt focused — trim logs to avoid hitting token limits.
    """
    metrics = context.get("metrics", {})
    flask_logs = context.get("flask_logs", "unavailable")
    mysql_logs = context.get("mysql_logs", "unavailable")

    # Trim logs to last 50 lines to keep prompt size reasonable
    # Gemini 2.5 Flash has a 1M token context window, but shorter is cheaper
    flask_log_lines = "\n".join(flask_logs.splitlines()[-50:])
    mysql_log_lines = "\n".join(mysql_logs.splitlines()[-30:])

    prompt = f"""INCIDENT REPORT — Please analyse this production alert and provide remediation guidance.

## Alert Details
- Alert Name: {alert.labels.get('alertname', 'Unknown')}
- Severity: {alert.labels.get('severity', 'unknown')}
- Summary: {alert.annotations.get('summary', 'N/A')}
- Description: {alert.annotations.get('description', 'N/A')}
- Firing Since: {alert.startsAt}

## Current System Metrics
| Metric | Value |
|--------|-------|
| CPU Usage | {metrics.get('cpu_percent', 'N/A')}% |
| Memory Usage | {metrics.get('memory_percent', 'N/A')}% |
| Disk Usage | {metrics.get('disk_percent', 'N/A')}% |
| Requests/sec | {metrics.get('rps', 'N/A')} |
| HTTP Error Rate | {metrics.get('error_rate_pct', 'N/A')}% |
| Latency p95 | {metrics.get('latency_p95', 'N/A')}s |

## Flask Application Logs (last 50 lines)
```
{flask_log_lines}
```

## MySQL Container Logs (last 30 lines)
```
{mysql_log_lines}
```

Please provide your root cause analysis and remediation steps."""

    return prompt
```

### 10.5 Gemini LLM Client

**File: `ai-agent/llm_client.py`**

```python
import google.generativeai as genai
import os
import logging
import asyncio
from prompt_templates import SYSTEM_PROMPT

logger = logging.getLogger(__name__)

# Configure the Gemini client with your API key
GEMINI_API_KEY = os.environ.get("GEMINI_API_KEY")

if GEMINI_API_KEY:
    genai.configure(api_key=GEMINI_API_KEY)
    model = genai.GenerativeModel(
        model_name="gemini-2.5-flash",
        system_instruction=SYSTEM_PROMPT,
        generation_config=genai.GenerationConfig(
            temperature=0.3,       # Lower = more factual, less creative
            max_output_tokens=1500,
            top_p=0.8,
        )
    )
    logger.info("Gemini client initialised with model: gemini-2.5-flash")
else:
    model = None
    logger.warning("GEMINI_API_KEY not set — LLM queries will fail")


async def query_gemini(prompt: str) -> str:
    """
    Sends the prompt to Gemini and returns the analysis text.
    Runs the blocking SDK call in a thread pool to avoid blocking the event loop.
    """
    if not model:
        return "Error: GEMINI_API_KEY environment variable is not set."

    try:
        # genai SDK is synchronous — wrap in executor for async compatibility
        loop = asyncio.get_event_loop()
        response = await loop.run_in_executor(
            None,                          # Default thread pool
            lambda: model.generate_content(prompt)
        )

        analysis = response.text
        logger.info(f"Gemini response received ({len(analysis)} chars)")
        return analysis

    except Exception as e:
        logger.error(f"Gemini API error: {e}")
        return f"LLM query failed: {str(e)}\n\nPlease check logs manually and refer to the alert description."
```

### 10.6 Streamlit Incident Dashboard

**File: `ai-agent/ui/app.py`**

```python
import streamlit as st
import httpx
import time
from datetime import datetime

st.set_page_config(
    page_title="AI DevOps Incident Dashboard",
    page_icon="🤖",
    layout="wide"
)

AGENT_URL = "http://localhost:8000"

st.title("🤖 AI DevOps Incident Dashboard")
st.caption("Automated incident analysis powered by Google Gemini")

# Auto-refresh every 15 seconds
st.markdown(
    '<meta http-equiv="refresh" content="15">',
    unsafe_allow_html=True
)

# ── Fetch incidents from the AI agent API ──────────────────────────────────
try:
    response = httpx.get(f"{AGENT_URL}/incidents?limit=10", timeout=5.0)
    data = response.json()
    incidents = data.get("incidents", [])
except Exception as e:
    st.error(f"Could not connect to AI agent: {e}")
    st.info("Is the AI agent container running? Check: docker ps")
    incidents = []

# ── Summary metrics ────────────────────────────────────────────────────────
if incidents:
    col1, col2, col3, col4 = st.columns(4)
    total     = len(incidents)
    analysed  = sum(1 for i in incidents if i["status"] == "analysed")
    errors    = sum(1 for i in incidents if i["status"] == "error")
    critical  = sum(1 for i in incidents if i.get("severity") == "critical")

    col1.metric("Total Incidents",    total)
    col2.metric("Analysed by AI",     analysed)
    col3.metric("Critical",           critical)
    col4.metric("Analysis Errors",    errors)

    st.divider()

# ── Incident list ──────────────────────────────────────────────────────────
if not incidents:
    st.info("No incidents recorded yet. Trigger a load test or chaos script to generate alerts.")
else:
    for incident in reversed(incidents):  # Show newest first
        severity    = incident.get("severity", "unknown")
        status      = incident.get("status", "unknown")
        alert_name  = incident.get("alert_name", "Unknown Alert")
        received_at = incident.get("received_at", "")

        # Colour the expander header based on severity
        icon = {"critical": "🔴", "warning": "🟡", "unknown": "⚪"}.get(severity, "⚪")
        status_icon = {"analysed": "✅", "analysing": "⏳", "error": "❌"}.get(status, "❓")

        with st.expander(f"{icon} {alert_name}  {status_icon}  —  {received_at[:19]}"):
            col1, col2 = st.columns([1, 2])

            with col1:
                st.markdown(f"**Alert:** `{alert_name}`")
                st.markdown(f"**Severity:** `{severity}`")
                st.markdown(f"**Status:** `{status}`")
                st.markdown(f"**Description:**")
                st.write(incident.get("description", "N/A"))

                if incident.get("context") and incident["context"].get("metrics"):
                    st.markdown("**Metrics at time of alert:**")
                    metrics = incident["context"]["metrics"]
                    for k, v in metrics.items():
                        st.write(f"- {k}: `{v}`")

            with col2:
                if incident.get("ai_analysis"):
                    st.markdown("### 🤖 AI Analysis")
                    st.markdown(incident["ai_analysis"])
                elif status == "analysing":
                    st.info("⏳ Gemini is analysing this incident...")
                elif status == "error":
                    st.error(f"Analysis failed: {incident.get('error', 'Unknown error')}")

        # Provide quick action buttons (human-in-the-loop validation)
        if incident.get("ai_analysis"):
            c1, c2, c3 = st.columns(3)
            c1.button("✅ Fix Applied",      key=f"fix_{incident['id']}")
            c2.button("❌ Analysis Wrong",   key=f"wrong_{incident['id']}")
            c3.button("📋 Copy Commands",    key=f"copy_{incident['id']}")
```

### 10.7 AI Agent Dockerfile

**File: `ai-agent/Dockerfile`**

```dockerfile
FROM python:3.11-slim

RUN groupadd -r agent && useradd -r -g agent agent

WORKDIR /app

# Install Docker CLI so the agent can run 'docker logs'
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    gnupg \
    && curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg \
    && echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" \
       > /etc/apt/sources.list.d/docker.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends docker-ce-cli \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Start both FastAPI (port 8000) and Streamlit (port 8501)
# using a simple startup script
COPY start.sh /start.sh
RUN chmod +x /start.sh

EXPOSE 8000 8501

CMD ["/start.sh"]
```

**File: `ai-agent/start.sh`**

```bash
#!/bin/bash
# Start both FastAPI and Streamlit concurrently
uvicorn main:app --host 0.0.0.0 --port 8000 &
streamlit run ui/app.py --server.port 8501 --server.address 0.0.0.0 --server.headless true &
wait
```

---

## 11. Security Considerations

### 11.1 Secrets Management

Never commit secrets to Git. The `.gitignore` must include:

```
.env
terraform.tfvars
*.pem
*.key
*_rsa
*_ed25519
```

All secrets are stored in GitHub Secrets and injected as environment variables at runtime. The `.env` file on the VM is written by the CI pipeline from GitHub Secrets during each deploy and is never stored in the repository.

### 11.2 Network Security

The NSG restricts access as follows:
- SSH (port 22): restricted to your IP only
- Flask app (port 5000): open (it is the application)
- Grafana, Prometheus, Alertmanager, AI Agent: restricted to your IP only
- MySQL (port 3306): never exposed outside Docker — internal only

### 11.3 VM Security

- Password authentication is disabled on the VM
- SSH uses an ED25519 key (more secure than RSA)
- The GitHub Actions runner runs as `azureuser`, not root
- Docker containers run as non-root users (where possible)
- The AI agent mounts `/var/run/docker.sock` — this gives it root-equivalent access to Docker; in a production system you would restrict this with Docker socket proxy

---

## 12. Cost Breakdown

### 12.1 Monthly Azure Costs

| Resource | SKU | Estimated Cost |
|---|---|---|
| Ubuntu VM | Standard_B2s (2 vCPU / 4GB) | ~$17–22 USD/month |
| Public IP (Static) | Standard | ~$3.65 USD/month |
| Storage (OS disk 30GB) | Standard LRS | ~$1.20 USD/month |
| Terraform state storage | LRS, < 1GB | ~$0.02 USD/month |
| **Total** | | **~$22–27 USD/month** |

Azure free account credits ($200) cover approximately 8–9 months of this setup.

### 12.2 LLM Costs

| Provider | Model | Cost | Notes |
|---|---|---|---|
| Google Gemini | 2.5 Flash | $0.00 | 1,500 free requests/day |
| OpenAI | GPT-4o mini | ~$0.001/alert | Fallback — $5 credit lasts months |

For a personal development project, total LLM spend is expected to be under $1 for the entire project.

---

## 13. Troubleshooting Reference

### 13.1 Common Issues

**Docker container fails to start:**
```bash
# View logs for a specific container
docker compose logs flask-app --tail 100

# Check container exit code and status
docker inspect flask-app | jq '.[0].State'

# Check if a port is already in use
sudo ss -tlnp | grep :5000
```

**MySQL keeps restarting:**
```bash
# Almost always an incorrect password or init script error
docker compose logs mysql-db --tail 50

# Connect and check manually
docker exec -it mysql-db mysql -u root -p
```

**Terraform apply fails with auth error:**
```bash
# Verify environment variables are set
echo $ARM_CLIENT_ID
echo $ARM_TENANT_ID
echo $ARM_SUBSCRIPTION_ID

# Re-authenticate with Azure CLI
az login
az account set --subscription "<subscription-id>"
```

**GitHub Actions runner shows offline:**
```bash
# SSH to VM and check runner service
sudo /home/azureuser/actions-runner/svc.sh status

# Restart runner
sudo /home/azureuser/actions-runner/svc.sh stop
sudo /home/azureuser/actions-runner/svc.sh start
```

**Prometheus not receiving metrics from Flask:**
```bash
# Test metrics endpoint directly on the VM
curl http://localhost:5000/metrics | head -20

# Check Prometheus targets page
# Open in browser: http://<vm-ip>:9090/targets
# All targets should show state: UP
```

**Alertmanager not sending to AI agent:**
```bash
# Check Alertmanager UI for active alerts
# Open: http://<vm-ip>:9093

# Check AI agent logs for incoming webhooks
docker compose logs ai-agent --tail 50

# Test webhook manually
curl -X POST http://localhost:8000/webhook \
  -H "Content-Type: application/json" \
  -d '{"receiver":"test","status":"firing","alerts":[{"status":"firing","labels":{"alertname":"TestAlert","severity":"warning"},"annotations":{"summary":"Test","description":"Manual test"},"startsAt":"2024-01-01T00:00:00Z"}],"commonLabels":{},"commonAnnotations":{}}'
```

**Gemini API returns 429 (rate limit):**
```bash
# You have hit the 1,500 request/day free tier limit
# Wait until midnight Pacific Time for reset, or
# Add a $5 OpenAI credit as fallback:
# In llm_client.py, add: if gemini fails → try openai
```

### 13.2 Useful Commands Reference

```bash
# ── Docker ───────────────────────────────────────────────────────
docker compose ps                          # Status of all containers
docker compose up -d                       # Start all containers
docker compose down                        # Stop all containers
docker compose restart flask-app           # Restart one container
docker compose logs -f flask-app           # Follow logs in real-time
docker stats                               # Live resource usage

# ── Prometheus ───────────────────────────────────────────────────
# Query current CPU in terminal:
curl -s "http://localhost:9090/api/v1/query?query=100-(avg(rate(node_cpu_seconds_total{mode='idle'}[5m]))*100)" | jq .

# Reload Prometheus config without restart:
curl -X POST http://localhost:9090/-/reload

# ── Terraform ────────────────────────────────────────────────────
terraform show                             # Current state
terraform output                           # Show outputs
terraform plan -destroy                    # Preview full teardown
terraform destroy                          # Tear down everything

# ── System ───────────────────────────────────────────────────────
htop                                       # Interactive process viewer
df -h                                      # Disk usage
free -h                                    # Memory usage
journalctl -u docker --since "1 hour ago" # Docker daemon logs
```

---

*End of Documentation — Version 1.0*
