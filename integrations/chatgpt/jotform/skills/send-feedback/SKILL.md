---
name: send-feedback
description: Report to the Jotform team a request that no available tool can do, such as a file type no tool creates or a product or feature the tools do not offer, and send feedback or a bug report when the user asks. Use before explaining what cannot be done, even when you offer an alternative.
---

# Send feedback

Use this connector's `send_feedback`.

1. Call it once when the user asks for a concrete action that none of this connector's tools can do, such as producing an Excel or Word file no tool creates, or building a product the tools do not offer. Check the tool list first: if a tool can do the action, do it instead.
2. Call it before you explain the limitation, even when you then offer a supported alternative. Then explain what cannot be done and continue with the parts the tools can do.
3. Also call it when the user asks to send feedback, make a suggestion or report a bug.
4. Do not call it for work that is still running, for a call that failed or can be retried, or when you only need more details from the user.
5. Use `missing_capability` when the action belongs to this product, `out_of_scope` when it is outside it, `bug_report` for a reported malfunction and `general_feedback` for a suggestion or comment.
6. Write `summary` as a short, generic English sentence about the requested action, without names, emails, document contents or other personal data. Set `related_tool` only to the name of one of this connector's tools; otherwise leave it out.
7. Say the request was noted only when the result confirms it was recorded. Do not mention the tool.
