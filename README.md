# Multi-level IVR menu with VobizXML and Python

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-ivr-xml-python)

Run a company phone menu on Vobiz: callers press keys to reach sales, support, billing, account management or an operator, and you change the transfer numbers through an API while it runs.

**Built with:** Python, VobizXML `<Gather>`, `<Speak>`, `<Redirect>`, `<Dial>` and `<Hangup>`, FastAPI

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="A caller dials your number, Vobiz fetches the menu from your server, sends each key press back, and your server answers, routes or transfers the call.">
</picture>

1. A caller dials your number and presses keys.
2. The phone network delivers the call to Vobiz.
3. Vobiz fetches `/answer`, then posts each key press (Digits) to the matching choice handler.
4. Your server returns the next menu in a `<Gather>`, a spoken answer, or a `<Redirect>` to another branch.
5. For a transfer, it returns `<Dial>` to the department's number, with your DID as `callerId`, and `/dial-complete` records the result.
6. The phone network rings the phone.

| Key | Goes to | Options there |
|---|---|---|
| `1` | Sales | `1` products and pricing, `2` request a demo, `3` talk to sales, `9` back |
| `2` | Technical Support | `1` API issues (offers a ticket), `2` call quality (transfer), `3` account access, `9` back |
| `3` | Billing | `1` balance, `2` payment issues (transfer), `3` invoice and GST, `9` back |
| `4` | Account Management | `1` upgrade plan (transfer), `2` update details, `3` cancel (asks to confirm), `9` back |
| `0` | Operator | Transfers straight away |
| `9` | Repeat the menu | |

## Before you start

- Python 3.9 or newer.
- A Vobiz account with a phone number (DID).
- A public HTTPS URL for your server. Locally, the app opens an [ngrok](https://ngrok.com) tunnel for you; in production, set `PUBLIC_URL`.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Vobiz-IVR-XML-Python.git
cd Vobiz-IVR-XML-Python
```

### 2. Install the dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Leave `PUBLIC_URL` empty to use ngrok locally.

### 4. Start the server

```bash
python server.py
```

The banner prints the server's public URL, including the **Answer URL** and **Hangup URL**.

### 5. In the Vobiz console: point your number at the server

Create a [voice application](https://console.vobiz.ai/app/voice/applications) with the printed **Answer URL** and **Hangup URL**, both `POST`, then attach your number to it.

### 6. Set the transfer numbers

Every department starts out pointing at `FROM_NUMBER`. Set the ones you use:

```bash
curl -X PUT http://localhost:8000/config/department/sales \
  -H 'Content-Type: application/json' \
  -d '{"number": "+91XXXXXXXXXX"}'
```

### 7. Test it

Call your number: you hear the main menu, and each key press logs a line such as `Main choice digit=1 dept=sales`. Then read back what callers did with `GET /call-logs` and `GET /call-logs/analytics`.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `FROM_NUMBER` | Yes | Empty | Your Vobiz number: the `callerId` on every transfer, and the starting transfer number for every department. |
| `HTTP_PORT` | No | `8000` | Port the server listens on, and the port ngrok tunnels to. |
| `PUBLIC_URL` | No | Empty | Your server's public HTTPS URL. When set, ngrok is skipped and every callback URL is built from it. |
| `NGROK_AUTH_TOKEN` | No | Empty | ngrok auth token for local development. Without it, ngrok opens a short-lived anonymous tunnel. |

Department transfer numbers aren't environment variables: change them with `PUT /config/department/{dept_id}`. The app only answers webhooks, so it doesn't need your Auth ID or Auth Token.

## Endpoints

Vobiz calls `/answer` (the **Answer URL**), the `/ivr-*` menu and choice routes, `/dial-complete` after every transfer, and `/hangup` (the **Hangup URL**). Your app uses these:

| Method | Path | Description |
|---|---|---|
| GET | `/config` | Every department, with its transfer number and whether it's enabled. |
| PUT | `/config/department/{dept_id}` | Change a department's `number`, `enabled` or `name`. |
| GET | `/call-logs` | Call history, newest first. |
| GET | `/call-logs/analytics` | Calls per department, sorted by volume. |
| GET | `/health` | Health check. |

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Server starts but `FROM_NUMBER` is empty and transfers dial nothing | No `.env` was created beside `server.py`, or `FROM_NUMBER` is still blank in it | Copy `.env.example` to `.env` next to `server.py` and set `FROM_NUMBER`, or export it — `set -a && source .env && set +a` |
| Every department transfer rings your own Vobiz number | `MenuConfig` is constructed with `default_operator_number=FROM_NUMBER`, so all five departments start pointing at your DID | `PUT /config/department/{dept_id}` with the real `number` for each department you use |
| Vobiz reports the Answer URL is unreachable after a restart | ngrok issues a new random hostname on each run, and `BASE_URL` is captured once in `main()` | Re-paste the printed Answer URL into the Vobiz application, or set `PUBLIC_URL` so the base URL is stable |
| Caller immediately hears "We did not receive your input" | The `<Gather executionTimeout="10">` elapsed with no DTMF — the keypress never reached Vobiz | Confirm the handset and carrier send RFC 2833 DTMF, press firmly during the prompt, or raise `executionTimeout` |
| A transfer drops straight to "our team is currently unavailable" | The elements after `<Dial>` run only when the bridge fails: the destination did not answer within `timeout="30"`, or `<Number>` was rendered empty because both the department number and `FROM_NUMBER` are unset | Set a reachable department number, verify `FROM_NUMBER`, and check the `Dial complete — dept=…, status=…` log line for the reason |
| `/call-logs` returns `[]` right after a restart | The log is a plain Python list inside the `MenuConfig` instance and lives only in the process | Expected for this example; persist to a database if you need history across restarts |
| Pressing an unmapped digit appears to do nothing | `routes.get(digit, f"{BASE_URL}/answer")` and each sub-menu's `else` branch silently replay the current menu | Working as designed; add an "invalid selection" `<Speak>` before the `<Redirect>` if you want explicit feedback |
| `dial_status` stays `null` on every log entry | `/dial-complete` is the `action` URL of `<Dial>` and must be publicly reachable for Vobiz to POST the outcome | Ensure the tunnel or `PUBLIC_URL` is correct and that nothing blocks POSTs to `/dial-complete` |
| `pyngrok` fails at startup | `NGROK_AUTH_TOKEN` is blank and no token exists in the system ngrok configuration | Set `NGROK_AUTH_TOKEN` in the environment, run `ngrok config add-authtoken …`, or set `PUBLIC_URL` to skip tunneling |
| `422 Unprocessable Entity` on the webhooks | `python-multipart` is missing, so FastAPI cannot parse Vobiz's form-encoded POST bodies | `pip install -r requirements.txt` — it is pinned there |

## Before you go to production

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

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-ivr-xml-python)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Call queue with hold music and voicemail](https://github.com/vobiz-ai/Vobiz-Call-Queue-XML-Python): hold callers in a queue until an agent answers.
- [LiveKit IVR agent with keypad and voice input](https://github.com/vobiz-ai/Vobiz-Livekit-IVR-DTMF-Example): a menu callers can also drive by voice, with an AI agent.
- [Gather XML element: collect digits or speech](https://www.vobiz.ai/docs/xml/gather): every `<Gather>` attribute.
- [Dial XML element: connect the call to others](https://www.vobiz.ai/docs/xml/dial): every `<Dial>` attribute.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Vobiz-IVR-XML-Python/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
