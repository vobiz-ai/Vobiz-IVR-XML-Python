# Vobiz XML — Multi-Level IVR Menu

A four-department, two-tier Interactive Voice Response menu built on the Vobiz voice XML API, where callers navigate with keypad (DTMF) input and are transferred to a live agent on request.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.128-009688.svg)](https://fastapi.tiangolo.com/)
[![Docs](https://img.shields.io/badge/Docs-docs.vobiz.ai-6E56CF.svg)](https://docs.vobiz.ai)

## Overview

An IVR is the front door to a support line. It answers every inbound call
instantly, asks the caller what they need, and routes them to the right team —
without a receptionist in the middle. This repository is a complete, working
example of that pattern on Vobiz: a FastAPI server that answers a call, speaks a
menu, reads the digit the caller presses, and either speaks an answer or bridges
the caller to a department's phone number.

Vobiz drives the call by fetching XML from your server. When a call arrives on
your Vobiz number, Vobiz sends a POST to your **Answer URL**; your server
replies with a `<Response>` document describing what should happen next — speak
this, collect a digit, redirect there, dial that number. Each caller keypress
comes back as another POST, and your server answers with the next document. The
call flow therefore lives entirely in your application code, in plain Python,
and you can change it without touching any telephony configuration.

The menu here is two tiers deep and covers four departments — Sales, Technical
Support, Billing, and Account Management — plus a zero-key straight-to-operator
path. Some leaves simply speak an answer and return the caller to the menu;
others bridge the call to a real number with `<Dial>` and fall through to a
polite "please call back" message if nobody picks up. Cancellation requests get
a confirmation step, and support tickets can be raised without an agent.

Alongside the telephony webhooks the server exposes a small management API of
its own: department transfer numbers can be changed at runtime over HTTP, every
digit press is logged with the caller's number and call UUID, and a simple
analytics endpoint reports which menu options are used most. By the end of the
setup below you will have a live phone number that answers, speaks, routes, and
records what callers chose.

## What you can build with it

- **A support hotline for a small team** — one published number, with sales,
  support, and billing enquiries routed to different mobiles or desk phones.
- **An after-hours answering line** — spoken self-service answers for the most
  common questions (pricing, balance, invoices, password resets) so simple calls
  never need a human.
- **A department directory for a distributed company** — transfer numbers are
  changed over the management API, so on-call rotations can be swapped without a
  redeploy or a call to your telephony provider.
- **A deflection funnel before a ticket is raised** — the support branch reads
  out the documentation URL first and only escalates to a high-priority ticket
  when the caller explicitly asks for one.
- **A retention step on cancellation calls** — callers asking to cancel are
  offered a retention specialist before the request is accepted.
- **A menu-analytics probe** — publish the number, let real callers use it, then
  read `/call-logs/analytics` to see which options actually matter before you
  invest in building them out.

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
| `LICENSE` | MIT licence text. |

Two module-level names carry the runtime wiring. `BASE_URL` is resolved once in
`main()` — from `PUBLIC_URL` if set, otherwise from the ngrok tunnel — and every
`action` and `<Redirect>` URL in the XML is built from it. `menu` is the single
`MenuConfig` instance, seeded so that every department's transfer number starts
out as `FROM_NUMBER` until you change it over the management API.

## Prerequisites

- A **Vobiz account** with an inbound-capable number (DID). Sign up at
  [vobiz.ai](https://vobiz.ai).
- **Python 3.9 or newer.** `server.py` and `menu_config.py` use built-in generic
  annotations such as `list[dict]` and `dict[str, int]` in evaluated positions.
- **pip** and, recommended, a virtual environment.
- A **publicly reachable HTTPS URL** for your server. Vobiz has to reach it to
  fetch XML. Locally, the bundled pyngrok integration creates one for you; you
  will want an [ngrok](https://ngrok.com) account for a stable session. On a
  server with a public address, set `PUBLIC_URL` instead and no tunnel is used.
- **At least one destination number** you can answer, to test the `<Dial>`
  transfer paths.

## Setup

1. **Clone the repository and enter it.**

   ```bash
   git clone https://github.com/vobiz-ai/Vobiz-IVR-XML-Python.git
   cd Vobiz-IVR-XML-Python
   ```

2. **Create and activate a virtual environment.**

   ```bash
   python3 -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. **Install the dependencies.**

   ```bash
   pip install -r requirements.txt
   ```

4. **Create your configuration file.**

   ```bash
   cp .env.example .env
   ```

5. **Fill in `.env`.** Set `FROM_NUMBER` to your Vobiz DID in E.164 format —
   it is used as the `callerId` on every transfer. Leave `PUBLIC_URL` empty to
   use ngrok locally, or set it to your server's public address in production.

6. **Make the variables visible to the process.** `server.py` calls
   `load_dotenv(dotenv_path="../../.env")`, so a `.env` in the repository root
   is not picked up automatically. Either export the variables in your shell,
   or point the loader at the local file:

   ```bash
   set -a && source .env && set +a
   ```

7. **Start the server** (see [Running it](#running-it)) and copy the Answer URL
   it prints.

8. **Point your Vobiz number at the server.** In the Vobiz console, create an
   application with the printed **Answer URL** (`POST`) and **Hangup URL**
   (`POST`), then assign your DID to that application. See the
   [Vobiz XML documentation](https://docs.vobiz.ai) for the console walkthrough.

9. **Set the real transfer numbers.** Every department starts out pointing at
   `FROM_NUMBER`. Update each one you intend to use:

   ```bash
   curl -X PUT http://localhost:8000/config/department/sales \
     -H 'Content-Type: application/json' \
     -d '{"number": "+15550003333"}'
   ```

## Configuration

Every variable `server.py` reads with `os.getenv`:

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `FROM_NUMBER` | Yes | *(empty)* | Your Vobiz DID in E.164 format. Used as the `callerId` attribute on every `<Dial>`, and as the initial transfer number for all five departments. |
| `HTTP_PORT` | No | `8000` | Port uvicorn binds on. Also the port ngrok tunnels to. |
| `PUBLIC_URL` | No | *(empty)* | Public base URL of this server. When set, ngrok is skipped entirely and every callback URL is built from this value. Trailing slashes are stripped. |
| `NGROK_AUTH_TOKEN` | No | *(empty)* | ngrok auth token. When blank, pyngrok falls back to any token already in your system ngrok configuration. |

`.env.example` also carries `VOBIZ_AUTH_ID` and `VOBIZ_AUTH_TOKEN` placeholders.
Those are your Vobiz API credentials, used when signing in to the console and
when calling the REST API; this example is driven purely by inbound webhooks and
does not read them at runtime.

Department transfer numbers are **not** environment variables. They live in
`MenuConfig`, start as `FROM_NUMBER`, and are changed at runtime:

| Department ID | Name | Reached by |
|---------------|------|------------|
| `sales` | Sales | Main menu `1` → sub-menu `3` |
| `support` | Technical Support | Main menu `2` → sub-menu `2` |
| `billing` | Billing | Main menu `3` → sub-menu `2` |
| `account` | Account Management | Main menu `4` → sub-menu `1`, or cancel-confirm `2` |
| `operator` | Operator | Main menu `0` |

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

Two behaviours are worth internalising, because the whole flow depends on them.
Elements placed *after* a `<Gather>` execute only when the gather collects
nothing — that is how "we did not receive your input" and the automatic menu
replay work. Elements placed *after* a `<Dial>` execute only when the bridge
does not connect — that is how every "our team is currently unavailable" message
is reached.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Server starts but `FROM_NUMBER` is empty and transfers dial nothing | `load_dotenv(dotenv_path="../../.env")` looks two directories *above* the repository, so a `.env` in the project root is never read | Export the variables into the process — `set -a && source .env && set +a` — or change the path in `server.py` to `.env` |
| Every department transfer rings your own Vobiz number | `MenuConfig` is constructed with `default_operator_number=FROM_NUMBER`, so all five departments start pointing at your DID | `PUT /config/department/{dept_id}` with the real `number` for each department you use |
| Vobiz reports the Answer URL is unreachable after a restart | ngrok issues a new random hostname on each run, and `BASE_URL` is captured once in `main()` | Re-paste the printed Answer URL into the Vobiz application, or set `PUBLIC_URL` so the base URL is stable |
| Caller immediately hears "We did not receive your input" | The `<Gather executionTimeout="10">` elapsed with no DTMF — the keypress never reached Vobiz | Confirm the handset and carrier send RFC 2833 DTMF, press firmly during the prompt, or raise `executionTimeout` |
| A transfer drops straight to "our team is currently unavailable" | The elements after `<Dial>` run only when the bridge fails: the destination did not answer within `timeout="30"`, or `<Number>` was rendered empty because both the department number and `FROM_NUMBER` are unset | Set a reachable department number, verify `FROM_NUMBER`, and check the `Dial complete — dept=…, status=…` log line for the reason |
| `/call-logs` returns `[]` right after a restart | The log is a plain Python list inside the `MenuConfig` instance and lives only in the process | Expected for this example; persist to a database if you need history across restarts (see Roadmap) |
| Pressing an unmapped digit appears to do nothing | `routes.get(digit, f"{BASE_URL}/answer")` and each sub-menu's `else` branch silently replay the current menu | Working as designed; add an "invalid selection" `<Speak>` before the `<Redirect>` if you want explicit feedback |
| `dial_status` stays `null` on every log entry | `/dial-complete` is the `action` URL of `<Dial>` and must be publicly reachable for Vobiz to POST the outcome | Ensure the tunnel or `PUBLIC_URL` is correct and that nothing blocks POSTs to `/dial-complete` |
| `pyngrok` fails at startup | `NGROK_AUTH_TOKEN` is blank and no token exists in the system ngrok configuration | Set `NGROK_AUTH_TOKEN` in the environment, run `ngrok config add-authtoken …`, or set `PUBLIC_URL` to skip tunnelling |
| `422 Unprocessable Entity` on the webhooks | `python-multipart` is missing, so FastAPI cannot parse Vobiz's form-encoded POST bodies | `pip install -r requirements.txt` — it is pinned there |

## Security notes

- **The management API is unauthenticated.** `/config`, `/call-logs`, and
  `/call-logs/analytics` have no auth check, and the call log contains caller
  phone numbers — personal data in most jurisdictions. uvicorn binds
  `0.0.0.0`, so on a public host these are reachable from the internet. Put them
  behind a reverse proxy, a firewall rule, or an auth dependency before
  deploying anywhere shared.
- **Webhook payloads are trusted as received.** The handlers do not verify that
  a request genuinely came from Vobiz. Anyone who learns your `BASE_URL` can
  POST to `/ivr-main-choice` and write entries into the call log. Restrict
  inbound traffic to Vobiz's addresses, or add a shared-secret path segment.
- **The ngrok URL is public.** While the tunnel is up, anyone with the URL can
  reach every route. Treat it as a development convenience, not a deployment.
- **Keep credentials out of the repository.** `.env` is already in `.gitignore`
  along with `*.pem`, `*.key`, and `ngrok.yml`. Commit `.env.example` only.
- **`callerId` is your own DID.** Transfers present `FROM_NUMBER`, not the
  original caller's number, so the answering agent sees your line rather than
  the customer's.

## Roadmap

> Planned improvements to this example. Ideas and pull requests are welcome —
> open an issue to discuss anything here.

- [ ] Persist departments and call logs to a database. `MenuConfig` keeps both in
      Python lists and dicts, so a restart resets transfer numbers to
      `FROM_NUMBER` and empties the history.
- [ ] Honour the `enabled` flag when routing. It is stored on `Department` and
      settable over `PUT /config/department/{dept_id}`, but the menu handlers do
      not yet consult it before dialling.
- [ ] Add business-hours routing. Several prompts state Monday to Friday, 9am to
      6pm; a real schedule check could pick an out-of-hours branch instead of
      dialling a number nobody will answer.
- [ ] Support multiple languages. Every `<Speak>` is hardcoded to
      `language="en-US"`; a language-selection step plus per-locale prompt
      strings would let one number serve several regions.
- [ ] Authenticate the management endpoints and add pagination and date
      filtering to `/call-logs`.
- [ ] Add an automated test suite. There are no tests today; FastAPI's
      `TestClient` plus XML assertions would cover every digit path cheaply.
- [ ] Offer voicemail or a callback queue when a `<Dial>` falls through, instead
      of only speaking an apology and returning to the menu.

## Contributing

Issues and pull requests are welcome. If you are proposing a change to the call
flow, please describe the caller-facing behaviour before and after.

Before opening a PR:

```bash
pip install -r requirements.txt
python -m compileall server.py menu_config.py     # syntax check
python server.py                                  # then walk the menu end to end
```

Keep XML documents valid and well-formed, keep new configuration in `.env.example`
with a placeholder value, and never commit a real `.env`, credential, or
subscriber phone number.

## License

Released under the [MIT License](./LICENSE) © Vobiz.

MIT is permissive: you may use, modify, and redistribute this code, including in
closed-source commercial products, provided the copyright notice and licence text
are retained. There is no warranty. If your organisation needs a different
licensing arrangement, contact [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

## Built by Team Vobiz

[Vobiz](https://vobiz.ai) is a programmable voice and SIP-trunking platform for
voice APIs, SIP trunking, and AI voice agents. This repository is built and
maintained by the Vobiz team.

**Maintainer:** Piyush Sahoo — [piyush@vobiz.ai](mailto:piyush@vobiz.ai) · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)

Questions, or want to talk through an integration? Open an issue on this repo,
or reach out directly at [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

**Useful links:** [Docs](https://docs.vobiz.ai) · [API reference](https://docs.vobiz.ai/api-reference) · [Sign up](https://vobiz.ai)
