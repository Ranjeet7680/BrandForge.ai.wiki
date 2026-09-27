# 📡 API Reference & Deployment Guide

This document provides full REST API endpoint specifications, payload schemas, and deployment instructions for hosting **BrandForge.ai** in production environments.

---

## 🔌 REST API Endpoints (FastAPI Backend)

Base URL: `http://127.0.0.1:8000` (or production backend URL).  
Swagger Interactive Docs: `/docs` • Redoc: `/redoc`

### 1. Health & Machine Learning Readiness
- **Route:** `GET /api/health`
- **Response:**
  ```json
  {
    "status": "healthy",
    "service": "BrandForge AI Intelligence Engine",
    "version": "2.0.0",
    "ml_models": {
      "random_forest": "Scikit-learn RandomForestRegressor(n_estimators=100)",
      "embeddings": "DenseNormalizedProjection(dim=128)"
    }
  }
  ```

### 2. Random Forest Brand Evaluation
- **Route:** `POST /api/rf-score`
- **Request Body:**
  ```json
  {
    "candidate_name": "HackForge",
    "category": "Developer Tools",
    "positioning": "Autonomous squad infrastructure for student builders",
    "personality": ["relentless", "craft", "creator", "audacious"]
  }
  ```
- **Response:**
  ```json
  {
    "candidate_name": "HackForge",
    "confidence_score": 94.8,
    "feature_breakdown": {
      "name_uniqueness": 0.88,
      "audience_fit": 0.96,
      "brand_consistency": 0.94,
      "genericity_penalty": 0.08
    }
  }
  ```

### 3. Deep Learning Semantic Embeddings & Archetypes
- **Route:** `POST /api/embeddings`
- **Request Body:**
  ```json
  {
    "idea": "An app that helps students find teammates for hackathons",
    "name": "HackForge",
    "tagline": "Build fast. Ship first.",
    "positioning": "Squad matching for high-stakes shipping",
    "visual_description": "Electric Indigo, percussive layout, sharp neo-grotesque type"
  }
  ```
- **Response:**
  ```json
  {
    "dominant_archetype": "The Creator",
    "archetype_scores": {
      "The Creator": 0.92,
      "The Hero": 0.88,
      "The Outlaw": 0.74,
      "The Sage": 0.68
    },
    "trope_collision_detected": false
  }
  ```

### 4. Brand Guardian Copy Compliance Audit
- **Route:** `POST /api/guardian-audit`
- **Request Body:**
  ```json
  {
    "asset_text": "Disrupting team communication through synergy!",
    "asset_type": "social_post",
    "brand_name": "HackForge",
    "tagline": "Build fast. Ship first.",
    "personality_traits": ["creator", "relentless", "authentic"],
    "avoided_traits": ["corporate", "bureaucratic", "buzzwords"],
    "value_proposition": "Match verified builders in under 90 seconds"
  }
  ```
- **Response:**
  ```json
  {
    "status": "NEEDS REVISION",
    "compliance_score": 42.0,
    "violations": [
      "Empty corporate buzzwords detected: 'synergy', 'disrupting'",
      "Fails builder specificity"
    ],
    "approved_rewrite": "Meet HackForge — the squad infrastructure built for fast hackathon shipping."
  }
  ```

---

## 🚀 Cloud Deployment Guide

### Deploying Frontend to Vercel
1. Link your GitHub repository to [Vercel](https://vercel.com).
2. Configure **Root Directory:** `brandforge`.
3. Framework Preset: **Next.js**.
4. Set Environment Variable:
   ```env
   NEXT_PUBLIC_API_URL=https://your-backend-service.onrender.com
   ```
5. Click **Deploy**.

### Deploying Backend to Render / Railway / Fly.io
1. Create a **Web Service** pointing to the repository.
2. Build Command:
   ```bash
   pip install -r requirements.txt
   ```
3. Start Command:
   ```bash
   uvicorn backend.main:app --host 0.0.0.0 --port $PORT
   ```
4. Set Environment Variables:
   ```env
   DATABASE_URL=sqlite:///brandforge.db # Or PostgreSQL connection string
   ```
