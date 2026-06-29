## Linear issue

Closes <!-- Linear issue ID, e.g. DS-42 -->

## Change type

- [ ] feat - new feature
- [ ] fix - bug fix
- [ ] chore - maintenance
- [ ] security - security fix or hardening
- [ ] prompt - prompt or agent policy change
- [ ] infra - infrastructure or IaC change

## What changed

<!-- Brief description of what this PR does. One to three sentences. -->

## AI-generated code disclosure

- [ ] This PR contains AI-generated code
- [ ] If yes: the generated code has been reviewed line by line before submission

## Security checklist

- [ ] No secrets, API keys, tokens, or credentials are hardcoded
- [ ] No new external network calls without documented justification
- [ ] No changes to authentication or authorization logic
- [ ] No new shell execution, subprocess calls, or eval usage
- [ ] No raw SQL string concatenation
- [ ] No broad CORS policy changes

## Agent and harness changes (fill in if change type is `prompt` or affects agent runtime)

- [ ] Prompt or system instruction changed
- [ ] Tool permissions or tool contracts changed
- [ ] Agent policy or trust boundary changed
- [ ] Memory or context window handling changed
- [ ] Eval coverage exists for this change

## Testing

- [ ] Unit tests added or updated
- [ ] Manual test performed
- [ ] No tests required - reason: <!-- explain -->

## Rollback plan

<!-- How do you undo this if it causes a production issue? -->
