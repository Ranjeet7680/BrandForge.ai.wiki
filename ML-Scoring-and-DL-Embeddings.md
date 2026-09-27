# 🔬 Machine Learning & Deep Learning Scoring Engine

BrandForge.ai implements a dual quantitative evaluation engine running directly inside the Python FastAPI backend (`backend/ml/`):
1. **Scikit-Learn Random Forest Regressor** (8 feature vectors)
2. **Deep Learning Dense Semantic Projection** ($\mathbb{R}^{128}$ vector space)

---

## 🌲 1. Scikit-Learn Random Forest Regressor (`rf_evaluator.py`)

Classical machine learning provides stable, reproducible, and explainable scoring without LLM hallucinations.

```mermaid
flowchart LR
    subgraph Inputs["8 Extracted Features (X in R^8)"]
        F1["f1: name_uniqueness"]
        F2["f2: name_memorability"]
        F3["f3: audience_fit"]
        F4["f4: positioning_clarity"]
        F5["f5: brand_consistency"]
        F6["f6: tone_alignment"]
        F7["f7: visual_alignment"]
        F8["f8: genericity_penalty"]
    end

    subgraph RF["RandomForestRegressor"]
        T1["Decision Tree 1"]
        T2["Decision Tree 2"]
        T3["..."]
        T100["Decision Tree 100"]
    end

    subgraph Output["Output Metric"]
    Score["Calibrated Brand Health Score: 0.0 - 100.0%"]
    Gini["Gini Feature Importance Rankings"]
    end

    Inputs --> RF
    RF --> T1 & T2 & T3 & T100
    T1 & T2 & T3 & T100 --> Score
    RF --> Gini
```

### Model Hyperparameters
- **Estimators ($n$):** 100 decision trees
- **Max Depth:** 6 levels (preventing overfitting on sparse traits)
- **Random State:** 42 (guaranteeing deterministic inference)
- **Feature Weights (Gini Importances):**
  - Audience Fit ($f_3$): **22%**
  - Brand Consistency ($f_5$): **18%**
  - Name Uniqueness ($f_1$): **18%**
  - Positioning Clarity ($f_4$): **16%**
  - Name Memorability ($f_2$): **14%**
  - Tone & Visual Alignment ($f_6 + f_7$): **20%**
  - Genericity Penalty ($f_8$): **-25% steep discount**

---

## 🧠 2. Dense Semantic Vector Projection ($\mathbb{R}^{128}$) (`dl_embeddings.py`)

To evaluate semantic similarity against psychological archetypes and known marketing clichés, BrandForge maps brand texts into normalized 128-dimensional dense vector space:

$$\vec{v} \in \mathbb{R}^{128}, \quad \|\vec{v}\|_2 = 1.0$$

### Cosine Similarity Matrix:
$$\cos(\theta) = \frac{\vec{u} \cdot \vec{v}}{\|\vec{u}\|_2 \|\vec{v}\|_2}$$

### Jungian Archetype Vector Bank:
- **The Creator:** `[pioneering, craft, visionary, design, durable, innovation, expressive, builder]`
- **The Hero:** `[courageous, triumph, relentless, performance, breakthrough, overcoming, challenge]`
- **The Sage:** `[wisdom, analytical, clarity, truth, intelligence, surgical, research, certainty]`
- **The Outlaw:** `[rebellious, disruptive, audacious, unapologetic, radical, anti-corporate]`
- **The Magician:** `[transformative, miraculous, effortless, seamless, enchanting, catalyst]`
- **The Caregiver:** `[empathetic, nurturing, safe, reassuring, supportive, dependable, protector]`

### Trope & Cliché Collision Detection:
BrandForge compares candidate slogans and draft copy against a corpus of overused tech clichés:
- *"all in one platform for modern teams"*
- *"revolutionizing the future of workflow synergy"*
- *"uber for student tasks"*
- *"next-gen holistic ecosystem solution"*

> **Alert Threshold:** When $\cos(\vec{v}_{\text{draft}}, \vec{v}_{\text{cliché}}) > 0.82$, Brand Guardian flags an immediate **NEEDS REVISION** warning and generates a punchy rewrite.
