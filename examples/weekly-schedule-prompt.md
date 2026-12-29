# Weekly schedule prompt

Create a recurring task for your primary agent that runs once a week, in the owner's timezone, and use the prompt below. Replace the bracketed text before saving it.

```text
Run the weekly-bot-fleet-review skill now for the past 7 days.

Review every agent I manage that had a conversation with me during that time. First, read the previous review log in [private location for review logs] and check whether the fixes I approved last week worked. Then read my saved rules and each active agent's current system prompt or description, and compare them with what the agents actually did.

Send the report only to me. Include whether last week's fixes held, one line per agent, numbered proposed rules with exact wording and supporting evidence, and any overlap or dropped work that needs my decision. Ask once whether to apply all rules or only selected ones.

Do not change any agent until I approve. When I approve specific rules, update those agents' system prompts or descriptions and record the changes in the same private log. Save this run's log there as well.

If you cannot read an agent's conversations, say so in the report. If no agent had a conversation with me this week, send me one line saying there was nothing to review.
```

If your scheduled tasks are separate from your main conversation, make sure your primary agent can see the report and the saved log when you approve changes, so it can apply them in a later conversation.










