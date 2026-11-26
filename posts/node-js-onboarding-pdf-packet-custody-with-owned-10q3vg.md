# Node.js Onboarding PDF Packet Custody With Owned Templates Before You Sign

The storage bill for a media company's onboarding PDF packet API includes retained page images, generated forms, temporary assembly copies, searchable text, and recovery work. Start with retained bytes. In an illustrative workload of 100 packets with 12 scanned pages each, at an assumed 2 MiB per page, one image copy occupies 2,400 MiB; a second complete copy adds another 2,400 MiB. These are planning inputs, not measured compression ratios or a service quote.

**Short answer:** for a Node.js application that must fill, merge, and sign HR onboarding PDFs while making scanned documents searchable, keep template ownership explicit, sign the approved final assembly, and build the search index as a separately replaceable derivative. Reduce redundant intermediate image retention first. Preserve the original evidence and the template revision needed to explain what was signed.

That choice puts custody ahead of convenience. The engineering question is how much evidence the organization needs when a searchable rendering, a completed form, and a signed document disagree.

## Which onboarding PDF packet copies should the API retain?

Under those example assumptions, retaining two image copies rather than one doubles the image payload, before metadata, storage overhead, or replication policy enters the calculation. By comparison, an assumed 1 KiB of extracted text per page produces 1,200 KiB across the same workload. Text size will vary; the arithmetic exposes the input that dominates this particular model. Measure representative scans before adopting it.

Count the copies.

The change worth evaluating is a shorter lifetime for superseded assembly outputs. Suppose temporary packets remain for 30 days today and the proposed policy keeps them for 3 days. A steady arrival rate would reduce that temporary inventory to one tenth, assuming unchanged packet size and no exceptional holds. It would not reduce the signed archive by that amount. A retention argument that quietly includes permanent records in its savings calculation deserves skepticism.

For the media workflow, the retained objects serve different purposes: a scan preserves the received page, a filled form records answers in a template, an assembled packet fixes document order, and searchable text helps staff find a record. These are proposed application roles. ISO 32000-2 supplies the technical reference for PDF; organizational custody and deletion decisions still need their own explicit contract.

## Template ownership determines what can be reconstructed

A media employer may receive scanned employment documents alongside forms generated from its own templates. In the proposed design, the HR owner approves wording and revisions, while the application owns field mapping and assembly rules. The ingestion worker owns neither. This design requires review before extracted values populate a field that will later be signed, because a transcription candidate should not silently acquire the authority of the received document.

Do not let the latest template redefine an old packet. Assign each approved template an immutable revision identifier, record the mapping revision alongside it, and bind the assembly request to those revisions before work starts. This is an application requirement, not a promise made by a file format. If a worker resumes after deployment and resolves an unversioned template name again, the resulting packet could contain different wording even though the HR request appears unchanged. Call that failure mode template drift. A second failure mode is evidence substitution: a search result points to a reconstructed document as though it were the signed record. Give the original, final signed artifact, and search derivative distinct identities, with explicit relationships between them. Search may lead a reviewer to the record; signature review should retrieve the retained signed artifact.

| Retained object | Proposed owner and purpose | Benefit of keeping it | Cost of removing it |
| --- | --- | --- | --- |
| Received scan | Records owner preserves input evidence | Supports checking a transcription against the received page | Later OCR disputes lose their primary comparison |
| Approved template and mapping revisions | HR owns wording; engineering owns mapping | Explains how fields entered a particular form | Reassembly may require manual reconstruction |
| Superseded unsigned assembly | Processing workflow owns temporary output | Makes short-term diagnosis easier | Troubleshooting requires replay while inputs remain available |
| Final signed artifact | Records owner controls the authoritative record | Preserves the exact retained deliverable | A replacement generation cannot serve as the original artifact |
| OCR text and index entries | Search workflow owns a derivative | Provides discovery without opening every scan | Search must be rebuilt from retained permitted inputs |

The table is a custody proposal. Legal retention periods and required signature assurance are acceptance criteria to obtain from responsible owners, not numbers to infer from storage capacity.

## Bind filling and merging before requesting a signature

Use the API boundary to freeze intent. A packet request should identify the approved template revision, field-mapping revision, ordered input documents, and destination record identifier. Fill the approved forms, merge the intended documents, review the candidate, and only then submit that candidate to the signature step. If review changes a field or adds a page, create a new candidate and repeat approval.

The order is deliberate. Signature checking must be evaluated against applicable PDF signature semantics and the actual bytes being reviewed; treating an arbitrarily edited or regenerated file as equivalent to the signed original is an unsafe application assumption. ISO 32000-2 is the format reference for evaluating PDF structures and signature handling. It does not remove the need to test the implementation against the workflow's acceptance requirements.

The Python example below builds only an input manifest, which a Node.js orchestrator could request from a worker. It does not fill forms, merge PDFs, perform OCR, or validate signatures. Its narrow purpose is to make input order and revisions part of a deterministic identity so that a reordered input list cannot pass unnoticed as the same request.

```python
import hashlib
import json


def packet_manifest(record_id, template_revision, mapping_revision, inputs):
    manifest = {
        "record_id": record_id,
        "template_revision": template_revision,
        "mapping_revision": mapping_revision,
        "inputs": [
            {
                "position": position,
                "document_id": document_id,
                "sha256": hashlib.sha256(payload).hexdigest(),
            }
            for position, (document_id, payload) in enumerate(inputs)
        ],
    }
    encoded = json.dumps(
        manifest, sort_keys=True, separators=(",", ":"), ensure_ascii=True
    ).encode("utf-8")
    return manifest, hashlib.sha256(encoded).hexdigest()
```

Hashing inputs is insufficient by itself.

The completed field values and generated candidate also need bindings in the full workflow; access controls must protect them, and an approval record must identify the candidate actually reviewed. Avoid logging employee field values merely to make retries easier.

Keep a completed candidate's identity through retry handling. A timed-out signature request should enter a reconciliation state until the workflow can determine its outcome under the selected interface's documented contract. Blindly starting another signature operation creates a duplicate-request failure mode; assuming success creates a missing-record failure mode. Neither is solved by storing another PDF.

## Make search disposable without making evidence disposable

For scanned media hiring records, test discovery separately from document assembly. A useful acceptance fixture contains a scan with a deliberately known transcription target, two input documents whose order matters, and a template revision with a changed field location. These are proposed test cases, not benchmark results. Check that search resolves to the correct retained record, a changed mapping cannot reuse an old approval, and reordering inputs changes the request binding.

Then test deletion.

After a temporary object's retention period expires, verify that its absence does not prevent retrieval of the final signed artifact. Test an OCR rebuild from the retained source under the organization's access policy, and check that source deletion also invalidates any derivative that policy requires removed. A stale index entry is a deletion failure even if the main storage location is empty.

Deployment should keep template approval independent of worker rollout. A new OCR or rendering implementation can produce a new derivative version; it should not silently replace an approved candidate or overwrite a retained original. Observe queue age, retry counts, unresolved signature outcomes, deletion completion, and bytes retained by artifact role. These measurements distinguish processing delay from accumulation caused by retention policy without placing employee text in routine logs.

There is an operational trade-off: more identities to track, explicit approval states, and recovery procedures that distinguish rebuilding search from recovering evidence. That complexity buys an inspectable answer to a concrete question: which object does this search result represent, and who authorized its transformation?

## Deliberately stop retaining superseded intermediates

Choose the processing interface by whether the organization can own template revisions, retrieve the approved final artifact, reconcile uncertain operations, and apply deletion rules to each artifact role. Require representative fill, merge, signature, and OCR fixtures before accepting an implementation. A list of supported operations cannot establish those properties.

The proposed retention reduction stops keeping superseded unsigned assemblies after the approved diagnostic window and allows replaceable search derivatives to expire under policy. It keeps designated source evidence, approved template and mapping revisions, the final signed artifact, and required custody records. There is no universal retention duration here.

The limitation appears during recovery. Losing an intermediate can turn a quick inspection into a replay, and that replay may produce a different rendering after software changes; label it as a reconstruction. If policy also requires deleting source scans, later OCR reconstruction may become impossible. Approve that loss before deletion. Storage reduction is useful only when the organization understands which future questions it has chosen to stop being able to answer.

## References

ISO 32000-2 is the PDF format reference used here. The custody boundaries, illustrative arithmetic, manifest design, and retention choices are proposed engineering methods; the standard does not supply application-specific retention periods or validate this workflow.

- ISO 32000-2 — Portable Document Format: https://www.iso.org/standard/75839.html

## Further reading

- ISO 32000-2 — Portable Document Format: https://www.iso.org/standard/75839.html
