# AI Development & Usage Log (R9 Compliance)

This document logs all interactions with AI assistants and tools during the architecture, coding, and evaluation phases of the project.

---

## Log Entries

### Entry 1: "Definition of Done" List Generation
- **Date**: 2026-12-28
- **AI Tool Used**: Claude Sonnet 5.6 
- **Prompt / Request**: "Create a simple to-do list like a definition of done to follow in order to complete this project based on the information provided. Do not create any documents yet. I only need a checklist or DoD of sorts for my personal tracking."
- **Output Received**: A Check-list to complete the project.
- **Action Taken**: Accepted as is and started creating docs one by one.

---

### Entry 2: Template for AI use logs file for github
- **Date**: 2026-12-28
- **AI Tool Used**: Claude Sonnet 5.6 
- **Prompt / Request**: "Create a sample AI_USE_LOG.md as per the requirements, with dummy entries"
- **Output Received**: Template for the AI use logs. 
- **Action Taken**: Accepted. 

---

### Entry 3: Template for Readme file for github
- **Date**: 2026-12-28
- **AI Tool Used**: Claude Sonnet 5.6 
- **Prompt / Request**: "Create a sample readme.md for this projects requirements with placeholders for my info"
- **Output Received**: Sample Readme doc. 
- **Action Taken**: Accepted.

---

### Entry 4: Evaluation Suite Scoring Engine
- **Date**: 2027-01-20
- **AI Tool Used**: Claude Code Assistant (`claude-3-7-sonnet-20250219`)
- **Prompt / Request**: "Generate an automated script to compute field-level precision, recall, F1, and exact match rates."
- **Output Received**: Metric calculation function in `evals/metrics.py`.
- **Action Taken**: Accepted after verifying formulas against standard scikit-learn metrics.

---

## Summary of Contributions (To be updated)
- **AI Generated**: ~35% (Initial model schemas, boilerplate decorators, metric math functions)
- **Developer Written**: ~65% (Vision prompt engineering, HITL CLI interface, evaluation data synthesis, integration testing)
