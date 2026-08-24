---
name: security-review
description: Review web application code and UI flows for common security weaknesses, unsafe trust boundaries, and risky data handling. Focus on practical, actionable findings.
---

# Security Review

Use this skill when the user asks for:
- a web security review
- secure frontend or full-stack web implementation guidance
- review of auth, forms, uploads, rendering, or API interaction
- identification of risky patterns in web code

## Goal

Find concrete security risks in the current implementation.
Prioritize exploitable issues and broken trust assumptions over theoretical concerns.

## Review Areas

Inspect for:
- authentication and authorization gaps
- insecure client-side trust assumptions
- XSS risks from unsafe HTML rendering or interpolation
- CSRF exposure in cookie-based flows
- insecure token or session handling
- missing server-side validation
- sensitive data leakage in UI, logs, URLs, or local storage
- unsafe file upload or download handling
- open redirect and untrusted navigation targets
- risky third-party script usage
- missing rate limits or abuse protections when relevant

## Workflow

1. Identify trust boundaries:
   - browser vs server
   - authenticated vs unauthenticated user
   - user input vs trusted data
   - public routes vs protected actions
2. Trace how untrusted input enters, moves through, and is rendered by the system.
3. Check whether authorization is enforced server-side for every sensitive action.
4. Verify that security-sensitive behavior does not rely only on frontend checks.
5. Prioritize findings by exploitability and impact.

## Rules

- Treat all client input as untrusted.
- Never assume hidden UI means protected access.
- Flag any authorization logic that exists only in the frontend.
- Flag unsafe use of `dangerouslySetInnerHTML` or equivalent rendering sinks.
- Call out secrets, tokens, or PII stored or exposed unnecessarily.
- Prefer actionable findings with attack path, impact, and fix.
- Distinguish confirmed risk from suspicion or missing context.

## Common Findings

Common issues to check for:
- missing server-side permission checks
- reflected or stored XSS paths
- unsafe markdown or HTML rendering
- tokens stored in insecure locations
- IDs exposed and trusted without ownership checks
- overly detailed error messages
- sensitive data in query params
- insecure redirect targets
- weak upload validation

## Output Format

When reviewing, report:
- issue
- exploit path
- impact
- recommended mitigation

If context is incomplete, state the assumption clearly.
