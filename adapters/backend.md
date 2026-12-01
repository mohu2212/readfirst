# Adapter: Backend / APIs

Covers Node (Express, NestJS, Fastify), Laravel/PHP, Django/FastAPI, Spring, Go, Rails and similar.

**Detect first, then follow.** Framework, layering (controllers/services/repositories, modules), ORM/query builder, validation library, auth mechanism, error-response format, job/queue system, migration tool and test setup.

## Checks
- **Generated code**: protobuf/gRPC stubs, OpenAPI server stubs, ORM-generated clients and models, sqlc/ent output — edit the `.proto`, spec, schema or query files and regenerate; never patch the stubs.
- **Validation**: every input validated at the boundary (body, query, params, headers, files); reject unknown fields where the project does.
- **AuthN/AuthZ**: every new endpoint authenticated as intended; authorisation checks ownership/role, not just "logged in"; no IDOR (accessing another user's resource by changing an ID).
- **Database**: N+1 queries, missing indexes for new filters/sorts, transactions around multi-step writes, migrations that lock big tables, reversible migrations, no raw SQL with string concatenation.
- **Errors**: consistent error format; no stack traces or internals leaked to clients; correct HTTP status codes; errors logged with context, not secrets.
- **Idempotency and concurrency**: retries safe for payments/orders/webhooks; race conditions on counters and balances; unique constraints instead of check-then-insert.
- **Contracts**: response shape changes are backwards compatible for existing clients (mobile apps in the field can't update instantly); version or deprecate otherwise.
- **Config**: secrets from env/secret manager, never hard-coded; sensible timeouts on outbound calls; rate limits on auth and expensive endpoints.
- **Jobs**: queued work idempotent, retries bounded, failures visible.

## Verify with
Unit and integration tests, the migration run on a local/test DB (up and down), and a real request against a local server (curl/HTTP client) for changed endpoints. Never run against production without approval.
