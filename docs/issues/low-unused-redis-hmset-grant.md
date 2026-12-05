# Unused HMSET grant on the Session Gateway `redis-session` ACL

- **Severity:** Low
- **Owner:** orchestration
- **Status:** Open. Re-verified against source on 2026-11-18.
- **Source:** 2026-11-09 independent implementation review C8; 2026-11-18
  issue triage

## Problem

The Session Gateway ACL grants `+hmset`
(`kubernetes/infrastructure/redis-session/start-redis.sh:16`). No Session Gateway code
issues it:

- session and OAuth-state writes are `HSET` inside Lua (`create-session.lua`,
  `conditional-update.lua`, `RedisAuthorizationRequestRepository.java:81`);
- reads use `opsForHash().get` / `.entries` (`HGET` / `HGETALL`), for example
  `SessionWriter.java:164`, `SessionReader.java:48` and
  `RedisAuthorizationRequestRepository.java:305`;
- no `opsForHash().putAll`, which would issue `HMSET`. The only `putAll` calls
  in `src/main` (`OAuth2ClientConfig.java:212`, `:215`) act on in-memory
  attribute and parameter maps, not on Redis.

Session Gateway uses its own Lua scripts and has no Spring Session Redis
repository that could issue `HMSET` indirectly.

`scripts/smoketest/verify-credential-isolation.sh:579` asserts that `HMSET`
on `oauth2:state:*` succeeds, which locks the unused grant in.

`docs/development/local-environment.md:696` lists `hmset` among the commands
Session Gateway issues. That contradicts the same paragraph's rule that it
gets only the commands it issues.

## Proposed fix

- Remove `+hmset` from the Session Gateway ACL.
- Change the credential-isolation assertion to expect `HMSET` to be denied.
- Remove `hmset` from the command list in `docs/development/local-environment.md`.

## Acceptance

- Login, callback, heartbeat, logout and bulk revocation pass with the grant
  removed, and `ACL LOG` shows no `session-gateway` denials across them.
- The credential-isolation verifier asserts `NOPERM` for `HMSET`.
- The local-environment ACL description matches `start-redis.sh`.
