# Security Conventions

Standards for application security. Copy relevant sections into CONVENTIONS.md or module READMEs.

## Authorization

- Authorization checks on every data access path.
- Never trust client-side checks alone — always validate server-side.
- Use framework-provided auth middleware (e.g., RLS policies, route guards).

## Secrets

- Never expose secret keys to the client.
- Store secrets in environment variables, not in code.
- Never commit `.env` files with real credentials.

## Input Validation

- Validate all user input at system boundaries (routes, API handlers).
- Use schema validation libraries (e.g., Zod, Pydantic) for structured input.
- Reject invalid input early with clear error messages.

## Database Security

- Use parameterized queries. Never concatenate user input into SQL.
- Enable Row Level Security (RLS) on all tables in multi-tenant systems.
- Use least-privilege database roles.

## Content Security

- Sanitize URLs and external content before rendering.
- Escape user-generated content to prevent XSS.
- Use Content Security Policy headers in web applications.
