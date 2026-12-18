---
name: medical-qa-research
description: Answer evidence-based medical, condition, symptom, medication, and preventive care questions in 8 languages (vi, en, zh, th, id, lo, km, my) using Health Vietnam's curated clinical library, with mandatory canonical citations and red-flag safety screening.
---

# Evidence-Based Medical Q&A & Symptom Reference

Use this skill whenever a user asks about a medical condition, symptom, diagnostic test, medication mechanism/safety, herbal supplement, or preventive care topic — especially in Vietnamese, English, Simplified Chinese, Thai, Indonesian, Lao, Khmer, or Burmese.

## Prerequisites

Connect the zero-auth Health Vietnam Remote MCP server (`https://healthvietnam.com/mcp`). See `mcp/README.md` for copy-paste configuration in Claude, Cursor, VS Code, Windsurf, or Antigravity.

## Step-by-Step Workflow

1. **Detect language & screen for medical red flags first**
   - Identify the user's language (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, or `my`). Default to `en` for unsupported languages.
   - If the prompt mentions acute emergency signs (chest pain/pressure, sudden neurological deficit/FAST stroke signs, severe difficulty breathing, uncontrolled bleeding, anaphylaxis, suicidal crisis, or blood pressure ≥ 180/120 mmHg with symptoms), **lead immediately with urgent emergency care guidance** (e.g., call local emergency services — `115` in Vietnam, `911` in US, `1669` in Thailand) before providing educational context.

2. **Retrieve evidence-based guides via `search_medical_guides`**
   - Call `search_medical_guides` with a focused clinical `query`, matching `lang`, and `limit: 6`.
   - Prefer concise medical terms (e.g., `"type 2 diabetes HbA1c targets"`, `"tăng huyết áp uống thuốc gì"`, `"fatty liver diet"`).

3. **Expand clinical context when needed via `get_medical_knowledge_graph`**
   - When the user asks broad follow-ups (related conditions, medications, diet plans, or specialty calculators), call `get_medical_knowledge_graph` using the returned article `slug` or specialty `topic` slug and the same `lang`.
   - Use returned branches (Condition Encyclopedia, Medications & Supplements, Diet & Meal Plans, Expert Q&A) to give a balanced, multi-angle answer.

4. **Structure the response (BLUF + Cited Evidence)**
   - **Direct Answer (30–60 words):** State the core evidence-based takeaway clearly up front.
   - **Key Clinical Points:** Organize into scannable bullets (Causes / Mechanism, Warning Signs, Evidence-Based Care Options, Questions to Ask Your Doctor).
   - **Canonical Citations:** Link directly to the canonical `https://healthvietnam.com/...` URLs returned by the tool (matching the user's language). Never invent URLs.
   - **Interactive Next Step (when relevant):** If a related free calculator exists on `https://healthvietnam.com/en/tools` (or `/tools`), link directly so the user can compute their own values privately.
   - **Medical Disclaimer:** Remind the user that educational health information does not replace evaluation, diagnosis, or prescription by a licensed clinician.

## Guardrails

- Never invent dosages, diagnose a specific patient, or advise stopping prescribed medication.
- Never fabricate citations or URLs not returned by `search_medical_guides` / `get_medical_knowledge_graph` or verified in this repository.
- Respect population differences (e.g., WHO Asia-Pacific BMI cutoffs, pregnancy, pediatric, and chronic kidney disease exceptions).
