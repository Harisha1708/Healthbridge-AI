# 🏥 HealthBridge AI

### The right level of care, without the Google panic.

**A smart, context-aware symptom triage web application that guides users to
the right level of healthcare — self-care, see a doctor, or emergency —
using location, season, age and pre-existing conditions.**

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-Figma_Site-1E1E1E?style=for-the-badge&logo=figma&logoColor=white)](https://sky-ring-74122385.figma.site)
![Multilingual](https://img.shields.io/badge/English_·_Tamil_·_Hindi-Multilingual-7C3AED?style=for-the-badge)
![Hackathon](https://img.shields.io/badge/Built_for-Hack_Devengers_1.0-06B6D4?style=for-the-badge)

---

## 💡 The problem

People misdiagnose themselves by Googling symptoms. That leads to two bad
outcomes: delayed treatment for something serious, or unnecessary ER visits
for something minor. Existing symptom checkers ignore local disease outbreaks
and rarely give clear next steps.

## ✨ The solution

HealthBridge AI considers **location, season, age and pre-existing
conditions** to produce a personalised risk assessment with actionable
next steps — not just a list of possible diseases.

- 🚦 **Smart triage system** — 🟢 Self-care · 🟡 See a doctor · 🔴 Emergency
- 🦠 **Local outbreak alerts** — nearby disease context changes the advice
- 👤 **Personalised risk profiling** — age, conditions, location, season
- ✅ **Actionable next steps** — what to do now, clearly stated
- 🗺️ **Resource finder** — nearby care with Google Maps integration
- 🌍 **Multilingual support** — English, Tamil and Hindi

## 🏗️ How it works

```mermaid
flowchart LR
    A[🤒 User enters symptoms] --> B[👤 Context: age · conditions<br/>location · season]
    B --> C[🦠 Local outbreak check]
    C --> D{🚦 Triage assessment}
    D -->|🟢 Low risk| E[🏠 Self-care guidance]
    D -->|🟡 Medium risk| F[🩺 See a doctor]
    D -->|🔴 High risk| G[🚑 Emergency care]
    E --> H[🗺️ Nearby resources<br/>Google Maps]
    F --> H
    G --> H
```

## 🧰 Tech stack

| Layer | Choice |
|---|---|
| Frontend | Figma Make responsive design, TypeScript/Vite project |
| Styling | Custom CSS |
| Logic | JavaScript |
| Maps | Google Maps API |

## ▶️ Try it

- **Live demo:** https://sky-ring-74122385.figma.site
- **Run locally:** clone this repository and open `index.html` in your browser.

## 🗺️ Roadmap

- Connect triage logic to a validated medical knowledge base
- Real-time outbreak data integration
- More languages and voice input for accessibility

---

> ⚠️ **Disclaimer:** This is not a medical diagnostic tool. Always consult a
> qualified healthcare professional for medical advice.

**Built by [Harisha S](https://github.com/Harisha1708)** for Hack Devengers 1.0.
