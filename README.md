# Repairo - AI-Powered Pre-Visit Repair Assistant

> **Arrive Better Prepared. Repair Smarter.**

Repairo is an AI-powered assistant designed to help independent household appliance technicians prepare for repair visits more effectively.

Initially focused on **air conditioners and washing machines**, Repairo transforms customer-reported symptoms, appliance details and visual information into structured repair requests, preliminary fault assessments and technician preparation checklists.

Our goal is to bridge the information gap between a customer's complaint and a technician's visit.

---

## 1. The Problem & Evidence

Customers often describe appliance issues vaguely — "AC is not cooling" or "washing machine is not working." Technicians may lack essential information such as the appliance model, error codes, exact symptoms or visual evidence before visiting.

This can result in:
- Time spent collecting missing information.
- Difficulty identifying possible faults beforehand.
- Inadequate preparation of tools and components.
- Potential repeat visits and additional operational costs.

### Why Does This Matter?

Research highlights challenges in India's appliance servicing ecosystem:

- **Technician training:** A 2023 CEEW study surveying 369 refrigeration and AC technicians found significant gaps in formal training and technical knowledge.
- **Servicing demand:** A 2025 iFOREST study surveyed 3,100+ households across seven Indian cities, highlighting the scale and economic significance of residential AC servicing.
- **Consumer concerns:** Government National Consumer Helpline data recorded 1,412 AC-related warranty denial and poor after-sales service complaints in 2025.

These sources establish the broader servicing challenges, while the specific impact of incomplete pre-visit information and repeat visits remains to be validated through technician interviews and real-world pilots.

**References:** [CEEW](https://www.ceew.in/publications/india-cooling-action-plan-and-air-conditioning-service-sector-perceptions) · [iFOREST](https://iforest.global/wp-content/uploads/2025/09/LRM-Report-for-UPLOAD-17092025-1.pdf) · [Government of India](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/187/AU5508_Oz981R.pdf?source=lsapps)

---

## 2. Our Solution — Repairo

Repairo acts as an intelligent assistant between a customer reporting an appliance problem and a technician preparing for a service visit.

### How It Works

1. **Customer Input:** Customers submit appliance details, symptoms, images or videos.
2. **AI-Assisted Questioning:** Repairo identifies missing information and asks relevant follow-up questions.
3. **Preliminary Assessment:** AI suggests possible fault categories using submitted information and troubleshooting knowledge.
4. **Technician Preparation:** A structured summary and checklist help technicians prepare relevant tools, components and diagnostic checks.
5. **On-Site Verification:** Technicians inspect the appliance, confirm the actual fault and record the repair outcome.

AI suggestions are preliminary, not confirmed diagnoses. The technician always makes the final decision.

---

## 3. Key Features

- **Structured Repair Requests:** Organised collection of appliance details and symptoms.
- **Multimodal Input:** Customer-provided images, videos and supported media.
- **AI-Assisted Questioning:** Context-aware questions to collect missing information.
- **Preliminary Fault Assessment:** Possible fault categories based on available information.
- **Technician Preparation Checklist:** Suggested tools, components and diagnostic checks.
- **Technician Review:** Human verification of AI-generated suggestions.
- **Appointment Confirmation:** Helps establish customer availability before a visit.
- **Repair Outcome Recording:** Stores confirmed faults and repair outcomes.

---

## 4. Technology Stack & Architecture

### Technology Stack

| Component | Technology |
|---|---|
| Mobile Application | Android / Kotlin or React Native |
| Backend | Python, FastAPI |
| Database | SQLite / PostgreSQL |
| AI Integration | Multimodal AI APIs |
| Knowledge Retrieval | Curated troubleshooting knowledge base |
| Image Processing | AI-based image understanding and OCR |
| Communication | REST APIs |

### System Workflow

```text
Customer Mobile App
        |
        v
Repair Request & Media
        |
        v
FastAPI Backend
        |
        v
AI Analysis + Knowledge Retrieval
        |
        v
Preliminary Fault Assessment
        |
        v
Technician Dashboard
        |
        v
On-Site Verification
        |
        v
Repair Outcome Recording
```

---

## 5. Impact & Differentiation

### For Technicians
- Better understanding of jobs before travelling.
- Less time spent collecting basic information.
- More informed preparation of tools and components.
- Potential reduction in avoidable repeat visits.

### For Customers
- Easier communication of appliance problems.
- Less need to explain the same issue repeatedly.
- Better-informed service visits.
- Potentially more efficient repairs.

### What Makes Repairo Different?

Repairo is not another appliance-booking platform or generic service-management tool.

Its primary focus is **pre-visit repair preparation** — helping technicians understand reported problems and prepare before reaching the customer.

---

## 6. Future Scope 

- **More Appliances:** Expand support to refrigerators, water purifiers, microwave ovens and other household appliances.
- **Voice-Based Interaction:** Multilingual voice descriptions and speech-to-text.
- **Smart Recognition:** Automatic appliance model-number and error-code recognition.
- **Repair History:** Use technician-confirmed outcomes to improve future recommendations.
- **Intelligent Scheduling:** Location-aware job organisation and route optimisation.
- **Tool & Spare-Part Recommendations:** More context-aware preparation suggestions.
- **Technician Analytics:** Insights into recurring faults, first-visit completion and preparation efficiency.

---

## 7. Safety & Limitations

Repairo is designed to assist technicians, not replace professional diagnosis.

- AI-generated assessments are preliminary and must be verified on-site.
- The system communicates uncertainty rather than claiming diagnostic certainty.
- Parts should never be replaced solely on the basis of AI suggestions.
- Customers are not instructed to perform hazardous electrical or refrigerant-related checks.
- Recommendations should be grounded in reliable, model-specific troubleshooting information.

---

## 8. Project Status & Success Metrics

Repairo is being developed as a prototype for the **iQOO Builders Cup**.

The initial MVP focuses on:
- Air conditioners and washing machines.
- Structured repair-request submission.
- Image and symptom-based information collection.
- AI-assisted follow-up questions.
- Preliminary fault assessment.
- Technician preparation checklists.
- Technician review and repair outcome recording.

### How We Measure Success

| Metric | Purpose |
|---|---|
| Information Completeness | Measure the quality of pre-visit information. |
| Clarification Time | Track time spent collecting missing details. |
| First-Visit Completion Rate | Evaluate repair-visit effectiveness. |
| Preparation Mismatch | Identify missing tools or components. |
| AI Suggestion Acceptance | Measure practical usefulness of AI recommendations. |

These metrics will help validate Repairo's real-world value through technician pilots.

---

## 9. Vision & References

### Our Vision

We envision Repairo becoming a reliable digital assistant for independent appliance technicians — helping them gather information, understand reported problems and prepare for service visits.

We are starting with one focused problem: **the information gap between a customer's complaint and a technician's visit.**

**Repairo — Arrive Better Prepared.**

---

## 10. Project Documentation

- [Full Product Report](https://drive.google.com/file/d/1gGo0kauNbpS8EKH1ige7m-KogBDsMAUE/view?usp=sharing) – Detailed documentation covering the product, workflow, features, AI approach, technical architecture, MVP scope and risks.
- [Problem Statement & Supporting Evidence](https://drive.google.com/file/d/1wCOgUkPHIOzBygVPIuhej9sE4mBnetSd/view?usp=sharing) – Problem analysis supported by research, data and evidence.

---

### References

1. [CEEW — Perceptions of Refrigeration and Air-conditioning Service Technicians (2023)](https://www.ceew.in/publications/india-cooling-action-plan-and-air-conditioning-service-sector-perceptions)
2. [iFOREST — The Climate Cost of Air Conditioning (2025)](https://iforest.global/wp-content/uploads/2025/09/LRM-Report-for-UPLOAD-17092025-1.pdf)
3. [Government of India — Lok Sabha Unstarred Question No. 5508 (2026)](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/187/AU5508_Oz981R.pdf?source=lsapps)

---

*Built to make every repair visit more informed, prepared and efficient.*
