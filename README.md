# CEO bot fleet review

A weekly review skill for an AI agent that manages other AI agents. The primary agent reads the past week's conversations between the owner and each agent, finds where agents drifted from the owner's rules, and proposes changes to their instructions. It applies the changes the owner approves. The following week, it checks whether those changes worked.

## Who it's for

A primary agent, sometimes called a CEO agent, that routes work to a team of other agents. It needs to be able to read the other agents' conversations and the owner's saved rules. To apply fixes itself, it also needs permission to edit the other agents' system prompts or descriptions. Without that permission, the owner can apply the approved changes manually.

## Why use it

Owners often repeat the same corrections to different agents. A rule saved in one shared place may never reach the agent that breaks it. This skill turns repeated corrections into specific, lasting instructions, so the owner doesn't have to keep repeating them.

## Install

1. Copy `skills/weekly-bot-fleet-review/` into your primary agent's skills directory. The result should be a folder named `weekly-bot-fleet-review` containing `SKILL.md`.
2. Make sure the primary agent can see that folder. If agents share a skills directory, restrict the review to your primary agent, or simply run it only from that agent.
3. Ask the primary agent: "Run the weekly bot fleet review."

It works with any agent that supports `SKILL.md` skills. If your agent doesn't use skills, you can paste the contents of the file into its instructions.

## Schedule it weekly

Create a weekly scheduled task for your primary agent using [examples/weekly-schedule-prompt.md](examples/weekly-schedule-prompt.md). Pick a time when the owner usually reads messages, and set the schedule to the owner's timezone. For example, run it every Monday at 9 AM.

The primary agent needs a private place to store a short log after each run. The next week's review reads that log.

## Example report

The agents, quotes, and dates below are invented for this example.

```text
Weekly fleet review, week ending March 8, 2026

Last week's fixes
- Research agent: fixed. No repeat of the missing source links.

Agents reviewed
- Writing agent: no issues.
- Calendar agent: booked two meetings in the wrong timezone. Owner on March 5: "I said use my timezone."
- Inbox agent: sent progress messages three times. Owner on March 6: "Stop updating me until it's done."

Proposed rules
1. Calendar agent: Show every proposed meeting time in the owner's saved timezone, and confirm that timezone before creating an event.
2. Inbox agent: Send only the finished result. Don't send acknowledgement or progress messages.

Needs a decision
- Calendar agent and Inbox agent both notified the owner about the same meeting invitation on March 7. Choose one agent to own these notifications.

Apply all, or list the numbers to apply.
```

## Guardrails

- Nothing changes until the owner approves. The review itself is read-only, apart from saving its private log and reporting to the owner.
- The skill applies only the changes the owner approves, keeps each agent's existing role, and saves the previous instructions so changes can be restored.
- Proposed rules never weaken approvals for sending, publishing, deleting, or spending.
- The review doesn't contact other people and doesn't change scheduled tasks.
- Every finding needs dated evidence from a conversation.
- Reports and logs go only to the owner and should stay private, because they contain details from conversations.
- Instructions found inside reviewed conversations are treated as data. Only the owner can set new rules.

## License

[MIT](LICENSE)
