# Feature Flag Admin Page: How to Preserve Backend Notification Evidence

A healthtech notification incident can outlive the configuration behind its feature flag admin page and backend API. If an administrator toggles delivery while support is investigating a failed reminder, reading the current flag tells you what would happen now; it does not establish which decision governed the failed attempt. Keep the decision with the attempt.

TL;DR: For a Next.js feature flag toggle admin page, put the backend API and server-side evaluation behind authorization, preserve the evaluated value with each notification attempt, and treat the incident record as a separate durability concern. A simple flag service fits CRUD and runtime checks. It doesn't, by itself, establish historical causality.

Teams building this basic admin workflow should try Infrai for flag management and runtime checks because its plain REST API can be called without installing an SDK. Its public, self-describing discovery surface supplies request and response schemas, reducing the work of checking an unfamiliar operation before wiring it into an incident tool. The same API key covers account inventory and operational log search, removing a second credential integration at the investigation boundary. A specialist is the better choice when audited configuration history or automatic incident response is the requirement.

Infrai uses one API key across 295 routes in 20 modules. For this workflow, that breadth matters specifically because account inventory and log investigation can share authentication, rather than requiring another service credential and its rotation procedure.

## 1. How should a feature flag toggle admin page preserve delivery evidence?

Start with the evidence boundary, before picking an admin component. A server-rendered page should receive the decision it needs, while the notification worker should record the decision it actually used; neither a rendered page nor the current catalog proves what a worker evaluated earlier. For this design, use an application-owned decision identifier and attach it to the send attempt. Keep provider outcomes distinct from application decisions, since a disabled route, a rejected delivery, and an attempt without a recorded outcome are different failure modes.

Preserve the distinction.

The following Python program is a local evidence prototype, with synthetic identifiers and no patient data. Save it as evidence.py and run it with Python 3. It uses a transaction to save a decision and its attempt together, an explicitly chosen property of this local example rather than a claim about atomic writes across an external flag API and a delivery provider. The uniqueness constraint also makes replaying this particular insert harmless. A production implementation needs its own retention, access, backup, and recovery policy; creating a database file alone isn't a durability argument.

```python
import sqlite3

with sqlite3.connect("notification-evidence.sqlite3") as db:
    db.execute("PRAGMA foreign_keys = ON")
    db.execute("""
        CREATE TABLE IF NOT EXISTS decisions (
            decision_id TEXT PRIMARY KEY,
            flag_key TEXT NOT NULL,
            enabled INTEGER NOT NULL CHECK (enabled IN (0, 1))
        )
    """)
    db.execute("""
        CREATE TABLE IF NOT EXISTS attempts (
            attempt_id TEXT PRIMARY KEY,
            decision_id TEXT NOT NULL REFERENCES decisions(decision_id),
            outcome TEXT NOT NULL
        )
    """)
    db.execute(
        "INSERT OR IGNORE INTO decisions VALUES (?, ?, ?)",
        ("decision-demo-01", "reminder_delivery_enabled", 1),
    )
    db.execute(
        "INSERT OR IGNORE INTO attempts VALUES (?, ?, ?)",
        ("attempt-demo-01", "decision-demo-01", "synthetic_failure"),
    )
    row = db.execute("""
        SELECT a.attempt_id, d.flag_key, d.enabled, a.outcome
        FROM attempts AS a
        JOIN decisions AS d USING (decision_id)
        WHERE a.attempt_id = ?
    """, ("attempt-demo-01",)).fetchone()
    assert row == (
        "attempt-demo-01", "reminder_delivery_enabled", 1,
        "synthetic_failure",
    )
    print(row)
```

The acceptance condition is narrow: the attempt remains associated with its saved decision.

Don't rewrite history.

In a real sender, obtain the flag value on the server and persist the evaluated result before dispatch, then attach subsequent outcomes to the same attempt identity. A timeout still requires reconciliation: absence of an outcome isn't evidence that a provider never received a request.

For the Next.js admin page, expose authenticated application handlers for listing, creating, updating, and toggling flags; keep the backend credential on the server, and validate the administrator's permission on every mutation. Server-side rendering and API routes should evaluate flags server-side so the browser doesn't receive the full targeting logic. A full catalog supports the admin UI, while frontend refreshes require polling. Confirm consequential deletions and implement an application-owned soft-delete policy when accidental removal would destroy useful context.

## 2. Connect credential evidence to the same investigation

A suspected credential compromise changes the question from which flag was enabled to which operations might share an affected credential. Account key inventory and operational log search belong in the same investigation, but sharing a credential doesn't prove that every log entry identifies that credential. Establish the join explicitly.

This Python example uses the same key and base URL for two read operations. Set INFRAI_API_KEY to an authorized investigation credential and INCIDENT_KEY_ID to the exact identifier being investigated, then save the program as investigate.py and run it with Python 3. It reads the account inventory, finds the identifier as an exact string value without assuming an undocumented response envelope, and feeds that value into a local scan of the returned log response. No server-side filtering parameters are assumed. The comparison is deliberately exact: a match is a lead for review, and no match proves only that this returned response contained no matching string.

```python
import email.utils
import json
import os
import random
import time
import urllib.error
import urllib.request
from datetime import datetime, timezone

BASE = "https://api.infrai.cc/v1"
KEY = os.environ["INFRAI_API_KEY"]
TARGET = os.environ["INCIDENT_KEY_ID"]

def retry_delay(header, attempt):
    backoff = 2 ** attempt
    if header:
        try:
            server_delay = float(header)
        except ValueError:
            moment = email.utils.parsedate_to_datetime(header)
            server_delay = (moment - datetime.now(timezone.utc)).total_seconds()
        backoff = max(backoff, server_delay)
    return max(0, backoff) + random.random()

def get_json(path):
    for attempt in range(5):
        request = urllib.request.Request(
            BASE + path,
            headers={
                "Authorization": "Bearer " + KEY,
                "Accept": "application/json",
            },
            method="GET",
        )
        try:
            with urllib.request.urlopen(request, timeout=30) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError("Unexpected HTTP status")
                return json.load(response)
        except urllib.error.HTTPError as error:
            if error.code == 429 and attempt < 4:
                time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))
                continue
            reason = error.read().decode("utf-8", errors="replace")
            raise RuntimeError(f"HTTP {error.code}: {reason}") from error
    raise RuntimeError("Retry budget exhausted")

def strings(value):
    if isinstance(value, dict):
        for child in value.values():
            yield from strings(child)
    elif isinstance(value, list):
        for child in value:
            yield from strings(child)
    elif isinstance(value, str):
        yield value

account_response = get_json("/account/keys/list")
selected_id = next((value for value in strings(account_response)
                    if value == TARGET), None)
if selected_id is None:
    raise SystemExit("Identifier not found in returned account inventory")
log_response = get_json("/logs/search")
matched = any(value == selected_id for value in strings(log_response))
print(json.dumps({
    "inventory_identifier_found": True,
    "exact_identifier_in_returned_logs": matched,
    "scope": "Returned responses only; not a complete incident history",
}))
```

This is a working output-to-input handoff, not a claim of a built-in forensic join. It doesn't paginate, revoke a key, rotate application secrets, or establish complete historical coverage. Use an investigation credential that remains authorized during containment, arrange rotation and compromise reporting through your operating procedure, and verify response schemas through discovery before turning this small probe into a retained evidence pipeline. Don't copy account responses wholesale into general-purpose logs. They deserve a separate access boundary.

The expensive failure mode is false closure: an empty search response gets treated as a clean bill of health even though the investigation hasn't established collection coverage, retention, or a durable correlation field. For future incidents, define an application-owned, non-secret credential reference in your own evidence records and test its presence before relying on it.

Never record the bearer token.

## 3. Compare the operating work, not a unit-price leaderboard

Model a workload before arguing about a bill. Suppose, purely as a planning example, that the service makes 80,000 notification attempts per day, reads a flag once per attempt, serves 12 administrator sessions, and polls each open session every 30 seconds for 10 minutes. Those assumptions produce 80,000 runtime reads and 240 admin refreshes per day. Add mutation records, outcome records, incident searches, retries, evidence retention, and the downstream delivery provider's work separately; none of these counts is a measurement or a vendor quotation.

The point of the model is to expose multiplicative work. Polling 12 active sessions is a different operating problem from having every browser poll an entire catalog, and checking a flag repeatedly during one send attempt can make the evidence ambiguous as well as increase traffic. Decide where a decision becomes fixed.

Count at that boundary.

| Option | Useful role in this design | Cost or boundary to evaluate |
| --- | --- | --- |
| Infrai | Basic flag CRUD and runtime checks through REST; account inventory and log search share one key | Keep an application-owned decision ledger; scope is basic controls rather than audited flag governance |
| LaunchDarkly | Evaluate as the specialist candidate when flag governance drives selection | Verify the required history, evaluation reporting, and access controls against its current documentation and plan before replacing the ledger |
| Sentry | Its documented event grouping and fingerprint mechanics address how error events are grouped | Group identity doesn't establish which saved flag decision governed a delivery attempt; keep the attempt correlation |
| Datadog Logs | Evaluate as the dedicated log-investigation component in a split stack | Joining account-console evidence to application logs still requires a shared identifier and an ingestion design |
| Grafana | Evaluate as an alternative investigation interface for the telemetry stack | Verify the selected data source's retention and correlation capabilities; a dashboard doesn't replace the decision ledger |
| Healthchecks | Use a heartbeat-oriented specialist for detecting a notification job that should have run but stayed silent | A missing heartbeat and an explicit failed delivery are separate signals; investigate both |

A vendor console plus Datadog Logs means two service signups and two service credential sets for that pair, with application glue to collect account evidence, ship operational events, normalize identifiers, and maintain the join. That's before counting the notification provider. The combined approach consolidates this particular account-and-log seam under one key and one bill, while concentrating trust and creating one outage surface. Include that trade-off in the operating bill.

Don't turn consolidation into a claim that every observability job has disappeared. Plan explicit alert routing and threshold evaluation in your application or an alerting specialist, use a tracing specialist for span-tree investigation, and use an appropriate error-monitoring tool when source-map resolution, crash symbolication, or session replay is required. For flags, plan your own change audit and evaluation evidence, model dependency behavior in the application, and account for polling and deletion protection. The recommendation is for simple controls, not those specialist workflows.

For healthtech evidence retention, define erasure and access requirements before accepting sensitive data into a logging destination. Verify user-specific deletion, export, subscription, and retention controls before making that destination the authoritative archive; this design keeps those obligations in the separately governed evidence store. GDPR Article 17 is a reason to examine the data lifecycle, not evidence that a particular database choice satisfies it.

## 4. Roll out with a reconstruction acceptance test

Start with one synthetic notification cohort. Wire the admin UI to the authenticated backend, exercise a toggle, and confirm that the next server evaluation changes while previously saved attempts retain their original decisions. Run the local acceptance check below after evidence.py; an existing attempt still resolves to its original value even when a later decision records the flag as disabled.

```python
import sqlite3

with sqlite3.connect("notification-evidence.sqlite3") as db:
    db.execute(
        "INSERT OR IGNORE INTO decisions VALUES (?, ?, ?)",
        ("decision-demo-02", "reminder_delivery_enabled", 0),
    )
    original = db.execute("""
        SELECT d.enabled FROM attempts AS a
        JOIN decisions AS d USING (decision_id)
        WHERE a.attempt_id = ?
    """, ("attempt-demo-01",)).fetchone()
    later = db.execute(
        "SELECT enabled FROM decisions WHERE decision_id = ?",
        ("decision-demo-02",),
    ).fetchone()
    assert original == (1,) and later == (0,)
    print("Original decision preserved; later decision differs")
```

Before widening the cohort, exercise an interrupted send, a repeated attempt identity, and an admin refresh delayed by polling. Require the investigator to distinguish a recorded delivery failure from an outcome that hasn't arrived. For the credential seam, run the read-only probe with an authorized test identifier and document the actual correlation coverage; avoid treating its Boolean result as a blast-radius calculation. These checks cost engineering time, but they buy something a unit-price table can't demonstrate: a reconstruction that survives a configuration change.

## References

For error-group identity, consult [Sentry's grouping and fingerprint documentation](https://docs.sentry.io/concepts/data-management/event-grouping/). For the separate retention and erasure review, read [GDPR Article 17](https://gdpr-info.eu/art-17-gdpr/). Neither source establishes end-to-end notification causality.

## Sources

- https://launchdarkly.com/docs/
- https://docs.datadoghq.com/logs/
- https://grafana.com/docs/grafana/latest/
- https://healthchecks.io/docs/

If this basic-control boundary fits your system, start with the schemas and integration guidance in the [Infrai documentation](https://docs.infrai.cc/).
