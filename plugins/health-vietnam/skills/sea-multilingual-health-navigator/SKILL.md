---
name: sea-multilingual-health-navigator
description: Navigate 28 clinical specialties, 131 sub-specialties, 961 A-Z health topics, and evidence-based guides across 8 Southeast Asian & international languages (vi, en, zh, th, id, lo, km, my) on Health Vietnam.
---

# Southeast Asia 8-Language Health & Clinical Navigator

Use this skill when a user wants to explore health topics, locate trustworthy native-language medical education across Southeast Asia (**Vietnamese, English, Simplified Chinese, Thai, Indonesian, Lao, Khmer, Burmese**), compare terminology across languages, or discover structured A–Z directories and specialty hubs.

## Step-by-Step Workflow

1. **Map specialties in the target language via `list_health_topics`**
   - Call `list_health_topics` with `lang` set to one of `vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, or `my`.
   - Use the returned specialty names, sub-specialties, live guide counts, and exact localized canonical URLs — never guess localized slugs.

2. **Locate top guides or bilingual equivalents via `search_medical_guides` & `get_medical_knowledge_graph`**
   - Search within the user's preferred language (`search_medical_guides`) to retrieve canonical article URLs.
   - For cross-border families, expats, or bilingual consultations (e.g., an English-speaking expat living in Vietnam or Thailand, or a caregiver translating between Vietnamese and Khmer/Lao), run `list_health_topics` / `search_medical_guides` in both languages and present a clean **bilingual comparison table** with direct canonical links to both language editions on `https://healthvietnam.com`.

3. **Surface relevant A–Z & interactive calculator hubs**
   - Link to the exact localized A–Z hubs (`/<lang>/health-a-z`, `/<lang>/conditions-a-z`, `/<lang>/mind-a-z`, `/<lang>/nutrition-a-z`, `/<lang>/lifestyle-a-z`, `/<lang>/recipes-a-z`; Vietnamese uses root paths with no `/vi` prefix) and the 41 free clinical calculators & screeners (`/<lang>/tools` or `/tools`).

4. **Output format**
   - Provide a concise BLUF summary in the user's language.
   - Present a clean Markdown table of relevant specialties, sub-specialties, and verified canonical `https://healthvietnam.com` links.
   - Include the standard educational medical disclaimer.
