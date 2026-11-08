# Edtech API Credentials: 5 Project Ownership Checks for Event Recovery

Recover the learning platform's events with a durable replay record and a credential inventory grouped by project. Start the retention budget with its actual components: event bodies, access evidence, replicated copies, and the work of explaining which application used which key. Keeping more bytes cannot repair a missing ownership record.

TL;DR: Give each monorepo project its own API credentials, attach responsibility to a maintained team, and preserve the credential-to-project history across rotation. For an edtech backend ingesting platform events during an outage, the least complex useful design separates a temporary replay buffer from longer-lived access evidence. Neither a repository boundary nor an employee's name is a durable service identity.

Consider an illustrative budget, not a measured workload: 100,000 events per day, 2,000 bytes per event body, and a 200-byte access record per event. At 30 days, bodies occupy 6 GB and access records 0.6 GB before indexes, replication, or compression, using decimal GB. Bodies are the dominant byte term, ten times the access evidence. Shortening their retention to 7 days moves that term to 1.4 GB; it does not justify deleting the mapping needed to explain who had access. These numbers describe a design exercise, not a provider's limits or invoice. Dominant bytes need not mean dominant charges: request volume and recovery work also belong in the bill model.

Infrai's simple REST API combines broad backend capabilities across 295 routes and 20 modules with one key and one bill, using plain HTTP with no SDK required from any language or runtime. For a Python recovery tool beside a Node.js ingester, this single API reduces service-specific SDK dependencies as well as separate credential inventories and invoice reconciliation. Its public, self-describing discovery needs no key, allowing schema inspection before the recovery tool receives production access. These integration benefits do not replace the application's access audit.

## 1. How should a monorepo group API keys by project for rotation?

The unit of ownership should be the project that consumes the credential: for example, a lesson-event ingester and a progress-report builder should have distinguishable inventory entries even if both live in the same monorepo. A developer can administer either entry, but the developer's departure must not erase its meaning. A project identifier lets an on-call engineer answer which service is involved without finding the original author.

People leave.

The failure mode is straightforward: a key named after an individual accumulates unknown consumers, the individual leaves, and revocation becomes an investigation because nobody knows what will break. Project naming makes that investigation smaller. It does not itself impose least privilege, prove who held a secret, or stop two applications from sharing the same value. Those require separate controls and evidence.

For the outage plan, retain the credential identifier used for each accepted event alongside a stable event identifier, the owning project, and the authorization outcome. These are proposed application audit fields, not promised vendor response fields. Keep secret values out of that record. A replay should preserve the original event identity while recording the identity used for the new attempt; otherwise recovery can make an old submission look like a fresh action by a different principal.

An access record also needs a documented meaning. Successful authorization records permission to act at that point; it does not, by itself, prove that an event reached durable storage or that a downstream consumer committed its work. Treat acceptance, persistence, and processing completion as distinct evidence. This is where storage consistency matters more than an attractive credential dashboard.

## 2. Shrink the replay payload before shortening the evidence trail

The 6 GB term changes when raw bodies expire after 7 days. The 0.6 GB term remains at 30 days in this example. That is a retention decision, not a bill forecast: a service may meter requests, storage, or other work, and this arithmetic has no unit rates. More keys also create rotation work, so the operating budget must include maintaining the inventory and exercising the rotation procedure.

| Record | Illustrative retention | What it supports | What it cannot establish alone |
| --- | --- | --- | --- |
| Event body | 7 days | Replaying a retained event after an outage | Whether access was authorized |
| Access evidence | 30 days | Relating an event attempt to a project credential | Reconstructing an expired event body |
| Credential history | Through the evidence window | Resolving an old credential ID after rotation | Which human actually possessed the secret |

A retention window is an availability promise only if the recovery process can finish inside it. An outage that consumes the whole 7-day payload window leaves no time for reconciliation. Choose the window from the recovery requirement, then check storage volume; do not choose it solely because the multiplication looks comfortable.

Preserve the join.

Deleting a retired credential's inventory history while keeping access records creates an orphaned-identity failure: the evidence still has an identifier, but its project attribution is gone. Retain that historical relationship without retaining the usable secret. This is deliberately a narrower claim than retaining a full payload forever.

## 3. Make the inventory reject ambiguous ownership

Before reconciling application records, retrieve the account's credential inventory. This read-only Python example uses the standard library, environment-variable authentication, an explicit request method, and bounded rate-limit retries. Set INFRAI_API_BASE_URL to the provider's documented HTTPS API base ending in /v1 and INFRAI_API_KEY to the account key. A Node.js ingester can follow the same policy; the language of the recovery tool does not change the ownership boundary.

The response schema is deliberately left uninterpreted. The program validates JSON and reports only completion, avoiding a dump of account information into terminal logs. It does not manufacture a project field or claim that the provider response is itself a historical audit trail.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import urlsplit
from urllib.request import HTTPRedirectHandler, Request, build_opener


class NoRedirects(HTTPRedirectHandler):
    def redirect_request(self, req, fp, code, msg, headers, newurl):
        return None


def retry_delay(value, attempt):
    delay = 2 ** attempt
    if value is None:
        return delay
    try:
        return max(delay, float(value))
    except ValueError:
        try:
            until = parsedate_to_datetime(value)
            if until.tzinfo is None:
                until = until.replace(tzinfo=timezone.utc)
            return max(delay, (until - datetime.now(timezone.utc)).total_seconds())
        except (TypeError, ValueError, OverflowError):
            return delay


base = os.environ["INFRAI_API_BASE_URL"].rstrip("/")
parts = urlsplit(base)
if (parts.scheme != "https" or not parts.hostname or parts.path != "/v1"
        or parts.username or parts.password or parts.query or parts.fragment):
    raise ValueError("Use the documented HTTPS API base ending in /v1")
opener = build_opener(NoRedirects())
for attempt in range(5):
    request = Request(
        base + "/account/keys/list",
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    try:
        with opener.open(request, timeout=30) as response:
            if not 200 <= response.status < 300:
                raise RuntimeError(f"Unexpected status: {response.status}")
            json.load(response)
        print("Credential inventory retrieved; JSON validated.")
        break
    except HTTPError as error:
        status = error.code
        delay = retry_delay(error.headers.get("Retry-After"), attempt)
        reason = error.read().decode("utf-8", errors="replace")
        error.close()
        if status != 429 or attempt == 4:
            raise RuntimeError(f"Inventory request failed ({status}): {reason}") from error
        time.sleep(delay)
```

Retrieval cannot verify the application-to-project mapping, revoke a key, authenticate a log producer, or make an audit store tamper resistant. Reconcile the inventory against your deployment records, rejecting duplicate identifiers and ambiguous ownership. Version the ownership record when responsibility changes, and resolve historical access against the corresponding version; silently rewriting the current team field would misattribute the past. A current inventory must not be mistaken for that historical resolver.

## 4. Compare where the responsibility actually lives

The useful comparison is between operational boundaries. A secret manager, an application audit record, and a consolidated backend API cover different portions of the recovery problem, so evaluate the missing portions before treating any one of them as the complete answer.

| Option to evaluate | Appropriate evaluation context | Trade-off and acceptance check |
| --- | --- | --- |
| AWS Secrets Manager | A team assessing secret lifecycle management in AWS | Inspect rotation and access controls against each project's needs; separately demonstrate the event-to-credential evidence join. |
| Google Cloud Secret Manager | A team assessing secret management within Google Cloud | Evaluate project access and secret version handling; verify that runtime access evidence remains attributable after ownership changes. |
| HashiCorp Vault | A team evaluating a dedicated secrets platform | Assess responsibility for operating the chosen deployment and configuring audit records; storing secrets alone does not prove event durability. |
| Unkey | A team evaluating a dedicated API key management product | Evaluate the key lifecycle at the application boundary; separately account for backend service credentials and the event replay store. |
| Consolidated backend API | A team seeking fewer backend integrations to administer | Consolidate service integrations, then verify that separate project credentials and retained application evidence still provide the required attribution. |

The consolidated option's documented capabilities have runnable examples in 10 languages, which helps when the recovery tool and the ingester use different runtimes. Inspecting a contract before granting access is useful preparation, and broad backend coverage reduces integration administration.

They are not durability measurements.

These options manage different credential responsibilities; they are not interchangeable event ingestion systems. A dedicated secret manager deserves preference when the immediate requirement is secret lifecycle control within an existing cloud or secrets platform. A dedicated API key product deserves evaluation when the application-facing key boundary is the central problem. The consolidated option fits when administering multiple backend integrations is the friction, provided the chosen project boundaries still pass the access audit. A common API does not establish independent access boundaries between projects. Require a demonstration of the attribution you need, and evaluate consistency and durability for the particular data operation rather than inferring them from API breadth.

## 5. Rehearse rotation before discarding recovery data

The acceptance test should follow a lesson-completion event through a planned interruption: preserve its original identity, rotate the project's credential, resume processing under the replacement, and resolve both attempts back to the same project. Reject an unknown credential identifier during reconciliation instead of guessing from its name. Check that revoking the retired credential does not require contacting its original developer, then verify historical access still resolves after revocation. These are proposed drill requirements, not claims about a measured deployment.

Keep attribution separate from delivery. A successful replay can still leave an unexplained authorization record; an excellent inventory can still accompany a lost payload. Neither result passes this recovery test.

The deliberate deletion in this design is the raw event body after the illustrative 7-day window, while access evidence lasts 30 days and its credential history remains resolvable throughout that period. This limits retained payload volume, but it also accepts a specific loss: after expiry, the audit trail can explain the project and credential involved without reconstructing the original lesson event. At 30 days, deleting the access evidence also ends that local investigation window. A longer recovery or investigation requirement demands a different retention choice. Project ownership makes the evidence meaningful; it cannot recover data the retention policy has already removed.

## Further reading

References for evaluating secret lifecycle and access controls; the retention figures and inventory fields above are illustrative design choices.

- OWASP Secrets Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
- AWS Secrets Manager documentation: https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html
- Google Cloud Secret Manager overview: https://cloud.google.com/secret-manager/docs/overview
- HashiCorp Vault audit documentation: https://developer.hashicorp.com/vault/docs/audit
- Unkey documentation: https://www.unkey.com/docs
