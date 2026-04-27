# 🌳 Daily Reflection Decision Tree

## 📌 Problem Statement
Many individuals end their day without structured reflection, leading to repeated mistakes and lack of improvement.  
This project presents a deterministic decision tree to guide daily reflection and decision-making.

---

## 🧠 Decision Tree Logic

```
START

Did any negative event happen today?
├── YES →
│   What type of issue?
│   ├── Academic → Revise topic + allocate extra study time
│   ├── Personal → Reflect + talk to someone
│   └── Health → Rest + adjust routine
│
└── NO →
    Did you achieve something meaningful?
    ├── YES → Celebrate + record success
    └── NO → Analyze inefficiency + plan better schedule

END
```

---

## ✅ Deterministic Nature
- Each condition has a fixed output  
- No randomness or ambiguity  
- Same input always produces the same result  

---

## 🤖 AI Agent (Optional)

### Pseudocode:

```python
def daily_reflection(event_happened, issue_type=None, achievement=None):

    if event_happened == "yes":
        if issue_type == "academic":
            return "Revise topic and allocate extra study time"
        elif issue_type == "personal":
            return "Reflect and talk to someone"
        elif issue_type == "health":
            return "Rest and adjust routine"

    elif event_happened == "no":
        if achievement == "yes":
            return "Celebrate and record success"
        elif achievement == "no":
            return "Analyze inefficiency and plan better"

    return "Invalid input"
```

---

## 🔐 Guardrails Against AI Hallucination
- Avoided vague responses like "it depends"
- Used strict rule-based logic
- Applied negative prompting
- Manually verified all decision branches

---

## ⚠️ Limitations
- Does not handle complex mixed scenarios  
- Requires correct user input classification  

---

## 📢 Conclusion
This system ensures structured daily reflection using deterministic logic, enabling consistent and actionable outcomes.
