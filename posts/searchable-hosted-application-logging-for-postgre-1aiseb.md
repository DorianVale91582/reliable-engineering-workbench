# Searchable Hosted Application Logging for Postgres SaaS API: Cohort Retention Explained

Hosted application logging for a Postgres SaaS API should preserve enough evidence to compare media experiment cohorts before it preserves every searchable message. The bill needs to be decomposed into collection, ingestion, indexed storage, retained copies, and searches; the largest byte count is a useful starting point, although the dominant charge still depends on the hosting contract.

TL;DR: Count experiment outcomes before filtering diagnostic logs, keep the cohort assignment version with those counts, and give verbose messages a shorter searchable lifetime. For a European SaaS API with database calls, background workers, and scheduled jobs, choose a hosted logging service by whether it can preserve that evidence boundary and explain its regional handling. A low advertised ingestion rate cannot establish either property.

Consider an explicitly hypothetical retention budget: a media service produces 100 GB of diagnostic logs per day, and the design retains all of them in searchable form for 30 days. Ignoring compression, replicas, metadata, and index expansion, that is 3,000 GB of logical retained payload at steady state. Making that diagnostic window seven days changes the term to 700 GB. These are arithmetic assumptions, not a measured workload or a quote. The change moves retained payload; it does not reduce the original ingestion volume, establish the resulting invoice, or prove that seven days is enough for a weekly experiment review.

That last qualification matters. The architecture has to distinguish messages that explain a failed media processing job from evidence that determines whether the experiment worked.

## What should hosted application logging keep for a SaaS API cohort comparison?

Start with the decision: did a new media processing policy change the completion rate for the assigned tenant cohorts? Define the eligible population, assignment version, observation window, and terminal outcome before choosing log fields. Otherwise a searchable collection of success messages can look persuasive while quietly excluding jobs that never emitted a final message, and two cohorts can appear different merely because one produces more diagnostics per job.

Count jobs first.

The proposed measurement unit here is one eligible logical job, identified before its first execution attempt. A retry belongs to that job; it does not create another successful experimental subject. Keep attempt identifiers for diagnosis, but join terminal outcomes to the original assignment and report jobs with no terminal outcome separately. A scheduled job that discovers work needs a distinct execution identity too, so that a scheduler retry cannot silently double the experiment denominator. These are requirements for this design, not claims about a particular scheduler's behavior.

Choose the weighting deliberately. A job-weighted completion rate lets a large tenant contribute more observations, whereas a tenant-weighted comparison gives each eligible tenant a different influence on the result. Neither calculation answers every media experiment. Write the selected rule alongside the result and keep cohort membership stable for the comparison window, with assignment changes represented by a new version.

Successful diagnostic delivery is a separate measurement. If one cohort loses more messages during a collector interruption, a comparison based on received success logs can confuse delivery quality with processing quality. Preserve expected job counts and reconcile them with received outcomes before interpreting the experiment. Missing evidence should remain visible as missing evidence.

## Spend searchable retention on diagnostic value

The useful reduction is a policy change, not a promise that fewer bytes always yield an equivalent bill. First separate the compact experiment evidence from verbose execution context; then shorten the latter's searchable lifetime if the incident response window supports it. Reducing ingestion requires an additional change at collection or export, and that creates a different risk because discarded context cannot be recovered by extending retention later.

The trade-off is explicit: shorter searchable retention sacrifices historical debugging detail. This approach is not suitable for a review process that requires every raw event after expiry; choose a longer window or a tested archive instead. It won't recover discarded context. Those limitations belong in the acceptance criteria, alongside the capacity reduction.

| Evidence class | Proposed retention decision | Signal gained | Information surrendered |
| --- | --- | --- | --- |
| Assignment and eligibility records | Retain through the experiment review and agreed audit window | Reconstructs cohort membership and denominators | Longer retention increases governance and storage work |
| Deduplicated terminal outcomes | Retain through the same comparison window | Supports reproducible completion counts | Does not explain every execution path |
| Verbose successful attempt messages | Use a shorter searchable window | Keeps recent debugging context accessible | Older successful paths become harder to inspect |
| Failure and missing-outcome diagnostics | Budget a separate investigation window | Helps explain cohort-specific gaps | Selective detail cannot reconstruct the full population |

The seven-day example belongs in the third row, subject to an explicit review requirement. If reviewers need raw successful-path context after that point, the proposed window is too short. An archive can be an alternative design, but retrieval delay, restoration work, access controls, and query preparation then become part of the incident procedure. An archive is useful only if the team accepts those terms and has exercised retrieval.

Durability and searchability deserve separate acceptance checks. Ask what an ingestion acknowledgment actually commits, how long accepted data takes to become searchable, what survives a regional interruption, and how expiry applies to replicas and retained copies. Do not infer these answers from a region selector. For a Europe-region requirement, document acceptable locations for ingestion, primary storage, copies, and support access, then require evidence for each boundary before sending production records.

## Keep cohort dimensions bounded and identities recoverable

The instrumentation guidance in [1] warns about metric cardinality. That is a useful boundary for this design: experiment version, cohort, and a bounded outcome vocabulary can describe aggregate results, while unrestricted job identifiers belong in an evidence record or diagnostic lookup. Applying that distinction to logs is an architectural choice; the source does not establish any logging service's index behavior or retention guarantees.

Do not make tenant identifiers public by habit. Use the minimum identity needed for authorized reconciliation, define who can resolve it, and exclude media payloads and credentials from diagnostic records. A redaction policy that removes the only join key can destroy the experiment comparison, so validate permitted joins using representative records before deployment. Privacy review and measurement design need the same schema on the table.

For this note, a sufficient evidence record contains an experiment version, an assigned cohort, a logical job identifier, and a terminal outcome. A production design also needs its event time, schema version, and a documented rule for late arrivals. Do not silently merge records from different assignment versions or compare a closed window with a still-arriving one.

## A minimal reducer makes the evidence boundary explicit

The following Python example represents terminal evidence exported by the application. It accepts one terminal outcome per logical job and assignment version, removes exact repeats, and stops on conflicting evidence. The diagnostic retention policy runs separately, after this evidence has been durably accepted under the application's chosen contract.

```python
from collections import Counter


def summarize(records):
    seen = {}
    counts = Counter()
    for record in records:
        version = record["experiment_version"]
        job_id = record["job_id"]
        cohort = record["cohort"]
        outcome = record["outcome"]
        if cohort not in {"control", "treatment"}:
            raise ValueError("Unknown cohort")
        if outcome not in {"completed", "failed"}:
            raise ValueError("Unknown terminal outcome")

        key = (version, job_id)
        evidence = (cohort, outcome)
        if key in seen:
            if seen[key] != evidence:
                raise ValueError("Conflicting terminal evidence")
            continue
        seen[key] = evidence
        counts[(version, cohort, outcome)] += 1
    return counts


example = [
    {"experiment_version": "v1", "job_id": "media-001",
     "cohort": "control", "outcome": "completed"},
    {"experiment_version": "v1", "job_id": "media-001",
     "cohort": "control", "outcome": "completed"},
    {"experiment_version": "v1", "job_id": "media-002",
     "cohort": "treatment", "outcome": "failed"},
]
assert sum(summarize(example).values()) == 2
```

This is a reducer for a small example, not a distributed ingestion implementation. Its in-memory identity set grows with the number of jobs, it has no restart persistence, and it cannot count eligible jobs that never appear in its input. Production reconciliation needs persistent uniqueness enforcement, an eligibility source, and a policy for conflicting terminal evidence. The two unique outcomes above demonstrate deduplication; they establish no experiment effect.

Test the boundary.

Before rollout, replay duplicates, inject conflicting outcomes, remove a terminal record, and deliver an outcome after the observation window closes. Check that the denominator remains tied to eligibility, conflicts are surfaced, and late evidence follows the declared reporting rule. Deploy schema changes with an overlap period in which the reader understands both versions; a collector accepting bytes is insufficient evidence that the analysis still works.

## Set the hosted logging acceptance rule before expiry

Evaluate a hosted service with the application's own bounded test corpus: API events, database-operation diagnostics, worker retries, and scheduled-job executions, all carrying permitted correlation fields. Require searches by experiment version, cohort, logical job, and time window. Measure search visibility delay and missing-event detection under the intended load, and establish what happens when export is slower than production. A bounded queue with a declared overflow policy is easier to reason about than an undocumented assumption that logging never falls behind.

Appender mechanics illustrate why this matters. The Logback appender documentation [2] describes output components and asynchronous delivery concerns in a Java logging system; it is background evidence about delivery boundaries, not a Python or JavaScript configuration recipe. For the application's actual runtime, inspect the chosen transport's queue, blocking, flushing, and shutdown behavior directly. Record whether application latency or diagnostic completeness gives way under pressure, and verify that the experiment evidence follows its separate acceptance contract.

Operationally, watch accepted evidence counts, duplicate and conflict counts, missing outcomes, export backlog, and the age of the newest searchable record. Assign ownership for investigating each discrepancy. Request billing terms for the same corpus and retention policy, including searches and retained copies, so that the team can connect a charge to a resource decision without turning an experiment review into a price comparison.

The deliberate deletion is verbose successful-attempt context after its diagnostic window. What remains should support cohort membership, eligibility, deduplicated outcomes, and a visible account of missing evidence; it should not pretend to preserve every detail of an old execution. When an incident reaches beyond the retained context, reconstruction will be limited and reproduction may be necessary. Accept that loss explicitly, or lengthen the window before the data expires.

## Further reading

References:

1. Prometheus, instrumentation best practices. Supports the discussion of metric cardinality and instrumentation boundaries: https://prometheus.io/docs/practices/instrumentation/
2. Logback, appenders manual. Background on logging output components and asynchronous delivery considerations; its implementation context is Java: https://logback.qos.ch/manual/appenders.html
