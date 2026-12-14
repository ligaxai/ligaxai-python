# Status

Last updated: 2026-11-09

## Plans

| Plan                      | Status      | Notes                                                                  |
| ------------------------- | ----------- | ---------------------------------------------------------------------- |
| Base template skeleton    | implemented | branch `project-base-setup`; gates green locally (see SUMMARY)          |
| Bootstrap to a real SDK   | implemented | `ligaxai` / `LigaX` / `LIGAX_*`                                         |
| Spec pin + codegen        | implemented | `public-api-spec-v0.1.0` copied from the platform repo; drift-checked   |
| Agent API v0.1 resources  | implemented | branch `feat/agent-api-v0.1` (local, unpushed); gates green             |
| Webhook endpoints + events | implemented | `feat/agent-api-v0.1` (local); spec re-pinned with `/webhooks` + `webhooks` section |
| Browser access (client tokens) | implemented | branch `feat/browser-access` (local); spec re-pinned with `/client_tokens` |
| End-user connections      | implemented | branch `feat/end-user-connections` (local); spec re-pinned `public-api-spec-v0.3.0` |
| Files + protocols         | implemented | branch `feat/files-and-protocols` (local, unpushed); spec `public-api-spec-v0.7.0` |
| No built-in base URL      | implemented | `base_url=` / `LIGAX_BASE_URL` required; `MissingBaseURLError`          |
| First PyPI release        | planned     | GitHub environments exist; needs the PyPI trusted publisher + switch    |

## Team activity

- 2026-11-09 — README rewritten as the user guide and PyPI page (researched against the
  OpenAI, Anthropic, Stripe and Resend SDKs, Diátaxis and agent-readable docs guidance):
  required configuration first, complete examples, an AI-assistant section, absolute links;
  `CONTRIBUTING.md` holds the developer material; a README test guards the examples.

- 2026-11-09 — no deployment host in the package: `DEFAULT_BASE_URL` removed, the base URL is
  required (`MissingBaseURLError`), the spec's `servers` is relative and `sync_spec.py` keeps
  it so, docs use `https://<your-ligax-host>`, and a test guards against a host reappearing.

- 2026-10-24 — CI gate (`ci-gate`) on `main` and `dev`, and an allow-list that closes
  pull requests from other logins. GitHub rulesets for `main`/`dev` are repository settings.
- 2026-12-14 — The allow-list workflow is gone. GitHub blocks `pull_request_target` in public
  repositories by default since 2026-12-02, so it failed to start on every pull request. The
  repository setting "Pull requests: Collaborators only" does the same job without a workflow.

- 2026-10-22 — files and protocols (platform Phases 7–8) on `feat/files-and-protocols`:
  spec v0.5.0; `client.files` (create/get/delete, multipart, 25 MB guard), run
  `attachments`, `webhooks.create(idempotency_key=)` with replay and `409` retry covered;
  README Files and MCP / A2A sections; 292 tests.

- 2026-10-22 — end users' own accounts (platform Phase 6) on `feat/end-user-connections`:
  `client.connect_sessions` (create/get/wait), `client.end_users.connections` (list/delete),
  typed `connection.created` / `connection.deleted` webhook events; spec v0.3.0; 266 tests.

- 2026-10-22 — browser access (platform Phase 5) on `feat/browser-access`:
  `client.client_tokens.create`, FastAPI `client_token_route`, client tokens accepted as
  `api_key`; `gen_types --check` location fix; 218 tests.

- 2026-10-22 — webhooks: `client.webhooks.*` (create/list/get/update/delete/test), typed
  `webhooks.verify()` generated from the spec's `webhooks` section, FastAPI
  `webhook_dependency`; 201 tests.

- 2026-10-22 — Agent API v0.1 on `feat/agent-api-v0.1`: runs (create/wait/stream/get/
  events/follow_events/cancel/resolve_interrupt), conversations, profiles, keys, usage;
  `RunStream` + UTF-16 `TextAssembler`; `run_stream_route`; 163 tests, 96 % coverage.

- 2026-10-22 — template scaffolded: tooling, core client, streaming + errors, tests +
  conformance, docs + CI. All gates pass on Python 3.11 locally.

## Known gaps

- Not yet exercised against a live platform: every test is mocked. First live check:
  `keys.self()`, then `runs.wait` and `runs.stream` against the dev platform.
- `sync_spec.py` still expects a GitHub release of a spec repo; v0.1.0 was copied by hand
  from `ligax-enterprise/docs/public-api/spec/openapi.json`.
- Enum fields (`run.status`, `profile.type`, …) are `Literal`s: a value the server adds
  later fails validation until the spec and SDK are bumped.
- 409 is still retried by the shared policy; none of the API's 409s are transient
  (`webhook_endpoint_limit`, `webhook_endpoint_disabled`, `end_user_connections_off`
  included) unless the server sends `x-should-retry: false` — the platform sends it only
  for the webhook-endpoint ones today.
- The `connection.*` webhook bodies are hand-written models; move them to the generator
  when the platform spec's `webhooks` section describes them.
- `webhooks.create` is retried on 5xx / transport errors like any POST, but the platform
  does not honour `Idempotency-Key` on `POST /webhooks`: a retried create can leave a
  duplicate endpoint whose secret was never seen.

- No `with_raw_response` / `with_streaming_response` accessors yet (in the research brief,
  deferred until a real resource needs them).
- `sync_spec.py` is untested by design (network); exercise it manually when the spec repo
  exists.
