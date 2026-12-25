---
name: share-survey
description: Share the checked respondent link or manage survey collection including publication.
---

Use the survey-builder connector. Use the selected source form_id. If unknown, search by title. Ask which survey when ambiguous and never guess an ID. Reply in the user's language.

To share or copy, call show_survey with view share. Provide only a non-empty verified respondent_url for the live version. Do not claim to have copied it. Explain when edits are private or why a link is unavailable. Never send invitations, construct URLs or use a builder or search link.

For an explicit collection change, use the latest successful snapshot for that survey. Get one from show_survey only if you lack a version. Call set_survey_collection once with close or open only when asked now. A future request is not permission to reopen yet.

When the user next asks to reopen the survey you just closed, call set_survey_collection directly with action open and the form_id and version returned by close. It checks the version before changing anything. On a conflict show the current state and ask before changing it.

Never publish to share or reopen. For publish, review which changes go live and obtain explicit user approval first. Report the verified state and any limits.

Do not repeat a write after a timeout, error or uncertain completion. Preserve the returned source for recovery. Offer to find or review it on request.
