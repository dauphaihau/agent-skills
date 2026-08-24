---
name: auth-and-authorization
description: Design, review, or implement authentication and authorization flows for backend systems, including identity, sessions, tokens, permissions, roles, scopes, and policy enforcement.
---

# Auth And Authorization

Use this skill when the user asks for:
- login or session design
- token or API key handling
- permission model design
- role, scope, or policy review
- authorization checks for endpoints or services

## Goal

Make identity and permission behavior explicit, enforceable, and easy to reason about.
Prefer server-enforced policy over distributed ad hoc checks.

## Workflow

1. Identify actors, identities, and trust boundaries.
2. Separate authentication from authorization concerns.
3. Define what each actor can do, on which resources, under which conditions.
4. Ensure policy enforcement happens in one reliable server-side path.
5. Define failure behavior for unauthenticated and unauthorized cases.
6. Review token, session, revocation, and audit requirements.

## Rules

- Authentication proves identity; authorization grants access.
- Never rely on UI visibility for authorization.
- Prefer policy checks near the domain action, not only at the transport edge.
- Keep roles coarse and permissions explicit when possible.
- Avoid duplicating authorization logic across many handlers.
- Make ownership checks explicit for resource-scoped actions.
- Define token lifetime, rotation, and revocation behavior clearly.

## Review Areas

Inspect for:
- missing ownership checks
- role inflation and unclear permission mapping
- inconsistent policy enforcement
- weak session or token lifecycle handling
- missing auditability for sensitive actions
- admin or internal-only path exposure
