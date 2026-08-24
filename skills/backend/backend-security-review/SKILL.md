---
name: backend-security-review
description: Review backend services for security weaknesses in auth, authorization, validation, secrets handling, data exposure, file handling, service trust boundaries, and abuse resistance.
---

# Backend Security Review

Use this skill when the user asks for:
- backend security review
- secure server-side implementation guidance
- review of APIs, jobs, admin flows, or service integrations
- identification of trust boundary failures in backend code

## Goal

Find exploitable backend risks and weak trust assumptions.
Prioritize issues by impact, exploitability, and blast radius.

## Workflow

1. Identify trust boundaries between clients, services, admins, and storage.
2. Trace untrusted input through validation, authorization, execution, and persistence.
3. Check whether sensitive actions are protected server-side.
4. Inspect secrets handling, logging, and data exposure paths.
5. Review abuse controls such as rate limits, retries, lockouts, and audit trails.

## Review Areas

Inspect for:
- broken authorization
- missing or weak authentication checks
- input validation gaps
- mass assignment or unsafe object binding
- insecure secrets handling
- SSRF, command execution, and unsafe file handling risks
- data leaks in logs, traces, or error responses
- unsafe internal trust between services
- missing abuse protections

## Rules

- Assume all inbound data is untrusted.
- Never trust role checks that are only implicit or convention-based.
- Flag any sensitive action lacking explicit authorization.
- Flag secrets or tokens stored, logged, or transmitted carelessly.
- Prefer findings with exploit path, impact, and mitigation.
- Distinguish confirmed risk from missing context.
