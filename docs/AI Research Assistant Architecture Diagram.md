# AI Research Assistant: Architecture Diagram

Dec 8, 2026 · @vanshh

## System architecture

Six n8n workflows, their triggers, external services and shared data store.

&#91;embedded content: system architecture · 6 workflows\]

RA-1 → RA-2 → RA-3 → RA-5 are chained by HTTP webhook calls. RA-4 runs independently on the shared `Papers` data; its review links arrive in RA-5 e-mails.
