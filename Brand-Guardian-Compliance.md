# 🛡️ Brand Guardian: Real-Time Copy Compliance

Once a brand is forged, marketing teams inevitably dilute the voice through drift, corporate buzzwords, and vague claims. **Brand Guardian** acts as an automated brand compliance auditor.

---

## 🔍 How Brand Guardian Works

```mermaid
flowchart TD
    Draft["Draft Marketing Asset\n(Social Post, Ad Headline, Landing Hero, Outreach Email)"]
    
    subgraph Engine["Brand Guardian NLP Pipeline"]
        CheckTrope["1. Trope & Buzzword Filter\n(Scans for 'synergy', 'all-in-one', 'revolutionary')"]
        CheckTone["2. Tone Slider Adherence\n(Formality, Energy, Warmth, Boldness)"]
        CheckAnti["3. Anti-Trait Collision\n(Checks against approved 'What we NEVER say' rules)"]
        CheckEmbedding["4. Cliché Vector Distance\n(dl_engine.detect_cliche_collision)"]
    end

    subgraph Decision["Diagnostic Engine"]
        Verdict{"Pass or Needs Revision?"}
        Pass["Status: PASS\n(Score: 90-100%)\nApproved for official publication"]
        Fail["Status: NEEDS REVISION\n(Score: < 70%)\nFlags specific guardrail violations\nOutputs approved AI rewrite"]
    end

    Draft --> Engine
    CheckTrope --> CheckTone --> CheckAnti --> CheckEmbedding
    CheckEmbedding --> Verdict
    Verdict -->|Score >= 70%| Pass
    Verdict -->|Score < 70%| Fail
```

---

## 📝 Concrete Audit Case Study

### Input Test 1: Saturated Corporate Cliché
- **Submitted Copy:**  
  > *"Introducing our all-in-one revolutionary AI platform that disrupts team communication through synergy!"*
- **Diagnostic Verdict:** **NEEDS REVISION (Score: 42%)**
- **Violation Report:**  
  - ❌ Contains empty corporate buzzwords: `"synergy"`, `"revolutionary"`, `"all-in-one"`.
  - ❌ Violates Anti-Trait rule: *"Never speak like enterprise HR software."*
  - ❌ Fails customer specificity: Does not name who the product is actually for.
- **Approved AI Rewrite:**  
  > *"Meet HackForge — the squad infrastructure built for fast hackathon shipping. Match verified builders with complementary skills in under 90 seconds."*

---

### Input Test 2: On-Brand Value Claim
- **Submitted Copy:**  
  > *"Stop solo struggling. Build fast, ship first with HackForge squad matching."*
- **Diagnostic Verdict:** **PASS (Score: 96%)**
- **Report:**  
  - ✅ High active verb ratio (`Stop`, `Build`, `Ship`).
  - ✅ Direct alignment with *The Creator / The Hero* archetype.
  - ✅ Ready for immediate publication across X, LinkedIn, and Discord.
