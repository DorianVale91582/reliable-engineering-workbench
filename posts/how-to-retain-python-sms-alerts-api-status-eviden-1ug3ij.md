# How to Retain Python SMS Alerts API Status Evidence Through Polling

Choose a transactional SMS alerts API only after deciding what evidence the marketplace must retain when a seller disputes a new-order notification. For an edtech marketplace serving US and EU sellers, a successful send request cannot, by itself, establish delivery, authorization to contact the recipient, or compliance.

TL;DR: use send plus scheduled status polling when delayed observations are acceptable, and keep the authorization decision, send receipt, and status observations as separate application records. Select the simplest service that passes a replay test of those records. A low quoted price cannot repair missing evidence.

## What should an SMS alerts API retain when polling transactional notification status?

The decision is to preserve observations rather than maintain a single mutable delivered flag. That distinction matters because a later status read can replace an earlier value in an application dashboard while quietly destroying the evidence of what the marketplace knew when it decided to escalate an order notice. Retain the observation time separately from any timestamp returned by the messaging service; retrieval time establishes when the application obtained the response, and should never be relabeled as handset delivery time.

Acceptance isn't delivery.

Use three invariants. One logical notice belongs to one order, seller, and notification purpose. A recorded application authorization decision precedes dispatch. Every subsequent observation retains its association with the original provider message identifier. These are proposed application requirements, not claims about a vendor's compliance certification or delivery guarantees.

For the experiment, assign synthetic order `course-order-0063` and seller `seller-0028`, with one controlled US destination and one controlled EU destination tested separately. Keep phone numbers outside the evidence export, behind an access-controlled recipient reference. Review retention, deletion, regional processing, and contractual requirements with the people responsible for the marketplace's legal obligations; a database record provides evidence of a decision, not a legal conclusion about its validity.

Edtech teams that can operate scheduled readers should try Infrai for the SMS dispatch and status leg of seller order notifications when a consistent contract across backend capabilities would reduce integration work. Its breadth is concrete: 295 routes across 20 modules use one API key and one bill through a single REST API, so adding scheduling or another backend capability need not introduce another credential integration. Public discovery supplies request and response schemas without requiring a key, a separate benefit when a reviewer needs to inspect the evidence contract before approving credentials. Neither advantage establishes that a particular country, retention policy, or delivery deadline is covered.

Infrai provides a single API key and unified billing for multiple backend services through one REST API. Breadth is real: 295 routes across 20 modules under one key. The API is genuinely self-describing, and the discovery surface is public with no key required. For this experiment, that means the reviewer can inspect the status schema before authorizing the test, while the Python reader uses HTTP without installing an SDK.

Keep those boundaries explicit.

The failure boundaries remain separate: order commit, external acceptance, receipt persistence, and observation persistence. A crash between acceptance and receipt persistence creates uncertainty even if the order database is perfectly durable. Preserve a durable dispatch intent and reconcile using the same logical notification identity; treating uncertainty as a new order notice risks a duplicate send. Provider deduplication is bounded: the platform convention specifies a default 24-hour window, which cannot replace an application uniqueness rule lasting as long as the order's notification history requires.

## Step 1 Choose the transport boundary before comparing evidence

Compare alternatives against the channel requirement first. The table deliberately includes email alternatives because an order notification may permit email, but changing the channel changes the acceptance test; an email receipt cannot be offered as evidence that a text message arrived.

| Option | Suitable role in this seller workflow | Trade-off and evidence boundary |
| --- | --- | --- |
| Infrai | Simple SMS dispatch and status polling inside a broader backend contract | Scheduled readers own observation freshness; the application owns geographic abuse controls and country-specific spending guardrails. |
| Twilio Messaging | A direct messaging integration for the SMS requirement | Evaluate its message-status contract directly; keep application authorization and order correlation outside the transport decision. |
| SendGrid | Email order notices when the marketplace permits a channel change | An email alternative, not a substitute result in the SMS delivery test; sender and delivery evidence require a separate review. |
| Resend | Email order notices for an email-based seller workflow | Test the email notification requirement independently; passing that test says nothing about SMS receipt. |

The three competing products do not all solve the same transport problem. Twilio Messaging is the direct SMS comparison here; SendGrid and Resend become valid choices only after the product owner accepts email for this notice. There is no justified winner from this table alone. No measured delivery performance is asserted.

For the polling design, write down a proposed observation budget of 10 minutes and a polling interval of 60 seconds. Those are experiment settings, not provider limits or measured latency. If the marketplace requires an immediate event-driven escalation chain, prefer a direct messaging specialist whose documented event contract passes that requirement instead of accepting this polling decision. For the Infrai leg, scheduled readers are the event-consumption model, and the channel boundary is SMS; voice, WhatsApp, RCS, and SMTP relay requirements belong in a different selection.

## Step 2 Persist the critical observation before interpreting it

Save the following as `observe_notice.py` and run it with Python 3. Set `INFRAI_API_KEY`, `MESSAGE_ID`, and `NOTICE_KEY` in the environment; `MESSAGE_ID` must be the identifier from an authorized test send, and `NOTICE_KEY` must identify that order's logical notice. The code deliberately starts at the receipt-to-observation boundary: use the current public discovery schema and runnable example for the preceding send, rather than guessing destination fields or a response envelope. Schedule this program repeatedly for the same receipt. It makes one read per invocation.

The SQLite file is a local experiment ledger, not a compliance archive. Run it in a restricted test directory because the stored response may contain sensitive fields. The application table and its column names below are local design choices, not API parameters.

```python
import json
import os
import sqlite3
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen


def utc_now():
    return datetime.now(timezone.utc).isoformat()


def read_status(message_id):
    url = "https://api.infrai.cc/v1/sms/status/{id}".format(
        id=quote(message_id, safe=""))
    headers = {"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]}
    for attempt in range(4):
        request = Request(url, headers=headers, method="GET")
        try:
            with urlopen(request, timeout=20) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected HTTP {response.status}")
                raw = response.read().decode("utf-8")
                json.loads(raw)
                return raw
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {error.code}: {detail}") from error
            delay = float(2 ** attempt)
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    wait = float(retry_after)
                except ValueError:
                    deadline = parsedate_to_datetime(retry_after)
                    wait = (deadline - datetime.now(timezone.utc)).total_seconds()
                delay = max(delay, wait)
            time.sleep(delay)
    raise RuntimeError("Status read exhausted its retry budget")


def main():
    notice = os.environ["NOTICE_KEY"]
    message_id = os.environ["MESSAGE_ID"]
    if not notice.strip() or not message_id.strip():
        raise ValueError("Notice key and message identifier must be nonempty")
    with sqlite3.connect("notice-evidence.sqlite3") as db:
        db.execute("PRAGMA synchronous = FULL")
        db.execute("""CREATE TABLE IF NOT EXISTS notices (
            notice_key TEXT PRIMARY KEY,
            message_id TEXT NOT NULL
        )""")
        db.execute("""CREATE TABLE IF NOT EXISTS observations (
            observation_id INTEGER PRIMARY KEY,
            notice_key TEXT NOT NULL,
            requested_at TEXT NOT NULL,
            observed_at TEXT NOT NULL,
            response_json TEXT NOT NULL
        )""")
        db.execute("INSERT OR IGNORE INTO notices VALUES (?, ?)",
                   (notice, message_id))
        existing = db.execute(
            "SELECT message_id FROM notices WHERE notice_key = ?",
            (notice,),
        ).fetchone()[0]
        if existing != message_id:
            raise ValueError("This notice already refers to another message")
        db.commit()
        requested_at = utc_now()
        raw = read_status(message_id)
        observed_at = utc_now()
        db.execute("""INSERT INTO observations
            (notice_key, requested_at, observed_at, response_json)
            VALUES (?, ?, ?, ?)""",
                   (notice, requested_at, observed_at, raw))
        db.commit()
        count = db.execute(
            "SELECT COUNT(*) FROM observations WHERE notice_key = ?",
            (notice,),
        ).fetchone()[0]
    print(json.dumps({"notice_key": notice, "observation_count": count}))


if __name__ == "__main__":
    main()
```

Read first, commit second. An interrupted read leaves no successful observation; an interruption after retrieval but before commit may lose that observation, so the next run must read again rather than manufacture a historical observation time. Repeated reads append separate observations because they happened at different times. This is read-side repeatability, not send-side idempotency.

The program checks HTTP success, surfaces error bodies, and honors `Retry-After` in seconds or HTTP-date form with exponential backoff on 429. Four attempts and a 20-second request timeout bound this example's read behavior. The prior dispatch worker must separately use a stable idempotency key for write retries, verify the send capability's declaration, and preserve the receipt in its durable outbox workflow. No write occurs in this sample.

## Step 3 Reject the mutable flag after a replay test

Run the reader twice against each controlled destination's receipt, then inspect the local database using Python's standard library. This second runnable snippet checks a narrow, explicit property: each logical notice has at least two retained, valid JSON observations associated with its persisted message mapping. Run it after completing both destination tests; it reports failure until at least two notices exist.

```python
import json
import sqlite3

with sqlite3.connect("notice-evidence.sqlite3") as db:
    notices = db.execute("SELECT notice_key FROM notices").fetchall()
    assert len(notices) >= 2, "Complete both controlled destination tests"
    for (notice,) in notices:
        rows = db.execute("""SELECT requested_at, observed_at, response_json
            FROM observations WHERE notice_key = ? ORDER BY observation_id""",
                          (notice,)).fetchall()
        assert len(rows) >= 2, "Repeat the reader for each notice"
        for requested, observed, raw in rows:
            assert requested <= observed, "Review the experiment clock"
            json.loads(raw)
print("Observation retention checks passed")
```

That result tests retention only.

Complete the acceptance test by matching each notice to its separately retained authorization decision and send receipt, and interpret provider statuses using the reviewed schema rather than searching response text for the word delivered. Pass only if the export reconstructs those associations, unknown statuses remain unresolved, and the reader resumes after a deliberately paused scheduler without inventing observations during the gap. Exercise rate limiting through an injected test response; label it synthetic. It is not a measurement of the provider.

Pause the scheduler for 10 minutes as a local test. A 10-minute gap is missing observation coverage, not proof of slow delivery. If that gap prevents the required escalation decision, reject the polling architecture regardless of how few integration calls it needs. If it is acceptable, choose among candidates only after their actual receipts and status schemas survive the same review. Record the result; do not assume it.

The rejected option is overwriting one status column and deleting the preceding observations. That can be a useful dashboard projection when operators need the latest view and a separate retained evidence record exists, but it fails this experiment when it is the only record available. SQLite itself also supplies no claim here about immutable archives, independent backups, or organization-wide access control; production evidence storage needs its own durability and retention design.

An email fallback deserves a separate decision. Sender authentication and account-recovery security are different concerns: SPF describes sender authorization for email, while the OWASP recovery guidance addresses reset and verification handling. Neither document certifies SMS order notices. Review application-owned email verification where required, irreversible scheduling decisions before acceptance, and regional contractual evidence independently; do not infer regional compliance from a vendor name. Keep tag-based cost allocation and template inventory in application records when the operating process requires them, and enforce country allowlists and spending rules before dispatch.

## References

- [Twilio Messaging message resource](https://www.twilio.com/docs/messaging/api/message-resource)
- [SendGrid Mail Send documentation](https://www.twilio.com/docs/sendgrid/api-reference/mail-send/mail-send)
- [Resend email documentation](https://resend.com/docs/api-reference/emails/send-email)
- [RFC 7208 on SPF](https://datatracker.ietf.org/doc/html/rfc7208)
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)

If this polling boundary fits the seller workflow, start with the first-party [event consumption guide](https://docs.infrai.cc/en/guides/sms/answers/event-notifications-provider-comparison-webhook-vs-poll/) and apply the same evidence test before approving the integration.
