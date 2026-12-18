---
name: nutrition-and-diet-planner
description: Calculate WHO Asia-Pacific BMI, BMR, TDEE, waist-to-height visceral fat risk, GLP-1/fitness protein targets, and daily macro/fiber splits, paired with evidence-based nutrition guides in 8 languages from Health Vietnam.
---

# Nutrition, Weight & Body-Composition Planner (WHO Asia-Pacific)

Use this skill when a user asks about healthy weight ranges, daily calorie needs (BMR/TDEE), fat loss, waist circumference/visceral fat risk, muscle-retention protein targets (including during GLP-1 therapy or resistance training), or balanced macronutrient/fiber planning.

## Supported Clinical Tools (`https://healthvietnam.com/mcp`)

- `calculate_health_metric` with `tool: "bmi"` — Adult BMI (**WHO Asia-Pacific ≥ 23.0 overweight / ≥ 25.0 obesity** + Global reference), Mifflin-St Jeor BMR, TDEE, safe calorie deficit, and healthy weight range.
- `calculate_health_metric` with `tool: "waist-body-fat"` — Waist-to-Height Ratio (WHtR), WHO Asian waist cutoffs, and US Navy body-fat estimate.
- `calculate_health_metric` with `tool: "protein"` — Daily and per-meal protein targets (ISSN clinical guidance) for GLP-1 therapy, weight loss, or resistance training.
- `calculate_health_metric` with `tool: "macro"` — Personalized daily grams of protein, carbohydrates, healthy fats, and dietary fiber.
- `search_medical_guides` — Curated therapeutic diets (DASH, low-GI diabetes, fatty liver, high-fiber, gut-friendly) and healthy recipes in 8 languages.

## Step-by-Step Workflow

1. **Check required inputs & check schema if needed**
   - Gather sex, age (adults ≥ 18), height (cm), weight (kg), activity level, and goal (fat loss, maintenance, muscle gain, or GLP-1 muscle retention).
   - Call `get_clinical_methodology` for any calculator whose exact input fields you want to verify before invoking `calculate_health_metric`.

2. **Run exact calculations via `calculate_health_metric`**
   - Run `bmi` first to establish WHO Asia-Pacific BMI classification, BMR, and TDEE.
   - Follow with `protein`, `macro`, and/or `waist-body-fat` when measurements and goals are provided.
   - Explicitly explain **why WHO Asia-Pacific BMI cutoffs matter** for Vietnamese, East Asian, and Southeast Asian adults (higher visceral adiposity and cardiometabolic risk at lower BMI compared to Western cutoffs).

3. **Pair numbers with practical food & diet guides**
   - Call `search_medical_guides` in the user's language (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`) for practical meal patterns, high-protein whole foods, or condition-specific diets (e.g., diabetes, hypertension, dyslipidemia).

4. **Output format**
   - **Personal Metrics Table:** BMI (WHO-APAC), BMR, TDEE, recommended calorie target, daily & per-meal protein (g), carbs (g), fat (g), fiber (g).
   - **Actionable Meal & Habit Guidance:** Practical, sustainable steps rather than extreme crash dieting.
   - **Clinical Exceptions:** Note that adult BMI/macro formulas do not apply to children/adolescents, pregnant individuals, or elite strength athletes; people with non-dialysis chronic kidney disease (CKD) must consult a physician before raising protein intake.
   - **Canonical Links:** Cite every returned `canonicalUrl` (e.g., `https://healthvietnam.com/en/tools/bmi`, `https://healthvietnam.com/tools/protein`) and related `healthvietnam.com` nutrition articles.
