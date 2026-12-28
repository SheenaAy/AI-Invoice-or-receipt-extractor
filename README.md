# Invoice and Receipt Extraction with Vision and Structured Outputs

A complete intelligent extraction pipeline built with the Claude API (Vision), Model Context Protocol (MCP), custom Agent Skills, and Human-in-the-Loop (HITL) Checkpoints.

This project fulfills the Special Topics in AI Final Project directives and guidelines.

---

## 📌 Project Overview
Small businesses process thousands of invoices manually, introducing transcription errors into accounting ledgers. This system:
1. Accepts image inputs of invoices and receipts.
2. Uses the Claude API with Vision and Pydantic-based structured outputs to extract core financial fields (`vendor_name`, `invoice_date`, `line_items`, `tax_amount`, `total_amount`).
3. Passes extracted JSON to a custom **MCP Server** (`invoice-mcp-server`) featuring:
   - **Tool 1: `validate_invoice_arithmetic`** — Performs deterministic checks (line items sum to total).
   - **Tool 2: `write_approved_record`** — Commits verified records to a local SQLite database (`invoices.db`).
   - **Resource: `db://invoices/schema`** — Exposes SQLite database schema to inspection tools.
4. Enforces a **Human Checkpoint**: Records failing arithmetic validation or writing to the database require explicit human approval.
5. Includes a standardized **Evaluation Suite** testing 40 sample invoices reporting field-level Precision, Recall, F1, and exact-match total rates.

---

## 📁 Repository Structure
- `src/`: Core vision client, Pydantic schema, and Human-in-the-Loop checkpoint logic.
- `mcp_server/`: Custom FastMCP server featuring validation tool, database write tool, and SQLite schema resource.
- `skills/`: SKILL.md defining extraction rules, field definitions, and edge cases.
- `agents/`: Extractor agent and audit subagent modules.
- `evals/`: 40-invoice benchmark dataset and automated evaluation script.
- `docs/`: 8-12 page IEEE LaTeX report and architecture diagrams.
- `certificates.pdf`: Verified certificates for the 14 Anthropic Academy courses.
- `AI_USE_LOG.md`: Development log documenting AI tool usage.
- `env.example`: Template for environment variables.
- `requirements.txt`: Project dependencies.
- `LICENSE`: MIT License.

---

## ⚡ Setup & Execution Instructions
1. Clone repository and install dependencies listed in `requirements.txt`.
2. Configure API credentials in your environment configuration file.
3. Initialize the SQLite database schema via `mcp_server`.
4. Run single invoice extraction using `src/main.py`.
5. Run the evaluation benchmark using `evals/run_eval.py`.

---

## 📜 Course-to-Project Mapping
- **Building with Claude API**: Structured outputs and vision processing (`src/main.py`)
- **Introduction to Agent Skills**: Domain instructions in `skills/SKILL.md`
- **Introduction to Subagents**: Extractor and auditor subagents in `agents/`
- **Model Context Protocol (MCP)**: Custom MCP server with 2 tools and 1 resource in `mcp_server/`
- **Introduction to Evals**: 40-invoice evaluation suite in `evals/`
- **Human-Agent Teams**: Approval checkpoint before database writes in `src/hitl.py`

---

## 📄 License
Distributed under the MIT License.
