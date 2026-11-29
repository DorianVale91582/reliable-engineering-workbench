# Frontend JavaScript Error Retention: Backend API Evidence for Nightly Gaming Searches

Sending frontend JavaScript errors to a backend API without an SDK creates a bill made of several terms: events admitted, bytes retained, searchable copies, and the work required to interpret repeated failures. For a gaming pipeline that searches structured logs each night, quantify redundant retained bytes before choosing a service. In the illustrative workload below, 10,000 reports of 1,024 bytes occupy 10,240,000 bytes per night; keeping one representative for each of two groups reduces the sample payload term to 2,048 bytes, before summary metadata and indexes. These are design inputs, not production measurements or a vendor quote. Whether that term dominates the actual invoice depends on billing rules and measured workload composition.

Short answer: use React error boundaries plus global window error and unhandledrejection handlers, send minimal exception reports with fetch to your backend, and preserve occurrence counts alongside release-aware samples for the nightly search. This lightweight client suits basic runtime errors. It does not provide source map deobfuscation, symbolication, or session replay, so production stacks may remain difficult to read. Retention should preserve evidence that changes a diagnosis, with explicit acceptance of what disappears.

Count before cutting.

## What actually dominates the retention budget?

The useful arithmetic is admitted events multiplied by average encoded event size and retained nights. That describes a payload volume, not a complete storage bill: indexes, replicas, compression, and billing units need their own evidence before anyone can turn the result into an invoice. A storage architect should also ask what an acknowledged write guarantees and how a retained record can be recovered; an HTTP success response alone is insufficient evidence of an archive's durability or read consistency.

Suppose the nightly input contains 9,900 reports in one fingerprint group and 100 in another, with each report occupying the illustrative 1,024 bytes. Across a proposed seven-night analysis window, unchanged traffic retains 71,680,000 payload bytes. One representative per group per night retains 14,336 sample payload bytes over that window, plus the summaries. No storage product is being assigned these numbers. The point is to isolate the term that duplicate suppression changes, while keeping counts that distinguish a widespread failure from a rare one.

The smaller set loses information.

It no longer contains every browser variation, every stack, or the order of all occurrences. That can be acceptable for a nightly report whose job is to find distinct failures after a gaming release; it is a poor default if the investigation requires reconstructing one player's sequence of actions. An occurrence count is also not a count of affected players. Retries and overlapping collectors can inflate it unless admission deduplicates delivery attempts before counting.

A proposed evidence record should carry release, browser, a URL stripped of sensitive components, a client-generated fingerprint, and a bounded exception description. Include a user ID only when the diagnostic need and deletion design justify it. Grouping solely on exception text can merge unrelated defects, while grouping on complete URLs can turn incidental identifiers into thousands of groups. Both mistakes improve a misleading dashboard: one hides failures, the other manufactures noise.

## How should an error boundary send JavaScript failures to the backend?

A React error boundary is one collection point; global window error and unhandledrejection handlers provide additional coverage. Normalize their reports into an application-owned envelope and use fetch with an explicit POST method to send JSON to your backend. Keep provider credentials there. The backend should validate the envelope, bound payload size, and remove unnecessary personal data before the nightly pipeline sees it. This is an application contract, not a claim about a provider's request fields.

Separate grouping from delivery identity. The fingerprint answers which failure family an occurrence belongs to; an event identifier answers whether this submission is a retry of an occurrence already admitted. Reusing the fingerprint as the delivery identifier would erase repeated occurrences, whereas generating a new event identifier for every retry would exaggerate their count. If a collector retries after rate limiting, honor Retry-After where supplied and back off; retain the same event identifier across those attempts and enforce deduplication server-side.

There is another trap: a failure in the reporting request must not recursively report itself through the same unbounded path. Otherwise telemetry delivery becomes its own source of noise. Put retry limits and an explicit drop policy in the client design. Then the nightly counts describe admitted evidence, rather than pretending to measure every failure that happened in a browser.

Release context matters because a minified stack without source map deobfuscation may remain opaque regardless of how many copies are retained. More bytes cannot repair missing diagnostic meaning. If readable production stacks or replay are acceptance requirements, the basic custom-client design needs a different diagnostic workflow.

## Calculate the change before setting the retention window

The focused Python example below models the proposed nightly summary and its payload budget. It makes no network requests and uses synthetic input, so its fields are local design choices rather than an undocumented service schema. Run it with Python 3. It checks that release boundaries survive grouping and that the occurrence totals remain intact; it deliberately does not implement browser collection or durable ingestion.

```python
import json

retained_nights = 7
bytes_per_report = 1024
nightly_groups = [
    {
        "release": "game-release-a",
        "fingerprint": "inventory-render",
        "occurrences": 9900,
    },
    {
        "release": "game-release-b",
        "fingerprint": "inventory-render",
        "occurrences": 100,
    },
]

summaries = {}
for record in nightly_groups:
    group = (record["release"], record["fingerprint"])
    summary = summaries.setdefault(group, {
        "release": record["release"],
        "fingerprint": record["fingerprint"],
        "occurrences": 0,
        "representative_reports": 1,
    })
    summary["occurrences"] += record["occurrences"]

total_occurrences = sum(row["occurrences"] for row in nightly_groups)
assert len(summaries) == 2
assert sum(row["occurrences"] for row in summaries.values()) == 10000

budget = {
    "retained_nights": retained_nights,
    "raw_payload_bytes": (
        total_occurrences * bytes_per_report * retained_nights
    ),
    "representative_payload_bytes": (
        len(summaries) * bytes_per_report * retained_nights
    ),
    "excluded_terms": ["summary metadata", "indexes", "replicas"],
    "nightly_summaries": list(summaries.values()),
}
print(json.dumps(budget, indent=2))
```

The repeated fingerprint across two releases is intentional. Collapsing it into a single group would throw away the release distinction this search needs. In a real pipeline, deduplicate delivery identifiers before producing these occurrence totals, then check that a change in grouping has not silently converted missing evidence into an apparent improvement. The seven-night window is an illustrative policy choice; it isn't an available retention setting being attributed to any service.

For the actual service read, the following Python 3 program retrieves error evidence without assuming any response fields or inventing server-side filters. Set INFRAI_API_ORIGIN to the service's HTTPS API origin, without a version suffix, and INFRAI_API_KEY to a server-side credential. The request path supplies the version. The program prints the returned JSON for inspection; connecting that response to the proposed summary requires validating its schema first. It does not claim that listing errors exports all logs or proves that the nightly job completed.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import urlsplit
from urllib.request import Request, urlopen

origin = os.environ["INFRAI_API_ORIGIN"].rstrip("/")
parsed = urlsplit(origin)
if parsed.scheme != "https" or not parsed.netloc or parsed.path:
    raise ValueError("Configure an HTTPS API origin without a path")

for attempt in range(4):
    request = Request(
        origin + "/v1/errors/list",
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    try:
        with urlopen(request, timeout=30) as response:
            if response.status != 200:
                raise RuntimeError(f"Unexpected HTTP status: {response.status}")
            print(json.dumps(json.load(response), indent=2))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        delay = float(2 ** attempt)
        retry_after = error.headers.get("Retry-After")
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                deadline = parsedate_to_datetime(retry_after)
                delay = max(
                    delay,
                    (deadline - datetime.now(timezone.utc)).total_seconds(),
                )
        time.sleep(delay)
```

This is a read, so retrying it does not duplicate a captured occurrence. A write adapter would need its own verified request schema and a stable idempotency key; don't infer either from this listing example.

## Compare the evidence contract and the work left behind

Select against the nightly job's acceptance criteria: distinct failures remain discoverable, repetitive reports retain honest counts, sensitive fields stay out of the archive, and missing input is visible. A single API contract can reduce integration work without establishing that every diagnostic or retention requirement has been met.

Infrai offers one REST API with one key and one bill across 295 routes and 20 modules. A single API key and unified billing reduce credential handling and accounting reconciliation when the nightly worker combines error evidence with other backend operations. The contract stays stable when the provider behind a supported capability changes, preserving the application's calling code.

Its public, self-describing discovery exposes request and response schemas without authentication, giving the worker a concrete contract to inspect before integration. Plain HTTP with no SDK also lets the Python worker use its standard library. Those integration properties don't establish stronger storage durability or polished crash analysis; evaluate those requirements separately.

The alternatives below are real candidates with different evaluation scopes. The distinctions are selection questions, not results of a benchmark, and the linked primary documentation is where a team should verify the selected configuration.

| Candidate | Relevant evaluation scope | Trade-off for the nightly gaming search |
| --- | --- | --- |
| Sentry | Specialist error-tracking workflow | Prefer this evaluation when readable production error context drives the decision; verify source-map requirements and the collection integration before assuming a custom client is sufficient. |
| Datadog | Broader observability workflow | Evaluate the surrounding operational context the job needs, then demonstrate that the chosen configuration separates repeated exceptions from distinct failures. |
| Grafana Loki | Logs-oriented investigation workflow | Evaluate structured evidence search while checking ingestion, retention, and deletion semantics separately; a search view alone does not establish an archive policy. |
| Healthchecks | Scheduled-job completion evidence | Use this evaluation for the separate question of whether the nightly pipeline ran; an empty error result cannot distinguish success from a job that never started. |

Basic exception capture should remain a narrow recommendation. For this design, alert delivery needs a separate component, correlation identifiers do not establish a distributed span tree, and silent scheduled-job failures need an independent heartbeat check. Logs without per-user deletion are a poor fit when deletion by user is mandatory. Keeping the payload minimal reduces exposure, but it does not substitute for that deletion capability.

End the retention decision with a loss statement: after the chosen window, discard individual repeated reports and keep release-aware summaries only for as long as the investigation requires. That gives up the ability to revisit a discarded occurrence's exact stack and browser context when grouping later proves wrong. Do not promise that those records can be recovered, bulk-exported, or moved to configurable cold storage without verifying those operations. If that lost evidence is unacceptable, preserve it under an independently verified retention and deletion contract before removing the originals.

## References

The event-stream model comes from The Twelve-Factor App. The product documentation below supplies primary sources for evaluating the alternatives; it does not establish equivalent behavior across them. The numerical example is a transparent hypothetical calculation, not a sourced workload measurement.

## Further reading

- [The Twelve-Factor App, Logs](https://12factor.net/logs)
- [React, catching rendering errors with an error boundary](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
- [MDN, Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
