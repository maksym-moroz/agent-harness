# Security Policy

## Scope & Threat Model

`agent-harness` distributes global agent instructions (`AGENTS.md`) and, over time, curated skills and helper scripts consumed by AI coding agents:

- **Prompt-injection & instruction integrity:** Contributed skills, references, and templates must not embed hidden instructions, credential exfiltration prompts, or approval-bypass directives.
- **Script safety:** Any helper scripts added to skills must avoid arbitrary shell interpolation, respect read-only/sandbox boundaries, and never transmit private local context to unintended destinations.
- **Clean-room & privacy hygiene:** CI rejects local home paths, private corporate hosts, and common token patterns.

## Reporting a Vulnerability

Do not open public issues for suspected security vulnerabilities (including prompt-injection payloads, unsafe script execution, or accidental credential/PII disclosure).

Report vulnerabilities privately through **GitHub Security Advisories** on this repository. Include the commit SHA, affected file, and minimal reproduction steps.
