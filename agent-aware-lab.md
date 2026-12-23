# Agent-Aware Lab

Repository: https://github.com/rodrigo-Space/agent-aware-lab

**Status:** Planned: defensive study

## Goal

Build an isolated lab that documents three OWASP 2025 failures: A05 Injection, A07 Weak Authentication, and A01 Broken Access Control.

## Scope

- Ubuntu VM on VMware
- Docker and OWASP Juice Shop
- Nginx with `request_body` logging
- Python detector
- Synthetic mixed traffic
- Prepared statements, rate limiting, and sensitive-file denial
- Before/after hardening metrics

## Expected deliverables

- Technical report
- Open-source detector
- Synthetic logs
- Two-minute demonstration
- Reproducible lab instructions

## Boundary

ARTEX and offensive agent tooling are references only. They are not installed, run, or distributed in this project.
