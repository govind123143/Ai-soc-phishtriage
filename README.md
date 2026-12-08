# Ai-soc-phishtriage

A phishing triage assistant for SOC analysts. It takes a raw .eml file, runs deterministic checks on the sender, the authentication results and the links, and drafts a standard escalation note. A human analyst confirms every verdict.

**What it does:** parses .eml files, extracts headers, URLs and attachments, checks SPF, DKIM and DMARC, checks sender alignment and URL reputation, and generates a structured risk assessment and escalation note.

**What it does not do:** it does not block, quarantine or delete mail. It does not visit links. It does not replace analyst judgement. The AI model writes the report from verified results and is never allowed to invent a finding.

**Status:** in development. Week 1, email parser.

**Design principle:** Python verifies the security facts. The model explains them.

**Licence:** MIT

Then build the parser. Send me the commit when three sample emails parse without crashing.
