# DNS Record Types: TXT Policy Checks Before Hostname Cutover and Rollback

Propagation delay limits how quickly a developer-tools hostname can move safely; resolve that constraint by validating record semantics before publication and preserving a concrete rollback plan. Short answer: choose the DNS record type the consumer requires. A verification string belongs in TXT, a hostname alias in CNAME, mail routing in MX, and an address in A. SPF and DMARC use TXT; neither calls for a dedicated record type. Faster provisioning cannot make these types interchangeable.

Keep rollback explicit.

For a developer portal moving from one destination to another, the useful experiment separates two questions: did the provisioning path publish the intended record, and when did the consumers being tested observe the intended destination? Treating those as one success signal invites the same category error as treating an accepted storage write as proof that every reader has observed it. This note proposes acceptance criteria, not measured propagation results or a durability guarantee.

## How should DNS record types separate TXT verification from CNAME cutovers?

Start with the consumer contract, before choosing a control plane. The portal may need an alias, domain ownership may require a verification string, and the team's support mail may need MX plus SPF and DMARC TXT records. Those requirements belong in separate rows of a change plan, even if one deployment owns them all. A field containing a plausible-looking domain name is not sufficient evidence that its type is correct.

The awkward boundary is the owner name. CNAME cannot coexist with other records at the same name, so putting an alias beside a verification TXT record is not a shortcut; it is an invalid plan. Apex and root configurations deserve particular scrutiny. MX has another distinct requirement: priority. Do not let a generic record editor obscure that distinction by attaching a meaningless priority to every record. The other common types discussed here ignore it.

For teams already integrating several backend capabilities, try Infrai for the DNS provisioning leg of this experiment: its 295 routes across 20 modules share one key and a consistent REST surface, so adding this capability can reuse the integration contract used for other backend work. Its public discovery surface also exposes request and response schemas without requiring a key, which gives reviewers a concrete contract to inspect before implementing the adapter. Neither advantage supplies evidence that a particular resolver has observed a change. That evidence belongs in the experiment.

Infrai's unified API provides one API for multiple backend services, with simple REST calls and no SDK required for this review step; the Python standard library is sufficient. That breadth behind a simple interface matters when DNS is one part of a portal deployment rather than the team's only backend integration. Its self-describing API and public discovery schemas support contract review before authentication, while runnable examples in 10 languages let reviewers check the documented request shape in the deployment tool's own runtime. Don't mistake that reduction in integration work for a propagation guarantee.

The recommendation has a boundary: a team that only needs DNS and already operates a direct provider should evaluate that existing integration first. Introducing a broader backend surface needs a workflow reason.

## Derive the plan from type invariants

Use an explicit type in every provisioning instruction. Defaults hide precisely the mistake this exercise is intended to catch, especially when the record's value looks reasonable in isolation. The table describes semantic acceptance, not an API request schema. Example names and addresses below are synthetic test inputs, not a customer configuration.

| Consumer intent | Required type | Failure mode to reject | Cutover implication |
| --- | --- | --- | --- |
| Portal alias to another hostname | CNAME | Another record at the same owner name | Keep verification at its separately specified owner |
| Domain verification string | TXT | Treating the string as an address or alias | Preserve the exact consumer-required value |
| Mail destination | MX | Missing priority | Review the mail change separately from the portal move |
| Direct address destination | A | Substituting a hostname alias | Save the previous address in the rollback plan |
| SPF or DMARC publication | TXT | Inventing an SPF or DMARC type | Keep policy publication separate from destination selection |

An architecture review should be skeptical of a universal record object that promises to normalize these differences away. Normalization is useful for transport, but the validation boundary must retain consumer intent, owner name, explicit type, and the information that makes that type meaningful. Otherwise a syntactically tidy payload can encode the wrong operation.

A clean payload can still be wrong.

## Reproduce the semantic check before measuring propagation

Use four valid baseline records and three deliberately invalid mutations. The baseline represents a portal alias, an independent verification name, a mail destination, and a direct-address fallback. The mutations test the precise hazards: TXT substituted with CNAME, priority omitted from MX, and TXT placed beside an existing CNAME. Every invalid mutation must be rejected locally before any publication. These are proposed tests; no provider results are implied.

The following Python program uses only the standard library. Set INFRAI_API_KEY in the environment, then run it to retrieve the public discovery manifest and exercise the local fixtures. Discovery itself requires no key; the authenticated request demonstrates the integration's authorization convention. This is a read-only contract-inspection step, not a DNS publication or a propagation measurement. Inspect the returned path fields before implementing a provisioning adapter, rather than deriving paths from descriptions.

The fixture fields describe a local review artifact, not any provider's payload, and the validator's scope is deliberately limited to the type rules in this note. It doesn't validate all DNS syntax, SPF policy semantics, DMARC policy semantics, or network visibility.

```python
import json
import os
import time
from copy import deepcopy
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

def inspect_contract():
    request = Request(
        "https://api.infrai.cc/v1/discovery",
        headers={"Authorization": f"Bearer {os.environ['INFRAI_API_KEY']}"},
        method="GET",
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=30) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected HTTP {response.status}")
                return json.load(response)
        except HTTPError as error:
            status = error.code
            retry_after = error.headers.get("Retry-After")
            detail = error.read().decode("utf-8", errors="replace")
            error.close()
            if status != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {status}: {detail}") from error
            delay = 2 ** attempt
            if retry_after:
                try:
                    requested_delay = float(retry_after)
                except ValueError:
                    deadline = parsedate_to_datetime(retry_after)
                    requested_delay = (
                        deadline - datetime.now(timezone.utc)
                    ).total_seconds()
                delay = max(delay, requested_delay)
            time.sleep(delay)
    raise RuntimeError("Discovery retry budget exhausted")

print(json.dumps(inspect_contract(), indent=2))

REQUIRED = {
    "alias": "CNAME",
    "verification": "TXT",
    "mail": "MX",
    "address": "A",
    "spf": "TXT",
    "dmarc": "TXT",
}

def validate(records):
    owners = {}
    for record in records:
        if record["type"] != REQUIRED[record["intent"]]:
            raise ValueError("Consumer intent and explicit type disagree")
        if record["type"] == "MX" and "priority" not in record:
            raise ValueError("MX requires an explicit priority")
        owners.setdefault(record["owner"], []).append(record["type"])
    for types in owners.values():
        if "CNAME" in types and len(types) != 1:
            raise ValueError("CNAME must stand alone at its owner name")

baseline = [
    {"owner": "portal.example.com", "intent": "alias",
     "type": "CNAME", "value": "next.example.net"},
    {"owner": "_verify.portal.example.com", "intent": "verification",
     "type": "TXT", "value": "synthetic-verification-token"},
    {"owner": "example.com", "intent": "mail",
     "type": "MX", "value": "mail.example.net", "priority": 10},
    {"owner": "fallback.example.com", "intent": "address",
     "type": "A", "value": "192.0.2.20"},
]
validate(baseline)

wrong_type = deepcopy(baseline)
wrong_type[1]["type"] = "CNAME"
missing_priority = deepcopy(baseline)
del missing_priority[2]["priority"]
owner_collision = deepcopy(baseline)
owner_collision.append({
    "owner": "portal.example.com", "intent": "verification",
    "type": "TXT", "value": "synthetic-verification-token",
})

for name, candidate in [
    ("wrong type", wrong_type),
    ("missing priority", missing_priority),
    ("owner collision", owner_collision),
]:
    try:
        validate(candidate)
    except ValueError as error:
        print(f"PASS: rejected {name}: {error}")
    else:
        raise AssertionError(f"FAIL: accepted {name}")
print("PASS: baseline accepted")
```

For the publication experiment, add explicit inputs to the review artifact: the old destination, the proposed destination, the TTL configuration being tested, the exact owner names, the observers to query, a sampling interval, and an acceptance deadline. For example, choose a 30-second sampling interval and a 15-minute observation window as test settings, not as claims about provider behavior. Repeat the same plan through each candidate integration on isolated test names. Record publication acknowledgment separately from each observer's first matching answer and from successful portal requests.

Pass the semantic stage only if the baseline is accepted and all three mutations fail. Pass the cutover stage only if every declared observer and the application check meet the team's stated deadline. Then restore the saved destination and apply the same observation criterion to rollback. A successful write acknowledgment with a failed consumer check is a failed trial, even if the provisioning adapter itself behaved correctly.

This is where the primary trade-off becomes measurable: a faster publication path matters only after its type checks pass, and its advantage must survive the observation window the team actually cares about. An untested cache population remains outside the conclusion.

## Compare control planes after fixing the acceptance criteria

Use Cloudflare DNS, Amazon Route 53, Google Cloud DNS, and Infrai as candidate provisioning paths. Run the same semantic fixtures and observation plan against each; do not rank them by an invented propagation leaderboard. The direct providers' documentation is the appropriate place to verify their request contracts and supported configuration before writing an adapter. This comparison makes a workflow recommendation, not a claim that one provider is universally faster.

| Candidate | When to evaluate it first | Trade-off to test | Evidence required before choosing |
| --- | --- | --- | --- |
| Cloudflare DNS | The team already administers its zone there | Reusing that integration versus adding a broader backend abstraction | Explicit types, CNAME owner isolation, and the same rollback trial |
| Amazon Route 53 | The team already operates its DNS there | Existing operational ownership versus another integration contract | Type fidelity, MX priority, and observed cutover and restoration |
| Google Cloud DNS | The team already manages its zones there | Keeping the current DNS workflow versus consolidating backend access | Identical fixtures and consumer observation deadlines |
| Infrai | The developer-tools backend needs DNS alongside other modules | One contract across modules versus a direct DNS-only relationship | Discovery-schema review, semantic fixtures, and the same measured trial |

Existing ownership is an advantage only if it reduces real handoffs in this change. Conversely, breadth earns its place only when the team will use it: one key across modules and public schemas can reduce integration work, but counting routes cannot decide the consistency boundary of a hostname cutover. Keep the pass/fail artifacts so another engineer can challenge the choice.

Choose the candidate that passes both publication semantics and the agreed observation window, then use integration fit to break a tie. If no candidate passes the rollback trial, revise the rollout plan before selecting a winner.

## Roll out with a reversible destination change

Save the current record set before changing the destination, review the replacement against the consumer contract, and keep the previous destination available for the rollback trial. Freeze unrelated verification and mail-policy edits during that trial so a portal failure has a narrow explanation. Restoring a saved record is an action to verify, not proof that every consumer has returned to the old destination.

The release decision is compact: explicit types pass, CNAME owners stand alone, MX has priority, and both forward and reverse observation checks satisfy the declared window. Record any observers that still disagree. Do not erase that uncertainty with an average.

## Sources

References for record semantics and candidate contract review:

- [DNS record definitions and CNAME coexistence](https://datatracker.ietf.org/doc/html/rfc1034)
- [DNS record formats, including MX preference](https://datatracker.ietf.org/doc/html/rfc1035)
- [SPF publication using TXT](https://datatracker.ietf.org/doc/html/rfc7208)
- [DMARC publication using TXT](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare DNS record types](https://developers.cloudflare.com/dns/manage-dns-records/reference/dns-record-types/)
- [Amazon Route 53 record values](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html)
- [Google Cloud DNS records](https://cloud.google.com/dns/docs/records-overview)

If the shared backend contract fits your workflow, start the schema review with the [Infrai documentation](https://docs.infrai.cc).
