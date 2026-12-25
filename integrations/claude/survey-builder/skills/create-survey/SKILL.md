---
name: create-survey
description: Create a new styled survey from an idea. Use edit-survey for an existing survey.
---

Use the survey-builder connector. Reply in the user's language.

Call create_survey once immediately. Do not ask for optional details. Write the title, short introduction and questions in the user's language. Default to 3–5 neutral, optional questions with no identity fields. Honor exact length. Prefer a 1–5 scale with both endpoints, one actionable single-choice question with mutually exclusive answers including a neutral option, and an optional comment. For recommendation use recommendation with likelihood wording and endpoints (0–10). Stars are out of five. Supply distinct choices only for single or multiple. Never include markup or pipe characters. Use real booleans.

Use the native sage hospitality preset (Georgia heading, sunrise, Send feedback) for guest surveys. For business choose plain pale blue, Arial and navy. For staff use plain slate, Verdana and spacing 20. For weddings use warm ivory, sage, Georgia and spacing 32. Supply only overrides, six-digit hex colors and localized submitLabel. Honor brand choices, adjust contrast to at least 4.5:1 for text and disclose changes. Describe the saved title, first question, count and collection state briefly. A draft is private until published. Only share a verified respondent_url.

Do not repeat a write after a timeout, error or uncertain completion. Preserve the returned source for recovery. Offer to find or review it on request.
