# Health Vietnam Plugin

Evidence-based multilingual medical reference skills and a zero-auth Streamable HTTP MCP connection (`https://healthvietnam.com/mcp`) from [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com).

## Included Skills

- `medical-qa-research` — Search structured medical hubs, condition guides, and clinical knowledge graphs.
- `lab-result-interpreter` — Explain lab markers and WHO Asia-Pacific reference thresholds for educational review.
- `nutrition-and-diet-planner` — Plan culturally appropriate nutrition using WHO Asia-Pacific thresholds.
- `maternal-and-family-wellness` — Prenatal, pediatric growth, and family preventive care navigation.
- `sea-multilingual-health-navigator` — Navigate health guides across 15 languages in Southeast Asia.

## Remote MCP Server

No API key or account is required. The `.mcp.json` connects to `https://healthvietnam.com/mcp` (`11` read-only tools including `search_medical_guides`, `calculate_health_metric`, `recommend_clinical_tools`, `search_healthcare_jobs`, and `calculate_vn_salary_benefits`).

> **Disclaimer:** Educational clinical reference only, not medical advice or diagnosis. Avoid sending personal health identifiers (PHI) to remote endpoints.
