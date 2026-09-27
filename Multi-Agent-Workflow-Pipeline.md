# 🧠 6-Stage Connected AI Pipeline

BrandForge replaces single-prompt text generation with a sequentially enriched **6-stage multi-agent pipeline**. Output from each stage becomes rigid context for all subsequent stages.

---

## 🔄 State Cascade Flow

```mermaid
flowchart TD
    Raw["Raw Idea Input\n(e.g., 'App helping students find hackathon teammates')"]
    
    subgraph S1["Stage 01: Discover (Idea Intelligence)"]
        A1["Discover Agent"]
        O1["ICP Persona, Pain Pillars, JTBD Matrix"]
    end

    subgraph S2["Stage 02: Position (Category Architecture)"]
        A2["Positioning Architect"]
        O2["Category Anchor, 1-Sentence Value Prop, Moat Wedge"]
    end

    subgraph S3["Stage 03: Shape (Identity & Naming)"]
        A3["Persona & Naming Engine"]
        O3["Archetype, 4-Vector Tone, 4 Naming Territories"]
    end

    subgraph S4["Stage 04: Visualize (Design Tokens)"]
        A4["Design Token Director"]
        O4["5-Tone Palette, Typography Pairing, CSS Variables"]
    end

    subgraph S5["Stage 05: Challenge (Debate & Stress-Test)"]
        A5["5-Agent Battle Arena"]
        O5["Survability Score, Blindspot Critique, Winning Direction"]
    end

    subgraph S6["Stage 06: Deliver (Guardian & Launch Kit)"]
        A6["Brand Guardian & Launch Strategist"]
        O6["Copy Guardrails, Social Threads, Exportable Brand Book"]
    end

    Raw --> A1 --> O1
    O1 ==> A2 --> O2
    O2 ==> A3 --> O3
    O3 ==> A4 --> O4
    O4 ==> A5 --> O5
    O5 ==> A6 --> O6
```

---

## 📑 Detailed Stage Specifications

### Stage 01: Discover (Idea Intelligence)
- **Role:** *Senior Market Research Strategist*
- **Inputs:** Founder raw concept, category hunch, target market.
- **Agent Action:** Deconstructs the core pain into 3 distinct micro-segments (Primary ICP, Secondary, Tertiary), maps 3 acute friction points, and formulates Jobs-to-be-Done (JTBD).
- **Structured Schema:**
  ```json
  {
    "primaryAudience": { "title": "string", "urgency": "High", "willingnessToAdopt": 92 },
    "secondaryAudience": { "title": "string" },
    "coreProblem": "string",
    "frictionPillars": ["string", "string", "string"],
    "jtbdStatement": "string"
  }
  ```

### Stage 02: Position (Category Architecture)
- **Role:** *Category Creation Specialist*
- **Inputs:** Stage 01 ICP, problem diagnosis.
- **Agent Action:** Carves out a non-crowded category anchor, writes a defensible value proposition without vague adjectives, and maps out a 2D competitive moat matrix.
- **Output:** One-sentence positioning statement, category definition, 3 brand pillars.

### Stage 03: Shape (Identity & Naming)
- **Role:** *Brand Strategist & Phonetic Linguist*
- **Inputs:** Stage 02 category, target audience psychology.
- **Agent Action:** Selects primary Jungian archetype (e.g. *The Creator*), sets 4 numerical tone sliders (Formality, Energy, Warmth, Boldness: 0–100), establishes anti-traits ("What we are NOT"), and generates names across 4 territories (Descriptive, Evocative, Invented, Metaphorical).

### Stage 04: Visualize (Design Tokens)
- **Role:** *Design Systems Director*
- **Inputs:** Stage 03 tone sliders, personality archetype.
- **Agent Action:** Generates algorithmic 5-tone color palettes with HEX, HSL, and semantic tokens (Primary, Secondary, Accent, Background, Surface) verified for WCAG AA compliance ($> 4.5:1$ contrast ratio). Establishes Google Font pairings (Display, Body, Code).

### Stage 05: Challenge (Brand Battle Arena & Critic)
- **Role:** *Adversarial Debate Council (5 Agents)*
- **Inputs:** Entire brand identity package up to Stage 04.
- **Agent Action:** Simulates 5 distinct stakeholder perspectives debating survivability, attacking clichés, and identifying failure modes.

### Stage 06: Deliver (Brand Guardian & Launch Kit)
- **Role:** *Brand Guardian & Turnkey Launch Lead*
- **Inputs:** Validated identity from Battle Arena.
- **Agent Action:** Provides real-time copy auditing for tone compliance, flags cliché vectors, and generates a ready-to-publish launch kit (5-part X/Twitter thread, LinkedIn launch statement, Product Hunt pitch, press release).
