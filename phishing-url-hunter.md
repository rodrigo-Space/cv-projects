# Phishing URL Hunter

Repository: https://github.com/rodrigo-Space/phishing-url-hunter

**Status:** Planned

## Goal

Create a Node.js CLI that applies explicit, explainable heuristics to URL risk scoring.

## Initial checks

- Missing HTTPS
- IP address instead of domain
- `@` in userinfo
- Punycode `xn--`
- Length over 75 characters

## Deliverables

- CLI with clear text output
- Unit tests
- URL parsing examples
- No heavy dependencies
