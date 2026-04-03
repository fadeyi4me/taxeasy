# services/api-gateway/

The single entry point for all external API traffic.

Responsibilities:
- **Authentication** — validate JWT tokens, issue refresh tokens
- **Authorisation** — role-based access control (owner, accountant, admin)
- **Routing** — proxy requests to downstream microservices
- **Rate limiting** — per-user and per-IP throttling (Redis-backed)
- **Audit logging** — record every mutating request with user, timestamp, and payload hash
- **CORS** — enforce allowed origins

All downstream services trust requests that have passed through this gateway
(internal network only). They do not re-validate JWT tokens.
