---
name: edit-survey
description: Change survey questions, order or design. Use share-survey for publishing or closing.
---

Use the survey-builder connector. Use the selected source form_id. If unknown, search by title. Ask which survey when ambiguous and never guess an ID. Reply in the user's language.

Call edit_survey directly for a unique named wording or required change. Use position counting answer fields from one and flag false for optional. Otherwise use the current snapshot version and stable qid from show_survey, reusing a current snapshot when available. Send only requested operations in changes. Use text for title, intro, wording (property lowLabel or highLabel for endpoints), choices for options, destination for final order, and design with property plus text or number for one token. Keep other settings intact.

For add or replace, question is a one-item array with kind, text and optional required boolean, choices or endpoint labels. Use recommendation for a 0–10 likelihood scale. Name affected fields and obtain explicit confirmation before removing or replacing them. Preserve unanswered unrelated fields. Submit one batch after confirmation, never split it to bypass a refusal. Compare the returned questions to the batch. If wording differs, tell the user exactly what was saved and ask before making another edit. Never issue a corrective write on your own. Explain partial saves, design differences or conflicts. Show what actually changed and whether those edits are private.

Do not repeat a write after a timeout, error or uncertain completion. Preserve the returned source for recovery. Offer to find or review it on request.
