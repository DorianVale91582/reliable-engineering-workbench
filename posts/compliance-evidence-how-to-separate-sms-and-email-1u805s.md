# Compliance Evidence: How to Separate SMS and Email OTP Login From Notice Receipt

Choose the login channel by the integration work needed to establish a trustworthy authentication result; keep compliance-notice evidence in a separate ledger. For a B2B SaaS application serving US and EU tenants, combining those records creates an attractive shortcut: a successful SMS or email OTP suddenly becomes evidence that someone received a notice. The records describe different actions.

**Short answer:** Compare SMS OTP and email OTP using completed login challenges, bounded retries, and operational ownership. Record notice submission, transport observations, and explicit acknowledgment separately. Neither an OTP completion nor an email open should silently become a compliance-notice acknowledgment.

The evidence has limits. RFC 6376 describes domain-level email signing, which helps establish responsibility for a message; it doesn't establish that the recipient read it. The Mail Privacy Protection guide describes privacy behavior that limits what senders can learn about mail activity. Those boundaries matter more to an audit design than an impressive delivery dashboard. This note proposes an evidence model, not a determination that any particular record satisfies a legal notice obligation.

## 1. What does SMS or email OTP actually prove here?

Start with three invariants. A login challenge belongs to one authentication attempt. A notice belongs to one tenant, recipient, and content revision. An observation retains the identity of the system that produced it. Write these down before choosing a channel, because adapter code is easy to replace and ambiguous evidence is expensive to reinterpret.

Keep evidence separate.

For the proposed design, completing a challenge means the supplied value passed the application's verifier for that attempt, within its configured lifetime. Whether that makes the overall login two-factor depends on the other factor and its independence; changing the delivery channel alone doesn't answer that question. A submitted notice means the sending boundary accepted work. An acknowledgment means the application recorded a specific acknowledgment action against a specific notice revision. These are deliberately narrow meanings.

The dangerous failure mode is evidence promotion: treating a transport event, tracking request, or successful login as a stronger statement than its producer can support. A second failure mode is attribution drift, where a callback arrives after a recipient changes their contact details and the application attaches it to the current account profile instead of the original delivery attempt. Preserve the original binding. A later address edit must not rewrite history.

A minimal executable policy makes the distinction concrete:

```python
def counts_as_acknowledgment(event):
    return (
        event.get("kind") == "notice_acknowledged"
        and event.get("producer") == "application"
        and bool(event.get("notice_revision"))
    )

assert not counts_as_acknowledgment({"kind": "otp_verified"})
assert not counts_as_acknowledgment({"kind": "email_open"})
```

This is a local acceptance rule. Authenticate the actor and authorize access to the notice before constructing an acknowledgment event; a client-supplied producer field is no trust boundary.

## 2. Compare the integration work before choosing a channel

The decision axis is integration effort, including the work that remains after the first successful send. There is no universal deliverability or conversion ranking established by the sources here, and they don't establish which channel is cheapest in the US or EU. Those answers require measurements and actual contract terms for the intended traffic. Record that uncertainty instead of manufacturing a regional ranking.

| Proposed design | Integration work to budget | Evidence boundary | Valid decision condition |
| --- | --- | --- | --- |
| SMS OTP with a separate notice ledger | Challenge verifier, phone-contact lifecycle, transport adapter, callback processing | Code verification stays separate from notice receipt | The team can own these boundaries and its target-cohort trial meets the login requirement |
| Email OTP with a separate notice ledger | Challenge verifier, mailbox-contact lifecycle, domain-signing configuration, transport adapter | Domain signature and mail activity do not establish acknowledgment | The team can operate the mail path and its target-cohort trial meets the login requirement |
| SMS and email OTP with a shared evidence model | Both contact lifecycles plus explicit fallback and challenge invalidation rules | Fallback adds attempts; it must not merge identities or evidence types | The measured benefit justifies maintaining both paths |

The shared ledger is a design choice in all three rows. It avoids making a notice's audit vocabulary depend on the authentication channel. The trade-off is a data model, retention decisions, and operational responsibility; calling an adapter inexpensive while ignoring those obligations would make the comparison useless.

For the trial, define eligible starts and successful verifications before collecting conversion data. Report expired challenges, retries, abandoned attempts, and completion time by country and channel, with a documented observation window and sample count. Don't classify every non-completion as failed delivery: a transport observation cannot explain every user's behavior. Keep prices as an input to operating cost, alongside callback handling, support work, and retained evidence volume. They aren't the architecture's premise.

Use this executable summary function with trial counts, keeping the missing-data result explicit:

```python
def completion_fraction(eligible_starts, verified_attempts):
    if not 0 <= verified_attempts <= eligible_starts:
        raise ValueError("Invalid trial counts")
    if eligible_starts == 0:
        return None
    return verified_attempts / eligible_starts

assert completion_fraction(0, 0) is None
assert completion_fraction(1, 1) == 1.0
```

These assertions are boundary checks, not measured conversion results. Count attempts consistently when a user requests another code; otherwise, fallback can change the denominator and make the comparison misleading.

## 3. Implement the atomic notice boundary

The critical path is persisting notice intent and dispatch work together. The following Python program uses an in-memory SQLite database to demonstrate that transaction, with an illustrative revision and a stable transport-attempt identifier (both are local example values). It performs no network send. Run the entire block as one script.

```python
import hashlib
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("PRAGMA foreign_keys = ON")
db.executescript("""
CREATE TABLE notices (
    notice_id TEXT PRIMARY KEY,
    tenant_id TEXT NOT NULL,
    recipient_id TEXT NOT NULL,
    revision TEXT NOT NULL,
    content_hash TEXT NOT NULL
);
CREATE TABLE dispatch_work (
    attempt_id TEXT PRIMARY KEY,
    notice_id TEXT NOT NULL REFERENCES notices(notice_id),
    channel TEXT NOT NULL CHECK (channel IN ('sms', 'email')),
    state TEXT NOT NULL CHECK (state IN ('pending', 'submitted'))
);
CREATE TABLE observations (
    producer TEXT NOT NULL,
    event_id TEXT NOT NULL,
    attempt_id TEXT NOT NULL REFERENCES dispatch_work(attempt_id),
    kind TEXT NOT NULL,
    PRIMARY KEY (producer, event_id)
);
""")

content = b"Example compliance notice, revision 7."
with db:
    db.execute(
        "INSERT INTO notices VALUES (?, ?, ?, ?, ?)",
        ("notice-42", "tenant-8", "recipient-19", "7",
         hashlib.sha256(content).hexdigest()),
    )
    db.execute(
        "INSERT INTO dispatch_work VALUES (?, ?, ?, ?)",
        ("attempt-42a", "notice-42", "email", "pending"),
    )

def record_observation(producer, event_id, attempt_id, kind):
    # The caller must authenticate the event's producer first.
    with db:
        existing = db.execute(
            "SELECT attempt_id, kind FROM observations "
            "WHERE producer = ? AND event_id = ?",
            (producer, event_id),
        ).fetchone()
        if existing is not None:
            if existing != (attempt_id, kind):
                raise ValueError("Conflicting reuse of event identity")
            return False
        db.execute(
            "INSERT INTO observations VALUES (?, ?, ?, ?)",
            (producer, event_id, attempt_id, kind),
        )
        return True

assert record_observation("transport", "event-9",
                          "attempt-42a", "submission_accepted")
assert not record_observation("transport", "event-9",
                              "attempt-42a", "submission_accepted")
assert db.execute("SELECT COUNT(*) FROM observations").fetchone()[0] == 1
```

One observation survives an identical replay. A conflicting reuse raises an error, and an unknown attempt fails the foreign-key constraint. Those are useful checks, but their scope is small: this single-connection demonstration neither tests concurrent ingestion nor establishes production durability. Its database disappears when the process exits.

The dispatch worker belongs outside the transaction shown above. A crash after remote acceptance but before saving the result creates an uncertain outcome; claiming exactly-once sending from a local transaction would hide that failure window. Reuse a stable attempt identity where the transport supports deduplication, and define reconciliation behavior where it doesn't. Persist the transport's correlation identifier so the eventual observation can be joined to the original attempt.

A content hash binds a record to bytes available for comparison. It doesn't preserve those bytes, authenticate the recipient, or prevent an administrator from changing both the content and its stored digest. Production deployment therefore needs retained content, restricted write access, a stated retention policy, and a tested restore process. Select storage consistency and durability settings explicitly; the example makes no promise about them.

## 4. Reject the shortcut, then test the remaining boundary

Reject the design that turns any successful OTP, email open, or delivery callback into notice acknowledgment. It reduces integration work by collapsing states, but it also destroys the distinction the audit record needs. The valid use case for that smaller record is operational telemetry: it can show that a login challenge completed or a transport reported acceptance, provided the label preserves that limited meaning.

Before deployment, exercise duplicate callbacks, conflicting event identifiers, unknown attempts, out-of-order observations, a worker crash around remote acceptance, and an address change during an outstanding attempt. Verify that none of these paths creates an acknowledgment. Exercise tenant authorization separately: evidence attached to the wrong tenant is still wrong even when every digest matches.

A small executable check protects the most consequential naming boundary:

```python
transport_kinds = {"submission_accepted", "delivered", "email_open"}
authentication_kinds = {"otp_verified", "challenge_expired"}
acknowledgment_kinds = {"notice_acknowledged"}
assert transport_kinds.isdisjoint(acknowledgment_kinds)
assert authentication_kinds.isdisjoint(acknowledgment_kinds)
```

For rollout, document who owns the challenge verifier, dispatch queue, callback authentication, and evidence retention. Monitor pending-work age, unresolved send outcomes, rejected observations, and verified-challenge completion separately. A single delivery percentage would conceal which boundary needs attention. Start with the channel whose full integration the team can operate, use cohort evidence to justify any second path, and keep the notice record's meaning stable through that change.

## References

- RFC 6376, DomainKeys Identified Mail (DKIM) Signatures: https://datatracker.ietf.org/doc/html/rfc6376
- Mail Privacy Protection guide: https://support.apple.com/guide/iphone/use-mail-privacy-protection-iphf084865c7/ios
