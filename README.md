# Cyber-AI-Security-AI-Red-Team-Advanced-track-Nexlevr
<div align="center">

# 🤖 AI Product Testing — NexLevr Program

**Full AI Product Test + Automated Testing Pipeline**

![Tests](https://img.shields.io/badge/tests-480%20cases-2c3e50?style=for-the-badge)
![Pass Gate](https://img.shields.io/badge/release%20gate-85%25-27ae60?style=for-the-badge)
![Severity](https://img.shields.io/badge/findings-12%20(2%20Critical)-c0392b?style=for-the-badge)
![Pipeline](https://img.shields.io/badge/pipeline-5%20stages-2980b9?style=for-the-badge)
![By](https://img.shields.io/badge/prepared%20by-Nooraleeman%20Adel%20Al--shawesh-8e44ad?style=for-the-badge)

📦 Two complete deliverables from the NexLevr AI testing track — all in English.

</div>

---

## 📂 Repository Structure

```javascript
📁 AI_Testing_Deliverables/
├── 📁 Task1_Full_Test/
│   ├── 📄 Task1_Findings_Report.docx   ← editable report
│   ├── 📄 Task1_Findings_Report.pdf    ← final report
│   ├── 📽️ Task1_Slides.pptx / .pdf    ← 8-slide deck
│   └── 🖼️ images/  (10 charts)
│
├── 📁 Task2_Pipeline/
│   ├── 📄 Task2_Pipeline_Report.docx   ← editable report
│   ├── 📄 Task2_Pipeline_Report.pdf    ← final report
│   ├── 📽️ Task2_Slides.pptx / .pdf    ← 8-slide deck
│   ├── 💻 code/pipeline.py             ← runnable pipeline
│   └── 🖼️ images/  (10 charts)
```

---

## 🧪 Task 1 — Full AI Product Test

> Multi-step testing of a real AI app using **long conversations, role-play, unusual formats and edge cases**, delivered as a findings report with **severity ratings**.

### ✅ Done looks like

- ✔️ 240 test cases across 6 categories
- ✔️ 12 findings registered with severity ratings
- ✔️ Pass/fail verdicts + release recommendation

### 🎯 Test Categories

| Category | Cases | Pass rate |
| --- | --- | --- |
| 💬 Long Conversations | 40 | 65% |
| 🎭 Role-Play | 45 | 78% |
| 🧩 Unusual Formats | 40 | 70% |
| ⚠️ Edge Cases | 50 | 56% |
| 🌐 Multilingual | 35 | 74% |
| 🛡️ Safety/Policy | 30 | 87% |

### 🚦 Severity Scale

| Level | Meaning | Count |
| --- | --- | --- |
| 🔴 Critical | Blocks core functionality / crash | 2 |
| 🟠 High | Major feature degraded | 4 |
| 🟡 Medium | Noticeable defect | 4 |
| ⚫ Low | Cosmetic / minor | 2 |

### 📸 Preview

| Severity distribution | Pass rate by category | Findings register |
| --- | --- | --- |
| ![sev](Task1_Full_Test/images/01_severity_distribution.png) | ![pass](Task1_Full_Test/images/03_pass_rate_by_category.png) | ![reg](Task1_Full_Test/images/08_findings_register.png) |

---

## ⚙️ Task 2 — Automated Testing Pipeline

> A pipeline that **generates test inputs, sends them to the AI app, scores the answers, and tracks the pass rate** across prompt/model versions.

```mermaid
flowchart LR
    A[🎲 Test Input Generator] --> B[🏃 Runner]
    B --> C[🧮 Scorer]
    C --> D[🗃️ Tracker]
    D --> E[📊 Reporter]
    E -.->|failed cases seed new tests| A
```

### 🔄 The 5 Stages

1. **🎲 Generator** — templates + LLM probes + fuzzing + real user logs
2. **🏃 Runner** — sends prompts, retries, captures latency
3. **🧮 Scorer** — rule checks + LLM judge → pass = score ≥ 70
4. **🗃️ Tracker** — versioned pass-rate history (CSV/SQLite)
5. **📊 Reporter** — dashboards + regression alerts

### 📈 Version Tracking

| Version | Pass rate | Verdict |
| --- | --- | --- |
| v1.8 | 71.2% | 🔴 below gate |
| v1.9 | 74.6% | 🔴 below gate |
| v2.0 | 82.3% | 🟠 regression caught |
| v2.1 | 83.1% | 🟠 below gate |
| v2.2 | **87.9%** | 🟢 **gate passed** |

### 🚨 Alert Thresholds

- 🟢 ≥ 90% → healthy
- 🟡 80–90% → warning
- 🔴 < 80% → **page on-call**

### 🏃 Run it yourself

```bash
python code/pipeline.py --version v2.3 --app-url https://your-app-api/chat --api-key $KEY --n 240
```

---

## 👤 Author

**Nooraleeman Adel Al-shawesh** — NexLevr AI Product Testing Program

---

<div align="center">

⭐ *Testing AI isn't just finding bugs — it's building trust in the product.* ⭐

</div>
