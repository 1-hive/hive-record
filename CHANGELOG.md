# Changelog

## [1.7.0] — 2026-12-17

Amendment A9 (SPEC §24.6, §28, Appendix D): `ext.cost` on `task.reported`, `task.result_posted` and `review.recorded` may carry `api` {tokens, usd_micros?}, the part of the cost billed per token through an API key rather than a subscription, in the `1-hive` profile 1.4.0 and the `proto-hive` profile 1.3.0. Recorded, never used to decide; the fold doesn't sum it. No code change; fixtures `proto-hive/happy-path` (carried, and two refusals) and `1-hive/goal-happy-path` (0 on a result); every fixture rebuilt for the new policy pin. Found in the proto-hive, where `usd_micros` was always a list price and the operators needed to watch the part really paid per token.

**Rollout:** record `hive.policy_changed` to the policy pinned at `spec-v1.0-a9` (`deploy/apply-policy.sh` with `HIVE_RECORD_REF=v1.7.0`); no gateway restart is needed. Clients retry without `api` on `SCHEMA_INVALID`, so either order is safe.

## [1.6.0] — 2026-12-09

Amendment A8 (SPEC §18, §19.3, §24.5, §25, §27, §28, Appendix D).

- **`task.noted`:** the chief of staff, an operator or a coordinator sends a note to a task's owner: `message` (1–4000 characters), optional pin(`context`), in `assigned`, `in_progress`, `blocked` or `in_review`, with no state change. The fold counts notes (`ext.notes`) and records the last one (`ext.last_note` {position, by, at}); the text stays in the event. Delivered by the owner's runtime, like `task.nudged`. In the `1-hive` profile 1.3.0 and the `proto-hive` profile 1.2.0; new effect `record_note`. Found in the proto-hive, where 22 of 26 cancellations were re-files (`<id>-v2`) made only to deliver a message. New fixture `1-hive/notes`; `proto-hive/happy-path` carries a note; every fixture rebuilt for the new policy pin.
- **The gateway survives a lost database connection.** It used one connection for its lifetime and never reconnected, so after a drop every write failed until a restart (27.5 hours on the proto-hive). Now an append that fails with a connection error reconnects, reloads the fold from the table and runs once more; an append whose COMMIT went through before the connection died is found in the table and returned, not repeated. Positions stay gapless and an idempotency key is used once. If the database stays unusable, writes and reads get a JSON `503` (`status: unavailable`), not a 500. The connection gets libpq keepalives and a connect timeout unless the URL sets them. The SSE stream sends only events the table has.
- **`GET /v1/health` reads the database** (generation and head, inside a transaction, reconnecting once) and returns `503` when it can't, so a watchdog can detect a gateway that is up but can't record. `hive health` exits 1 unless the status is `ok`.
- Tests (`test_pg.py`): a write after the gateway's server process is killed (`pg_terminate_backend`), a connection lost mid-append, a lost COMMIT acknowledgement, and health and writes during an outage (the gateway role unable to log in) and after it.

**Rollout:** upgrade the gateway to 1.6.0 and restart it (no database migration). Then, for `task.noted`, an operator records `hive.policy_changed` to the policy pinned at `spec-v1.0-a8` with the hive's current profile (`deploy/apply-policy.sh` in the 1-hive and proto-hive deploy repositories, with `HIVE_RECORD_REF=v1.6.0` or `spec-v1.0-a8`: the same commit). Doing it in the other order is refused (`POLICY_INVALID`) and changes nothing. Once the hive is on the new policy, a gateway older than 1.6.0 can't load its log.

## [1.5.1] — 2026-11-18

`hive emit` names the model that wrote a question, report, result or review (A7) when the hive's profile takes it (`1-hive` ≥ 1.2.0, `proto-hive` ≥ 1.1.0, from the gateway's health; never sent to an older one): `--model`; else the last assistant message in `HIVE_MODEL_STREAM`, a JSON-lines log of the agent's model messages in Claude Code's `stream-json` format (a harness writes a message before it runs the commands it calls, so that is the message that ran `hive emit`); else `HIVE_MODEL`, the model the agent's harness was started with. Nothing when none says; `--model ""` sends none; an `ext.model` given in `--data` is kept. Tests in `test_cli.py` and `test_cli_offline.py`.

## [1.5.0] — 2026-11-18

Amendment A7 (SPEC §24.6, §28, Appendix D): `task.blocked`, `task.reported`, `task.result_posted` and `review.recorded` take an optional `ext.model`, the model that wrote the event's content as the actor's harness reported it, in the `1-hive` profile 1.2.0 and the `proto-hive` profile 1.1.0. Recorded, never used to decide. No code change; fixtures `proto-hive/happy-path` and `1-hive/goal-happy-path` carry it; every fixture rebuilt for the new policy pin.

## [1.4.0] — 2026-10-20

Amendment A6 (SPEC Part III, Appendix D): the `proto-hive` profile 1.0.0, `1-hive` without goals, for hives whose work is assigned only through a chief of staff. No code change; fixture `proto-hive/happy-path`; every fixture rebuilt for the new policy pin.

## [1.3.0] — 2026-10-20

Amendment A5 (SPEC Appendix D): every request may carry a `cause`, the event or the outside reference it responds to; a cited event must exist at a position the actor had seen (`UNKNOWN_CAUSE`). Recorded, never used to decide. Core legality table 1.3.0 (one new code); `hive emit --cause-event`, `--cause-external`; fixture `core/cause`; every fixture rebuilt for the new policy pin.

## [1.2.0] — 2026-10-13

Amendment A4 (SPEC Appendix D): `route.decided` takes an optional `runtime`, where the attempt ran. Core legality table 1.2.0; fixture `core/routing` covers it; every fixture rebuilt for the new policy pin.

## [1.1.0] — 2026-10-03

Amendment A3 (SPEC Appendix D): R0 pin format v2, and code and base refs on 1-hive results. Needs `hivepin` 2.0.0.

- **Pins:** refs take v1 or v2 pins. A v2 policy pin must carry the policy directory as its path; it is resolved through the registry and re-hashed on every load.
- **Profiles:** `repeatable_rels` and `ancestry` (admission-only checks that one pin's commit is an ancestor of another's), for an extension's own rels and codes. `schemas/profile-v1.schema.json` gains both as optional fields.
- **1-hive profile 1.1.0:** `task.created` takes `ext.repos`; `task.result_posted` takes `code` and `base` refs, with the condition `code_matches_repos` and the ancestry check base → code. New codes `CODE_MISSING`, `CODE_OUT_OF_SCOPE`, `CODE_BASE_INVALID`.
- **Fixtures:** the fixture repository gains a second published commit; every fixture rebuilt; new fixture `1-hive/code-refs`. `FixtureRepo` rebuilds the repository when `make-repo.sh` changes.
- `gateway.started` reports the loaded policy's tree digest (it read the v1 pin's `content_digest`, which v2 pins lack).

## [1.0.0] — 2026-09-30

Released after its first real adoption: 1-hive, 3 goals and 138 events, every signature re-verifying (`docs/adoption/1-hive.md`). R1 and R2 are done by the release plan's definition.

- `hive fold` and `hive verify-log`: `--registry` materializes the policy trees a log pins, and a missing tree is a clean error instead of a traceback (SPEC amendment A2).
- SPEC: amendment A1 (`route.` family, core table 1.1.0) and A2 (standalone fold across policy changes).
- `docs/adoption/1-hive.md` rewritten from a plan into the adoption record.

## 1.0.0.dev0

- **Amendment A1** (2026-09-29): the `route.` family (SPEC Appendix D) for the router (R8): `route.table_pinned`, `route.mode_set`, `route.decided`, `route.waiting`, `route.canary_recorded`, `route.drift_detected`, recorded by an `instrument`. Core legality table 1.1.0; fixture `core/routing`; every fixture rebuilt for the new policy pin.

First implementation of SPEC v1.0-draft.5 (R1 + R2).

- **`SPEC.md` frozen as v1.0** (2026-09-28). Later changes are numbered amendments in its Appendix D.

- `SPEC.md` draft.4: signing over canonical body bytes, integer-only numbers (`usd_micros`), bootstrap registering the first operator, proposal application details, registry digest, precise mirror-mode scope, explicit table format, state and fixture format (Appendix B).
- `SPEC.md` draft.5: the exception path (§12.6): `arbiter` class, `exception` entity and events, `exceptable` rules and waivable codes; a grant admits the exact refused request under its original signature.
- `schemas/`: request, envelope, legality table and profile schemas.
- `policy/`: the core legality table with one schema per event type, and the `1-hive` profile.
- `fixtures/`: 10 core and 6 `1-hive` golden fixtures, built by `fixtures/build.py` against the deterministic `fixtures/make-repo.sh` repository.
- `hiverecord`: the fold engine and gate (one rule drives both), hivepin pin admission and policy resolution, the Postgres store (roles, append-only trigger, advisory-lock append, export, restore), the Starlette gateway (signed writes and reads, SSE), the signed client, the `hive` CLI, scratch hives in rootless Podman, and log re-verification.
- Tests: golden replay (in memory and through the real gateway and database), standalone fold, signature re-verification, §13.3 extension refusals, property tests under both profiles and both modes, storage and concurrency guarantees, and a CLI walkthrough.
