# Bulk session revocation fails on a large session index

- **Severity:** Medium (raised 2026-11-18 from Low; implementation review: P2;
  independent review: Low-Medium). The file name keeps the original prefix.
- **Owner:** session-gateway; permission-service for the error message;
  orchestration for the emergency containment procedure
- **Status:** Open. The algorithm predates hardening (`55719f2` in
  session-gateway).
- **Source:** 2026-11-09 implementation review F3; independent implementation
  review C3; 2026-11-18 issue triage

## Problem

`../session-gateway/src/main/resources/redis/delete-user-sessions.lua:5-14`
loads every member of the user's index and passes them all to one
`DEL` through `unpack`. Redis's embedded Lua has a finite argument stack.

The 2026-11-09 implementation review ran the unchanged script on the
manifest-pinned `redis:7-alpine` (7.4.11). Each case had one existing session
hash; the other index members stood for expired sessions. The container had
no network, mounts, published ports or credentials:

| Index members | Result |
| --- | --- |
| 100 | `2` keys deleted |
| 8,000 | `ERR ... too many results to unpack`; session and index remain |
| 10,000 | Same error |

These counts demonstrate the failure. 8,000 is not the smallest failing size.

Index members are removed only on logout. Expired sessions leave stale
members.

## Mitigating factors

- The index TTL follows the 900s sliding session TTL. `create-session.lua:15`
  resets it with a plain `EXPIRE` to the full TTL on every login.
  `conditional-update.lua:31-35` extends it with `EXPIRE GT` on heartbeat, or
  with a plain `EXPIRE` when it recreates a missing index. The index expires
  15 minutes after the user's last login or heartbeat on any session. Normal
  use never comes near the limit.
- Login initiation is rate limited per remote address (burst 25, 1/s;
  `kubernetes/istio/ingress-rate-limit.yaml:69-76`).
- permission-service commits the deactivation before revocation, and heartbeat
  rechecks account status. Normally a session lives no more than one sliding
  TTL (15 minutes) after deactivation. A login or heartbeat whose
  authorization lookup started before deactivation can still create or extend
  a session afterward; see
  [Emergency Admin Containment](../architecture/security-architecture.md#emergency-admin-containment).

## Why Medium, not Low

The original assessment treated a large index as an accident of normal use.
Two points change that:

- **The attacker can cause it.** Anyone holding the user's credentials can
  grow the index on purpose. Each completed login adds a member and resets the
  index TTL. At the per-address limit, about 8,000 logins take about 2.2 hours
  from one address, and less from several. The IdP may add its own limit,
  which this repository does not control. A compromised account is exactly
  the case where revocation matters.
- **The operator fallback fails the same way.** Step 3 of
  [Emergency Admin Containment](../architecture/security-architecture.md#emergency-admin-containment)
  tells the operator to reuse the atomic deletion semantics of this same
  script. An index that defeats application revocation also defeats a
  verbatim operator run. Step 4's check for surviving hashes by `user_id`
  helps only if the operator reaches it.

The heartbeat recheck still bounds the exposure to about one sliding TTL after
deactivation, so this is not High. What is lost is immediate revocation, the
control's whole purpose, together with a failure message that says to retry.

The concrete defects are:

- an admin deactivation that fails on every retry;
- the `503` messages saying "retry is safe"
  (`../permission-service/src/main/java/org/budgetanalyzer/permission/service/UserService.java:181`
  and the OpenAPI description at
  `../permission-service/src/main/java/org/budgetanalyzer/permission/api/UserController.java:121`),
  which are false in this case;
- an emergency containment procedure that points operators at the same
  failing semantics.

## Proposed fix

- Delete in bounded batches (about 1,000 keys) inside the same Lua script,
  then delete the index and return the total. This keeps atomicity with
  concurrent session creation.
- Correct both permission-service messages, or make them accurate once
  batching lands.
- Skip pruning stale members (`SREM` on create): it makes every login cost grow with the
  index size and isn't needed once the delete is batched.
- In orchestration, update step 3 of Emergency Admin Containment in
  `docs/architecture/security-architecture.md` so that the operator procedure
  deletes in bounded batches. Until the session-gateway fix lands, warn that
  reusing the current script fails on a large index.

## Acceptance

- An index with at least 10,000 mostly stale members revokes all live
  sessions and removes the index.
- The existing concurrency and two-session lifetime tests still pass.
- Neither permission-service message promises that a retry succeeds when
  revocation cannot succeed.
- The Emergency Admin Containment procedure works on an index of that size.
