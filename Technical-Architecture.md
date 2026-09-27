# 🏛️ Technical Architecture & System Design

BrandForge.ai is architected with a decoupled full-stack model separating the real-time client experience, AI agent orchestration, and quantitative machine learning inference.

---

## 💻 1. Frontend Client Architecture (Next.js 14 App Router)

- **Framework:** Next.js 14 (`app/` router directory)
- **Runtime:** React 18, TypeScript 5.0, Tailwind CSS 3
- **State Management:** Reactive component hierarchy with local persistence fallback and automatic cross-stage state cascading.
- **Audio Synthesis (`src/lib/sound-engine.ts`):** 
  - Zero-dependency browser-native **Web Audio API** engine.
  - Synthesizes procedural UI soundscapes without bulky audio files:
    - *Ambient Drones:* Exponential ramp oscillator filters ($f = 110\text{ Hz}$).
    - *Tactile Navigation:* Triangle-wave bandpass clicks ($f = 880\text{ Hz}$).
    - *Harmonic Success Chord:* Polyphonic arpeggio in C Major 7th ($261.63\text{ Hz}, 329.63\text{ Hz}, 392.00\text{ Hz}, 493.88\text{ Hz}$).
    - *Critic Alert:* Minor-second dissonant chord ($440\text{ Hz}, 466.16\text{ Hz}$).
- **Interactive Constellation Canvas (`src/components/WelcomeLoading.tsx`):**
  - High-performance HTML5 Canvas 2D particle simulation running at 60 FPS.
  - Dynamic gravitational attraction toward user pointer coordinates.
  - Inter-particle distance vector calculations with alpha-gradient Euclidean lines ($d < 110\text{px}$).

---

## 🐍 2. Backend & Quantitative Intelligence (Python FastAPI)

- **Server:** FastAPI running on Uvicorn asynchronous event loops (`backend/main.py`).
- **Validation:** Pydantic v2 strict data schemas for all request/response models.
- **CORS:** Cross-Origin Resource Sharing enabled for local and cloud environments.
- **Machine Learning Layer:**
  - **Scikit-Learn Random Forest Regressor (`backend/ml/rf_evaluator.py`):**
    - $n_{\text{estimators}} = 100$, $\text{max\_depth} = 6$.
    - Evaluates 8 distinct brand vectors ($X \in \mathbb{R}^8$) trained on calibrated brand evaluation feature spaces.
  - **Deep Learning Normalized Token Projection (`backend/ml/dl_embeddings.py`):**
    - Synthesizes normalized dense vectors $\vec{v} \in \mathbb{R}^{128}$ using multi-ngram frequency transforms.
    - Evaluates cosine similarities across 6 Jungian brand archetypes.
    - Trope distance alert triggered if $\cos(\vec{v}_{\text{copy}}, \vec{v}_{\text{cliché}}) > 0.82$.

---

## 🗄️ 3. Relational Database Schema (13 SQL Tables)

The backend provides complete SQL persistence (`backend/database/schema.sql`) supporting both SQLite (`brandforge.db`) and PostgreSQL:

```mermaid
erDiagram
    PROJECTS ||--o{ STAGE_AUDITS : logs
    PROJECTS ||--o{ BRAND_SCORES : evaluates
    PROJECTS ||--o{ BRAND_BATTLES : debates
    PROJECTS ||--o{ GUARDIAN_AUDITS : verifies
    PROJECTS ||--o{ EXPORTS : delivers

    PROJECTS {
        uuid id PK
        string name
        string tagline
        string status
        timestamp created_at
    }

    STAGE_AUDITS {
        uuid id PK
        uuid project_id FK
        int stage_number
        jsonb stage_data
        timestamp updated_at
    }

    BRAND_SCORES {
        uuid id PK
        uuid project_id FK
        float overall_health
        float consistency_score
        float uniqueness_score
        float audience_fit
        jsonb feature_importances
    }

    BRAND_BATTLES {
        uuid id PK
        uuid project_id FK
        jsonb candidate_directions
        string winner_direction
        float consensus_confidence
    }

    GUARDIAN_AUDITS {
        uuid id PK
        uuid project_id FK
        text draft_copy
        string verdict
        float compliance_score
        text approved_rewrite
    }

    EXPORTS {
        uuid id PK
        uuid project_id FK
        string format
        text payload
        timestamp exported_at
    }
```

### Table Inventory
1. `users` (Authentication & identity)
2. `organizations` (Team workspaces)
3. `projects` (Brand identities & metadata)
4. `stage1_discover` (Audience ICP, problem pillars, JTBDs)
5. `stage2_position` (Value proposition, category framing, 2D moat)
6. `stage3_personality` (Jungian archetypes, tone sliders, anti-traits)
7. `stage3_names` (Name candidates, cadence scores, domain safety)
8. `stage4_visuals` (Color tokens, font hierarchy, SVG mark parameters)
9. `stage5_critic` (Cliché diagnostics, side-by-side claim diffs)
10. `stage5_battle` (Multi-agent debate rounds and consensus verdicts)
11. `stage6_guardian` (Draft copy audits and approved AI rewrites)
12. `stage6_launchkit` (Multi-channel social threads, PR releases)
13. `brand_scores` (Scikit-Learn Random Forest and DL evaluation metrics)
