# smart-opd-ai
AI-enabled Outpatient Department (OPD) operations management prototype for Aarogya Multispeciality Hospital featuring patient assistance, queue automation, hospital KPI analytics, and responsible AI guardrails.
# 🏥 SmartOPD AI – Aarogya Multispeciality Hospital

An AI-enabled Outpatient Department (OPD) management and waiting-time reduction prototype built for **Aarogya Multispeciality Hospital**. 

SmartOPD AI combines **conventional workflow automation**, **operational data analytics**, **Generative AI (Google Gemini)**, and **Human-in-the-Loop (HITL) guardrails** into a zero-dependency, single-file web application.

---

## ✨ Key Features

### 1. Patient OPD Assistant
* **Non-Clinical Wayfinding & FAQs:** Instant answers on department locations, floor/room numbers, doctor schedules, and pre-visit checklists grounded in an approved hospital directory.
* **Live Token Wait-Time Lookup:** Real-time estimated waiting time (ETA) calculation based on active queue position and department-specific average consultation times.
* **Anonymous CSAT Feedback:** Collects non-PII patient satisfaction ratings that dynamically update the Hospital Administrator KPI dashboard.
* **Built-in Safety Guardrails:** Automatically blocks clinical diagnoses/medication queries, strips/warns against confidential PII/PHI (phone numbers, Aadhaar/ABHA IDs), and triggers immediate emergency casualty redirects for severe symptoms.

### 2. Receptionist Operations Desk
* **Live Morning Shift Queue:** Filterable token management across 5 specialties (*General Medicine, Orthopedics, Cardiology, Pediatrics, ENT*) and visit types (*Scheduled vs. Walk-in*).
* **Automated Slot-Gap Detection:** Detects scheduled `No-Show` tokens and prompts reception staff to move waiting walk-in patients forward to eliminate doctor idle time.
* **AI Delay & Lounge Notice Drafter (HITL):** Recalculates downstream token ETAs when a doctor is delayed, drafts a polite patient notice using AI, and requires explicit human approval before publishing to the Waiting Lounge TV preview.

### 3. Hospital Administrator Dashboard (7 Executive KPIs)
Powered by a deterministic **500-visit synthetic dataset** (225 Scheduled / 275 Walk-in) with CSV export and custom CSV upload support:
1. **Average Waiting Time (AWT)** *(Target: ≤ 20 mins)*
2. **OPD Turnaround Time (TAT)** *(Target: ≤ 35 mins)*
3. **Appointment No-Show Rate** *(Target: ≤ 10%)*
4. **Walk-in vs. Scheduled Ratio** *(Target: 30% / 70%)*
5. **Doctor Utilization Rate** *(Target: 75% – 85%)*
6. **Queue Abandonment / Left Without Being Seen (LWBS)** *(Target: ≤ 3%)*
7. **Patient CSAT Score** *(Target: ≥ 4.2 / 5.0)*

Includes interactive **Peak-Hour Congestion** and **Department Bottleneck** charts alongside an **"Ask SmartOPD AI" Operational Analyst** chat.

### 4. Knowledge Base & Acceptance Testing Suite
* Displays the approved non-clinical grounding directory and a preview of the synthetic dataset.
* Includes one-click executable test cases (**TC-01 to TC-08**) verifying routing, KPI summarization, clinical refusals, emergency escalation, privacy redaction, and HITL workflows.

---

## 🚀 Getting Started

### Run Locally
1. Clone or download this repository.
2. Rename `ai_studio_code.html` to `index.html` (recommended).
3. Double-click `index.html` to open it in any modern web browser—no server, Node.js, or Python installation required.

### Dual AI Mode (Offline Simulator + Live Gemini API)
* **Smart Offline Simulator (Default):** Works out-of-the-box with zero API keys using deterministic rule-based and KPI-grounded responses.
* **Live Google Gemini Integration:** Click **⚙ AI Settings** in the top navigation bar and enter a free API key from [Google AI Studio](https://aistudio.google.com/) to connect live Gemini models (`gemini-3.8-flash`, `gemini-3.6-flash`, or `gemini-3.5-flash-lite`).

---

## 📁 Project Structure

```text
smart-opd-ai/
├── index.html      # Complete self-contained application (HTML, CSS, JS, Synthetic Data Engine)
└── README.md       # Project documentation
