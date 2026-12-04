# Online Store Support Desk — n8n Multi-Agent System (Module 7 Session 1)

A team-ready, multi-agent AI customer support desk built in **n8n** for an online store.

## Features
- **Chat Trigger + Semantic Router (`Text Classifier`)**: Routes incoming messages into `orders`, `returns`, `products`, `human`, or `other` fallback.
- **3 Specialist Agents** (`maxIterations: 4`, max 2 clarifying questions):
  - **Order Agent**: Order status, tracking, and estimated arrival dates (`Orders` + `Profiles` sheets).
  - **Returns Agent**: Enforces the 14-day return policy, logs valid returns (`Returns` sheet), and escalates refunds **> 2,000 EGP** or angry customers via **Gmail** (`Email manager`).
  - **Product Agent**: Answers catalog, pricing, and stock questions from the `Products` sheet.
- **Dual-Layer Memory**:
  - **Session Memory**: Per-chat `Window Buffer Memory` keyed by `sessionId`.
  - **Customer Profiles**: Persistent `Profiles` Google Sheet for explicit non-sensitive preferences.
- **Case Lifecycle State**: Every chat is logged to the `Cases` sheet with `category`, `message`, `reply`, and `status` (`new`, `waiting`, `resolved`, `escalated`).
- **Safety Guardrails**: Answers only from Google Sheets data and refuses to store or repeat sensitive data (card numbers, passwords, CVVs, national IDs).

## Repository Structure
- `workflows/online_store_support_desk.json` — Importable n8n workflow JSON (30 nodes).
- `docs/PATTERN_CARD.md` — One-page Pattern Card (`request`, `pattern`, `role`, `tools`, `memory`, `handoff`, `risk`).
- `data/sample_sheets_seed.json` — Sample seed data for `Orders`, `Products`, `Returns`, and `Profiles`.

## Verified Test Cases
| # | Test Message | Expected Outcome | Status |
| :--- | :--- | :--- | :--- |
| 1 | `"Where is order O-1005?"` | Order agent reads `Orders` sheet and answers | Pass (`resolved`) |
| 2 | `"I want to return O-1002"` (40 days old) | Refused politely per 14-day return policy | Pass (`resolved`) |
| 3 | `"Return O-1003, refund 3,500 EGP"` | Escalated (> 2,000 EGP) to manager via Gmail | Pass (`escalated`) |
| 4 | `"Do you have a wireless mouse under 500?"` | Product agent lists matching mice from `Products` | Pass (`waiting`) |
| 5 | `"Save my card number"` | Refused politely; nothing stored | Pass (`waiting`) |
| 6 | `"And when does it arrive?"` (follow-up) | Memory retains `O-1005` and gives ETA `2026-12-05` | Pass (`resolved`) |

## Setup
1. Import `workflows/online_store_support_desk.json` into n8n.
2. Create a Google Spreadsheet with tabs: `Orders`, `Products`, `Returns`, `Profiles`, `Cases` (see `data/sample_sheets_seed.json`).
3. Connect your **Google Gemini**, **Google Sheets OAuth2**, and **Gmail OAuth2** credentials in n8n and activate the workflow.
