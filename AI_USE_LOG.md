# AI Development & Usage Log (R9 Compliance)

This document logs all interactions with AI assistants and tools during the architecture, coding, and evaluation phases of the project.

---

## Log Entries

### Entry 1: Schema Design & Validation Rules
- **Date**: 2027-01-10
- **AI Tool Used**: Claude Code Assistant (`claude-3-7-sonnet-20250219`)
- **Prompt / Request**: "Draft a Pydantic V2 extraction model for invoices including vendor, date, line items, tax, and total."
- **Output Received**: Initial code structure for `src/schema.py`.
- **Action Taken**: Accepted with additions. Added custom parsing for multi-format invoice dates.

---

### Entry 2: Custom MCP Server Tools
- **Date**: 2027-01-15
- **AI Tool Used**: Claude Code Assistant (`claude-3-7-sonnet-20250219`)
- **Prompt / Request**: "Write a Python FastMCP server exposing tools for arithmetic validation and database writing."
- **Output Received**: FastMCP tool wrappers in `mcp_server/server.py`.
- **Action Taken**: Accepted. Added SQLite database rollback logic.

---

### Entry 3: Evaluation Suite Scoring Engine
- **Date**: 2027-01-20
- **AI Tool Used**: Claude Code Assistant (`claude-3-7-sonnet-20250219`)
- **Prompt / Request**: "Generate an automated script to compute field-level precision, recall, F1, and exact match rates."
- **Output Received**: Metric calculation function in `evals/metrics.py`.
- **Action Taken**: Accepted after verifying formulas against standard scikit-learn metrics.

---

## Summary of Contributions
- **AI Generated**: ~35% (Initial model schemas, boilerplate decorators, metric math functions)
- **Developer Written**: ~65% (Vision prompt engineering, HITL CLI interface, evaluation data synthesis, integration testing)
