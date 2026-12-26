# Reference: Multi-level IVR menu with VobizXML and Python

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

Every turn in the call is one HTTP round trip. Vobiz POSTs the current call
state to a URL on your server; your server returns XML; Vobiz executes it. There
is no persistent socket and no SDK call in the critical path.

1. A caller dials your Vobiz number. Vobiz POSTs to `/answer`.
2. `/answer` returns a `<Gather>` wrapping a `<Speak>`. Vobiz reads the menu
   aloud and waits up to ten seconds for a single digit.
3. The digit arrives as a `Digits` form field POSTed to the `<Gather>`'s
   `action` URL — `/ivr-main-choice`. That handler logs the press and returns a
   `<Redirect>` to the matching sub-menu.
4. The sub-menu repeats the pattern one level down. A leaf either speaks an
   answer and `<Redirect>`s back, ends the call with `<Hangup/>`, or bridges the
   caller with `<Dial><Number>`.
5. When a bridged leg ends, Vobiz POSTs `DialStatus` to `/dial-complete`, which
   records the outcome against the call log and says goodbye.
6. When the call itself ends, Vobiz POSTs to `/hangup`.

If nothing is pressed, the elements *after* the `<Gather>` run — that is how the
"we did not receive your input" fallback and the automatic menu replay work.

```
POST /answer — main menu (Gather, 1 digit, 10s)
  ├── 1 → /ivr-sales
  │        ├── 1 → Products and pricing (spoken) → back to sales menu
  │        ├── 2 → Demo booking message → Hangup
  │        ├── 3 → Dial sales number → /dial-complete?dept=sales
  │        │         └── no answer → apology → back to main menu
  │        ├── 9 → back to main menu
  │        └── other → replay sales menu
  ├── 2 → /ivr-support
  │        ├── 1 → API/integration answer → Gather → /ivr-support-ticket
  │        │         ├── 1 → high-priority ticket raised → Hangup
  │        │         └── other → replay support menu
  │        ├── 2 → Dial network engineer → /dial-complete?dept=support
  │        │         └── no answer → apology → back to main menu
  │        ├── 3 → Account-access answer (spoken) → back to support menu
  │        ├── 9 → back to main menu
  │        └── other → replay support menu
  ├── 3 → /ivr-billing
  │        ├── 1 → Balance and usage answer (spoken) → back to billing menu
  │        ├── 2 → Dial billing team → /dial-complete?dept=billing
  │        │         └── no answer → apology → back to main menu
  │        ├── 3 → Invoice and tax answer (spoken) → back to billing menu
  │        ├── 9 → back to main menu
  │        └── other → replay billing menu
  ├── 4 → /ivr-account
  │        ├── 1 → Plan answer, then Dial account team → /dial-complete?dept=account
  │        ├── 2 → Profile/KYC answer (spoken) → back to account menu
  │        ├── 3 → Cancellation → Gather → /ivr-account-cancel-confirm
  │        │         ├── 1 → cancellation confirmed → Hangup
  │        │         ├── 2 → Dial retention specialist → /dial-complete?dept=account
  │        │         └── other → replay account menu
  │        ├── 9 → back to main menu
  │        └── other → replay account menu
  ├── 0 → /ivr-operator → Dial operator → /dial-complete?dept=operator
  │                        └── no answer → apology → Hangup
  ├── 9 → replay main menu
  └── other → replay main menu
```

## Architecture

| File | Responsibility |
|------|----------------|
| `server.py` | The whole application. Builds every XML document inline as an f-string, defines all Vobiz webhooks and the management API, starts the ngrok tunnel, and runs uvicorn. |
| `menu_config.py` | In-process state. `MenuConfig` holds the five departments (id, name, transfer number, enabled flag) and the call log, and computes the per-department analytics breakdown. |
| `requirements.txt` | Pinned dependencies: FastAPI, uvicorn, python-multipart (required to parse Vobiz's form-encoded webhooks), python-dotenv, pyngrok, requests, pydantic. |
| `.env.example` | Template for local configuration. Copy to `.env` and fill in. |
| `.gitignore` | Excludes `.env`, virtualenvs, logs, `ngrok.yml`, and key material from version control. |
| `LICENSE` | MIT license text. |

Two module-level names carry the runtime wiring. `BASE_URL` is resolved once in
`main()` — from `PUBLIC_URL` if set, otherwise from the ngrok tunnel — and every
`action` and `<Redirect>` URL in the XML is built from it. `menu` is the single
`MenuConfig` instance, seeded so that every department's transfer number starts
out as `FROM_NUMBER` until you change it over the management API.

## Running it

```bash
python server.py
```

On startup the banner prints the four URLs you need:

```
============================================================
  Vobiz IVR — Multi-Level Menu
  Answer URL  : https://<host>/answer
  Hangup URL  : https://<host>/hangup
  Config      : GET/PUT https://<host>/config
  Analytics   : GET https://<host>/call-logs/analytics
============================================================
```

Confirm the process is healthy and see which base URL it resolved:

```bash
curl http://localhost:8000/health
# {"status":"ok","base_url":"https://<host>","example":"01_ivr_menu"}
```

Now call your Vobiz number. You should hear the main menu; each keypress logs a
line such as `Main choice digit=1 dept=sales uuid=...`, and a completed transfer
logs `Dial complete — dept=sales, status=..., uuid=...`. Read back what callers
did:

```bash
curl http://localhost:8000/call-logs
curl http://localhost:8000/call-logs/analytics
```

Note that uvicorn runs with `log_level="warning"`, so per-request access lines
are suppressed; the application's own `INFO` logging is what you will see.

## HTTP endpoints

### Vobiz webhooks — return XML

| Method | Path | Description |
|--------|------|-------------|
| POST | `/answer` | Entry point. Speaks the main menu inside a `<Gather>`; hangs up politely on no input. |
| POST | `/ivr-main-choice` | Logs the digit against a department and `<Redirect>`s to the matching branch. Unknown digits return to `/answer`. |
| POST | `/ivr-sales` | Sales sub-menu. |
| POST | `/ivr-sales-choice` | Routes the sales digit: pricing answer, demo message, or `<Dial>` to the sales number. |
| POST | `/ivr-support` | Technical support sub-menu. |
| POST | `/ivr-support-choice` | Routes the support digit: API answer plus a nested `<Gather>`, `<Dial>` to a network engineer, or an account-access answer. |
| POST | `/ivr-support-ticket` | Confirms a high-priority ticket, or returns to the support menu. |
| POST | `/ivr-billing` | Billing sub-menu. |
| POST | `/ivr-billing-choice` | Routes the billing digit: balance answer, `<Dial>` to billing, or invoice answer. |
| POST | `/ivr-account` | Account management sub-menu. |
| POST | `/ivr-account-choice` | Routes the account digit: plan upgrade with `<Dial>`, profile answer, or the cancellation `<Gather>`. |
| POST | `/ivr-account-cancel-confirm` | Accepts the cancellation and hangs up, or `<Dial>`s a retention specialist. |
| POST | `/ivr-operator` | Straight `<Dial>` to the operator number; hangs up if unanswered. |
| POST | `/dial-complete` | `action` URL on every `<Dial>`. Records `DialStatus` against the call log, says goodbye, hangs up. Carries `?dept=` as a query parameter. |
| POST | `/hangup` | Call-ended webhook. Logs the `CallUUID` and returns plain `OK`. |

### Management API — returns JSON

| Method | Path | Description |
|--------|------|-------------|
| GET | `/config` | All five departments with their id, name, transfer number, and enabled flag. |
| PUT | `/config/department/{dept_id}` | Updates `number`, `enabled`, and/or `name` for one department. Returns `404` for an unknown id. |
| GET | `/call-logs` | Full call history, newest first: log id, call UUID, caller number, digit, department, dial status, timestamp. |
| GET | `/call-logs/analytics` | `total_calls` plus a per-department count and percentage, sorted by volume. |
| GET | `/health` | Liveness probe. Returns the resolved `base_url`. |

### Webhook fields consumed

Vobiz posts these as form fields; the server reads them with `form.get`.

| Field | Read by | Used for |
|-------|---------|----------|
| `CallUUID` | `/answer`, `/ivr-main-choice`, `/dial-complete`, `/hangup` | Correlating every log entry and dial outcome to one call. |
| `From` | `/answer`, `/ivr-main-choice` | The caller's number, stored on the call log entry. |
| `Digits` | every `*-choice` handler, `/ivr-support-ticket`, `/ivr-account-cancel-confirm` | The DTMF key that was pressed. |
| `DialStatus` | `/dial-complete` | Outcome of the bridged leg, written back to the matching log entry. |

## Vobiz XML elements used

| Element | Attributes used here | What it does in this flow |
|---------|----------------------|---------------------------|
| `<Response>` | — | Root element of every document returned to Vobiz. |
| `<Gather>` | `action`, `method`, `inputType="dtmf"`, `numDigits="1"`, `executionTimeout` | Speaks its children and waits for one keypress, then POSTs `Digits` to `action`. Menus use `executionTimeout="10"`; the two confirmation prompts use `8`. |
| `<Speak>` | `voice="WOMAN"`, `language="en-US"` | Text to speech. Used both for menu prompts inside `<Gather>` and for the spoken self-service answers. |
| `<Redirect>` | `method="POST"` | Hands control to another URL on this server. Drives every sub-menu entry, every "return to menu", and the invalid-digit replay. |
| `<Dial>` | `action`, `method`, `timeout="30"`, `timeLimit="600"`, `callerId` | Bridges the caller to a department. Rings for 30 seconds, caps the conversation at 10 minutes, and presents `FROM_NUMBER` as the caller ID. |
| `<Number>` | — | Child of `<Dial>` carrying the destination E.164 number, taken from `MenuConfig` with `FROM_NUMBER` as fallback. |
| `<Hangup/>` | — | Ends the call. Used after the demo message, the ticket confirmation, the cancellation confirmation, the operator fallback, and the goodbye in `/dial-complete`. |

Two behaviors are worth internalizing, because the whole flow depends on them.
Elements placed *after* a `<Gather>` execute only when the gather collects
nothing — that is how "we did not receive your input" and the automatic menu
replay work. Elements placed *after* a `<Dial>` execute only when the bridge
does not connect — that is how every "our team is currently unavailable" message
is reached.
