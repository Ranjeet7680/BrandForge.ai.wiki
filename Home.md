# ⚡ BrandForge.ai — Official Project Wiki
### *Multi-Agent Brand Intelligence & Strategy Engine*

Welcome to the comprehensive technical documentation and submission dossier for **BrandForge.ai**, built for the **Inkloom AI Challenge 2026**.

---

## 🧭 Wiki Table of Contents

| Documentation Page | Description |
| :--- | :--- |
| **[[Home]]** | Project dossier, executive summary, and submission answers. |
| **[[Technical-Architecture]]** | Next.js 14 App Router, FastAPI backend, Web Audio engine, 13-table SQL schema. |
| **[[Multi-Agent-Workflow-Pipeline]]** | 6 connected AI stages, prompt contracts, state cascade, and structured JSON schemas. |
| **[[Brand-Battle-Arena]]** | 5-agent adversarial consensus loop (Strategist, Creative, Persona, Critic, Guardian). |
| **[[ML-Scoring-and-DL-Embeddings]]** | Scikit-Learn Random Forest (8 vectors), R^128 semantic embeddings, Archetype affinities. |
| **[[Brand-Guardian-Compliance]]** | Real-time copy auditing, cliché detection, and brand voice guardrail enforcement. |
| **[[API-Reference-and-Deployment]]** | REST API endpoints, Pydantic schemas, local quickstart, and Vercel/Render deployment. |

---

## 🎯 Executive Summary & One-Line Problem

> **"Founders waste weeks trying to build cohesive brand identities using fragmented tools or generic ChatGPT prompts that output cliché, unvalidated marketing fluff."**

### The Core Solution
**BrandForge.ai** is an autonomous multi-agent brand intelligence engine that guides founders across **6 connected AI stages** (Discover → Position → Shape → Visualize → Challenge → Deliver). Rather than echoing single prompt responses, BrandForge submits candidates to a **5-agent adversarial debate in the Brand Battle Arena**, evaluates candidate health through a **dual-engine scoring system (Scikit-Learn Random Forest + Deep Learning semantic embeddings)**, and actively protects voice integrity with a live **Brand Guardian** copy auditor.

---

## 🏛️ System High-Level Blueprint

```mermaid
flowchart TD
    subgraph Client["🖥️ Frontend Client (Next.js 14 App Router)"]
        UI["Glassmorphism UI (Tailwind CSS)"]
        Canvas["HTML5 Constellation Particle Canvas"]
        Audio["Web Audio API Procedural Synthesizers"]
        Auth["Auth & 6-Digit OTP Verification"]
        Palette["Ctrl+K Command Palette"]
    end

    subgraph API["⚡ API Gateway"]
        FastAPI["Python FastAPI Backend (Port 8000)"]
    end

    subgraph Council["🧠 Multi-Agent Engine"]
        A1["Discover Agent"]
        A2["Positioning Agent"]
        A3["Personality Engine"]
        A4["Visual Identity Generator"]
        A5["Brand Battle Arena (5 Agents)"]
        A6["Brand Guardian Auditor"]
    end

    subgraph ML["🔬 Quantitative Scoring Engine"]
        RF["Scikit-Learn Random Forest (100 Trees)"]
        DL["Dense Semantic Embeddings (R^128)"]
        Arch["Jungian Archetype Affinity Matrix"]
        Cliche["Trope Collision Distance Filter"]
    end

    subgraph DB["💾 Persistence"]
        SQL[(SQLite / PostgreSQL 13 Tables)]
    end

    UI --> FastAPI
    FastAPI --> Council
    FastAPI --> ML
    FastAPI --> DB
    ML --> RF
    ML --> DL
    DL --> Arch
    DL --> Cliche
```

---

## 🏆 Key Submission Highlights for Judges

1. **Not a Wrapper:** Features a custom Python FastAPI backend running Scikit-Learn Random Forest models and Deep Learning token projections alongside multi-agent LLM reasoning.
2. **True State Cascade:** Stage 1 outputs directly inform Stage 2 category framing, which binds Stage 3 tone sliders, generating Stage 4 visual tokens, evaluated by Stage 5 Battle Arena, and enforced by Stage 6 Brand Guardian.
3. **Calibrated Machine Learning:** Generates quantitative 0–100% brand health indices with Gini feature importances across 8 distinct brand dimensions.
4. **Interactive Experience:** HTML5 particle canvas loading screen, procedural Web Audio effects, perspective 3D device canvas, and live copy audit playground.
