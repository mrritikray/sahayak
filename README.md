# SAHAYAK

**Connected medicine reminders and family check-ins.**

SAHAYAK is a local care-coordination prototype that helps families follow up on medicine reminders. Its demo mode simulates WhatsApp messages and records patient replies, escalation, and history without contacting real people.

`Python` · `Flask` · `SQLite` · `Twilio integration`

## The problem

When someone needs a regular reminder, their family may not know whether a dose has been confirmed. SAHAYAK explores a way to make that follow-up visible, while distinguishing confirmed replies from missing responses.

## Core workflow

1. A family member creates a patient profile and medicine schedule.
2. A scheduled reminder is generated.
3. The patient can confirm, respond that they have not yet taken it, or request a follow-up.
4. An unresolved reminder can trigger an alert for the authorized family contact.
5. The dashboard displays recorded activity and response history.

## Features

- Medicine schedules, multiple reminder times and daily well-being check-ins.
- Demo message simulator, response auditing and family escalation.
- Dashboard, CSV history, and local private prescription uploads.
- Signature-validated webhook and Twilio adapter, covered by mocked tests.

## Try the local demo (Windows PowerShell)

Requires Python 3.12 and Git.

```powershell
git clone https://github.com/mrritikray/sahayak.git
cd sahayak
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m flask --app app init-db
.\.venv\Scripts\python.exe app.py
```

Open **http://127.0.0.1:5000**. The default demo mode needs no WhatsApp credentials. To run the scheduled worker in a second terminal from the same directory:

```powershell
.\.venv\Scripts\python.exe -m flask --app app worker
```

The fictional demonstration account and full walkthrough are in the [detailed setup guide](docs/DETAILED-SETUP.md#4-your-five-minute-hackathon-demonstration).

## Verification and limitations

The repository records **135 passing automated tests** in [TEST_RESULTS.txt](TEST_RESULTS.txt). See [VERIFICATION.md](VERIFICATION.md) and [browser results](BROWSER_RESULTS.txt) for the original verification evidence. These are recorded results, not a new live test.

Real phone-to-phone WhatsApp delivery has not been verified. Use only fictional data and local demo mode. No reply means **unconfirmed**, not that a dose was medically proven to be missed. The app does not diagnose, recommend medication, or provide emergency monitoring; it is not production healthcare software.

[Full setup, migration, configuration and troubleshooting](docs/DETAILED-SETUP.md)

See also the [JavaScript/Node.js implementation](https://github.com/mrritikray/sahayak01).
