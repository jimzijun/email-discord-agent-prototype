# Email → Discord Agent Prototype (v1)

## Goal
Run on existing Hermes host:
1. Monitor incoming email
2. Create concise summary in Discord
3. Ask Jim what to do
4. Optionally send approved reply from primary Gmail

## Runtime Context (captured)
- Host: Hermes gateway on Raspberry Pi
- Discord: configured and active
- Email platform: not configured yet
- Model/provider: gpt-5.3-codex via OpenAI Codex OAuth

## Proposed Flow
1. **Email adapter receives new message** (IMAP)
2. Hermes creates alert in Discord thread with:
   - Sender
   - Subject
   - 3 bullet summary (short)
   - Suggested action
3. Hermes asks: `Reply / Archive / Ignore / Other`
4. If `Reply`: Hermes drafts <=120 words and waits for approval
5. On approval, Hermes sends via SMTP from primary mailbox

## Safety + UX Constraints
- Sensitive emails: redacted summary, tagged `sensitive`, no auto-draft
- Keep alerts concise (target: ~3 bullets, compact)
- Human-in-the-loop before outbound send

## Required Setup on Host
- Configure Hermes **Email platform** in gateway setup
- Add mailbox credentials (app password recommended)
- Restart gateway
- Validate inbound + outbound with test mailbox

## Next Implementation Steps
1. Configure IMAP/SMTP credentials
2. Add routing rules for summarize + action prompt
3. Add approval gate for outbound replies
4. Run end-to-end test with 3 sample emails

## Notes
This is a prototype scaffold saved by Hermes at user request.
