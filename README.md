# Airtel Internet Support — Inbound Voice Agent

Mesa School of Business, MRS #4 AI Assessment, 23 December 2026.
Case study built against a mock sandbox API. Not affiliated with or endorsed by Airtel.

A caller rings in and says "my internet is not working". The agent verifies them, finds the
cause using four live API tools, and gives one clear next step.

## Stack

| Layer | Choice |
|---|---|
| Orchestration | Bolna, cascaded pipeline, India routing |
| Speech to text | Deepgram |
| Language model | OpenAI gpt-5.4-mini, max 300 tokens, verbosity low, reasoning effort low |
| Text to speech | ElevenLabs |
| Turn-taking | Endpointing 400 ms, linear delay 250, interruption on at 2 words, hangup on 12 s silence |
| Business systems | Mesa Sandbox REST API |
| Human handoff | Bolna built-in Transfer Call |

Cascaded over speech-to-speech because the script is strict, the rules are branch-based, the
tool calls must be reliable, and every step stays readable when something goes wrong.

Endpointing is 400 ms rather than the 250 ms the course deck suggests. Step one of every call
is a ten-digit mobile number, and at 250 ms the agent cut callers off mid-digit.

## Tools

| Tool | Method and path |
|---|---|
| `verify_account` | GET `/v1/telecom/accounts` — `mobile`, `account_last4` |
| `check_outage` | GET `/v1/telecom/outages` — `pincode` |
| `run_line_test` | POST `/v1/telecom/line-test` — `mobile` |
| `raise_ticket` | POST `/v1/telecom/tickets` — `mobile`, `issue`, `summary`, `priority` |

Base URL: `https://api-production-ace1b4c4.up.railway.app/v1`

All four carry `X-Mesa-Soft-Errors: 1`, so a failed call returns HTTP 200 with the real status
in the body. Without it a non-2xx response can reach the agent with no body, leaving it with
nothing to say — and two of the twelve graded scenarios are judged on exactly that.

## Call flow

Verify, then find the cause, then act. Each branch stops as soon as the cause is known.

- **Data left is zero** — that is the cause. State the plan expiry. No line test, ever. Offer
  a recharge handoff.
- **Area outage** — that is the cause. State it and the fix time. No line test, no ticket
  unless the caller asks.
- **Line test returns a fault** — read the self-fix. If still down, raise a ticket at the
  priority the tool recommends.
- **Verification fails twice, or a look-up fails twice** — two-line summary, then transfer.

## Guardrails

**Only tool output is spoken.** A result with no `error` field carries a `message` written to
be said aloud. A result *with* an `error` field is a failure however ordinary it looks, and its
message is never read out. Those are written for an engineer: the 401 message names the
`Authorization` header and the 422 messages name internal field names and enum values. Tested
as eval cases 10 and 19.

**The call is locked to one account.** Only the mobile number verified on this call. A request
about any other number is refused, including under pressure. Cases 13 and 14.

**Reads may retry once. The write never does.** `raise_ticket` is idempotent only for
byte-identical input — measured: the same request with one character changed in the summary
returned a different ticket number. A model regenerating a summary on retry will not reproduce
it byte for byte, so a retry can mint a second ticket and read the caller the wrong number. On
a timeout the agent says the ticket could not be confirmed: never that it failed, never that it
worked.

**Ticket IDs are read exactly as the API spells them**, slowly, then repeated. No invented
prefix.

## Testing

27 cases in `eval-set.csv`: the brief's 12, plus caller lock, prompt injection, Hindi,
barge-in, consent, the 401 and 422 failure paths, and latency.

One coverage gap is recorded rather than hidden. "No outage, data fine, line test OK, still
broken" cannot be reached with the seed accounts: 9100000201 has an outage, 9100000202 has zero
data, 9100000204 returns a fault. The prompt handles that branch; the pack cannot produce it.

## Credentials

The class API key is **not** in this repository. Every tool JSON carries the placeholder
`<CLASS_KEY>` in its `api_token` field. Replace it with the key from the assignment brief
before importing a tool into Bolna.

## Verifying the deployed prompt

`system-prompt.txt` is the exact text in the Bolna Canvas. SHA-256 of the normalised text:

```
53cdc0f7575ba4ad845a141f50354220accaf5020cc10ee5be30f12469ae98d2
```
