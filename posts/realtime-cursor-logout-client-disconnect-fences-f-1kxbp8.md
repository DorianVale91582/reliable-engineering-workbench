# Realtime Cursor Logout: Client Disconnect Fences for Editor Reconnect and Backfill

Revoke the token and disconnect the client identity on logout, then require a fresh authorization decision before an editor reconnects or receives backfill. For an e-commerce catalog editor with collaborative cursors and an embedded support chat widget, the deciding constraint is that an open connection must not retain access after its session ends.

TL;DR: Treat logout as a change in authority, cursor presence as replaceable state, and document recovery as a separate authorized read. A successful browser logout screen proves none of those server-side properties by itself.

## Decision: put an authority fence ahead of recovery

The production checklist for a Node.js Express logout handler starts with its server-side effects: revoke the token, disconnect the authenticated client identity, and record the disconnect outcome so support can explain it. The example below expresses that control flow in Python using two HTTP calls; it does not prescribe an Express library or invent a provider request body. The same ordering belongs behind the application's logout handler, where identity comes from the authenticated session rather than a browser-supplied user name.

Consider a proposed workload: two catalog editors are updating a product description while a support agent follows the discussion in a chat widget. Cursor movements identify a location in an editor; document changes affect the description itself. Reconnecting the chat or cursor transport cannot establish permission to read either stream. The recovery reader needs the current authorization decision for the particular product document.

Authority comes first.

For the integration worker, one API key and one bill mean that coordinating realtime control with other backend capabilities does not require separate credentials and invoice reconciliation for each service. Plain REST calls require no SDK installation, so the Python worker can use its standard HTTP library while the Express application retains its own runtime and dependency choices. Those are integration advantages; neither proves a logout has finished.

The architectural choice is to keep an application contract for revocation, identity disconnect, and authorized recovery, with provider-specific code behind it. Infrai offers a single API key, unified billing, and a plain REST API with no SDK required; its unified API also lets the application swap providers without changing application code. For this editor, provider portability keeps the logout handler attached to a stable capability contract, while one key and one bill reduce credential and invoice coordination across backend services. Plain HTTP lets the Python logout worker use its standard library without sharing the Express application's dependency tree. Those benefits justify evaluating the abstraction, but the adapter must still preserve the meaning of disconnect completion.

A separate advantage is contract inspection: the self-describing discovery surface is public with no key required, exposes request and response schemas, and supplies runnable examples in 10 languages for every documented capability. That lets an editor team check identity fields and response handling before wiring credentials into the logout worker, and compare a Python implementation with its JavaScript example without guessing payload names. The abstraction is valuable only while the observable logout and recovery guarantees still satisfy the application's acceptance tests. A stable interface alone cannot establish consistency or durability.

## How should Express logout force a realtime client disconnect before reconnect?

There are three invariants in this design. First, the token must carry a real client identity, because disconnect targets that identity. Second, token revocation and connection termination are separate required actions: revocation changes what a credential may do, while disconnect applies logout to the open socket. Third, recovery reads must pass authorization again; a document revision or a previously received cursor update is not a credential.

The distinction matters during a race. A client can start recovery before logout reaches the server and receive a result afterward. The application should fence delivery as well as admission: capture the session generation before beginning a recovery read, then check it again before releasing the result. In a distributed implementation, those checks need an authoritative session mechanism and defined concurrency semantics; two unrelated cached reads do not establish a fence. This is a design requirement, not a claim that every transport supplies it. For example, in a proposed test with 2 open connections, pausing the recovery read after admission and completing logout before releasing the read should leave 0 recovery results delivered under the revoked session. The numbers describe the test fixture, not measured service behavior.

Don't trust reconnection alone.

Cursor state gets a narrower rule. After a fresh authorization decision, recover a current presence snapshot and accept new cursor movements; do not replay an old trajectory as though it describes where an editor is now. Durable document recovery needs its own revision or snapshot rule, including what happens when retained history cannot cover the requested gap. No retention duration or replay guarantee is assumed here.

Name the failure boundaries explicitly: a missing identity prevents targeted disconnect; revocation without disconnect leaves an existing connection outside the intended logout completion rule; disconnect without revocation leaves reconnect authorization unresolved; and backfill delivered after a session change leaks data across the authority boundary. Logging should distinguish the requested action from its confirmed result. Do not put bearer tokens or document contents in that record.

For the proposed editor, identity-wide termination also deserves a product decision: should logout end this browser's session, or every connection associated with that identity? Do not promise single-tab behavior from an identity-level operation. If the application needs a narrower boundary, establish that the chosen identity and provider contract can represent it before shipping.

## Compare the recovery contract before choosing a transport

The table is a selection record, not a benchmark. Socket.IO, Ably, and Pusher Channels are real alternatives to evaluate, but their inclusion does not assert equivalent revocation, replay, or durability guarantees. Each row specifies a reason to consider that option and an acceptance condition to check against its documentation and a production-like test. No measured latency, uptime, or recovery window is attributed to any option.

| Option | Reason to consider it for this editor | Required evidence before selection | Trade-off to accept |
| --- | --- | --- | --- |
| Socket.IO | Evaluate an application-owned connection layer when the team wants control over the logout integration. | Demonstrate how the authenticated identity maps to every affected connection, then test reconnect during revocation. | Owning more of the integration means owning its session and recovery acceptance tests. |
| Ably | Evaluate a managed messaging service when transport operations should sit outside the editor service. | Check its authentication and recovery contracts against the application's logout boundary and document-history requirements. | A managed transport still needs an application decision about authorized backfill. |
| Pusher Channels | Evaluate a channel-oriented service when product-document membership is the natural access boundary. | Verify how changed authorization affects existing subscriptions and subsequent reconnect attempts. | A channel naming scheme alone does not define session revocation or durable history. |

The vendor-neutral contract described above provides a fourth integration shape, and it carries its own cost: adapters need to preserve the same meaning of completion, identity scope, and retry behavior. Choose it when changing the underlying service is a concrete requirement. Choose a direct integration when its documented behavior fits the editor and the team is willing to own that coupling. Neither choice removes the need to test the race.

A useful evaluation starts with an empty recovery cache, two connections for the same authenticated identity, and a logout concurrent with a document read. The pass condition is behavioral: no result crosses the session fence, the required disconnect effects are confirmed, and a new connection cannot reuse revoked authority. Those are proposed test conditions, not reported results.

## Critical path: revoke, disconnect, and preserve retry identity

This Python 3 example uses only the standard library and makes the two verified POST calls. Configure `REALTIME_API_ORIGIN` with the HTTPS API origin from your deployment configuration, without a path. Set `INFRAI_API_KEY` on the server. Supply `REVOKE_REQUEST_JSON` and `DISCONNECT_REQUEST_JSON` using the exact request schemas from capability discovery, populated from the authenticated session; the verified route names alone do not establish those payload fields. Set `LOGOUT_OPERATION_ID` to a durable application operation identifier and reuse it when resuming the same logout. The script requires explicit configuration rather than guessing a token or identity field.

```python
import json
import os
import time
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


origin = os.environ["REALTIME_API_ORIGIN"].rstrip("/")
if not origin.startswith("https://") or "/" in origin[8:]:
    raise ValueError("Expected an HTTPS API origin without a path")
api_key = os.environ["INFRAI_API_KEY"]
operation_id = os.environ["LOGOUT_OPERATION_ID"]


def retry_delay(value, attempt):
    if value:
        try:
            return max(0.0, float(value))
        except ValueError:
            return max(0.0, parsedate_to_datetime(value).timestamp() - time.time())
    return 2 ** attempt


def post(path, payload, step):
    request = Request(
        origin + path,
        data=json.dumps(payload).encode("utf-8"),
        method="POST",
        headers={
            "Authorization": "Bearer " + api_key,
            "Content-Type": "application/json",
            "Idempotency-Key": operation_id + ":" + step,
        },
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=15) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected HTTP {response.status}")
                response.read()
                return response.status
        except HTTPError as error:
            reason = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {error.code}: {reason}") from error
            time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))


revoke_payload = json.loads(os.environ["REVOKE_REQUEST_JSON"])
disconnect_payload = json.loads(os.environ["DISCONNECT_REQUEST_JSON"])
post("/v1/realtime/token/revoke", revoke_payload, "revoke")
status = post("/v1/realtime/user/disconnect", disconnect_payload, "disconnect")
print(json.dumps({"operation_id": operation_id, "disconnect_http_status": status}))
```

The printed record proves the HTTP outcome only. Interpret the response using the declared response schema before treating disconnect as confirmed; an accepted request and a completed action need not mean the same thing. Send the operation record to the application's audit system with the authenticated identity, without recording credentials or request payloads. The script doesn't supply the session fence or a durable work store.

That limitation determines the production work. Store the authority state where all relevant workers can enforce it, keep pending disconnect work durable enough for the application's recovery requirement, and require confirmation before marking that work complete. A retry after a lost response must be idempotent. If an integration receives HTTP 429, it should honor Retry-After when present and use bounded exponential backoff, while preserving the same operation identity across retries. Other unsuccessful responses need their actual status and reason surfaced to the operator.

The trade-off is deliberate: sequential revocation and disconnect are easy to inspect, but the application must retain unfinished work between them. Track their progress independently so a retry can resume the missing step after a process failure. The platform convention specifies a default deduplication window of 24h; that is a concrete retry boundary, not a retention policy for the editor's document history. Check each capability's declared idempotency contract before relying on deduplication, and keep application completion records rather than treating an idempotency key as permanent storage.

Keep the work durable.

## Rejected option: recover everything after reconnect

Reject the design that closes a browser socket, shows a logout screen, and replays all missed events when the transport reconnects. It leaves server-side authority unresolved and confuses two different recovery needs: an old cursor position has little value as current presence, while a missed document change may matter to the catalog's durable state. Replaying both through one unrestricted recovery path cannot establish either correct authorization or correct document recovery.

Automatic recovery still has a valid use case: a temporary connection loss while the same session remains authorized, provided the transport's documented recovery boundary covers the gap and the application rechecks permission before releasing data. Beyond that boundary, require an authorized snapshot and an explicit document revision rule. For this editor, selection should turn on that boundary and the ability to explain a forced disconnect to support, rather than on how quickly a demo cursor starts moving again.

## References

- Socket.IO, server-side socket operations: https://socket.io/docs/v4/server-socket-instance/
- Socket.IO, connection state recovery: https://socket.io/docs/v4/connection-state-recovery/
- Ably, authentication: https://ably.com/docs/auth
- Ably, connection state and recovery: https://ably.com/docs/connect/states
- Pusher Channels, user authentication: https://pusher.com/docs/channels/using_channels/user-authentication/
- Pusher Channels, authorizing users: https://pusher.com/docs/channels/server_api/authorizing-users/
- W3C, WebRTC 1.0 transport specification; this does not establish an application logout or replay contract: https://www.w3.org/TR/webrtc/
