# Pattern Card — Online Store Support Desk (Module 7 Session 1)

| Field | Specification |
| :--- | :--- |
| **Workflow ID** | `063NShUQjzteK90h` |
| **Google Sheet** | [Online Store Support Desk (Module 7 S1)](https://docs.google.com/spreadsheets/d/1oNAr2b29Q33ae3_wRMYtLvst_x8_-0oDJkwwTp-BKjk/edit) |
| **Tabs** | `Orders`, `Products`, `Returns`, `Profiles`, `Cases` |

## 1. Request
Build a team-ready, multi-agent AI customer support desk for an online store in n8n that routes incoming customer chat messages to focused specialists, enforces store policies (14-day return window, 2,000 EGP refund escalation threshold), persists session memory and customer preferences, logs every case with an explicit lifecycle status (`new`, `waiting`, `resolved`, `escalated`), and protects sensitive customer data.

## 2. Pattern
**Router + Specialist Agents + State Logging + Human Escalation**
1. **Chat Trigger (`CustomerChat`)** receives `{ chatInput, sessionId }`.
2. **Semantic Router (`Router` Text Classifier)** classifies into 4 primary intents (`orders`, `returns`, `products`, `human`) plus `other` fallback.
3. **Specialist Agents** execute bounded reasoning (`maxIterations: 4`) with domain-scoped Google Sheets & Gmail tools.
4. **Case State Mapper (`Case: orders | returns | products | human`)** assigns `category`, `message`, `reply`, and `status` (`waiting` / `resolved` / `escalated`).
5. **Audit Trail (`Add to Cases sheet`)** appends every interaction to the `Cases` tab before returning `Reply to customer`.

## 3. Role
- **Router (`Text Classifier`)**: Pure intent classification (`temperature: 0`), zero tool access.
- **Order Agent**: Order tracking, status, and estimated arrival dates (`Orders` + `Profiles`).
- **Returns Agent**: Return eligibility (14-day policy), refund recording (`Returns`), and manager escalation for refunds > 2,000 EGP or angry customers (`Email manager`).
- **Product Agent**: Product catalog, pricing, stock availability, and recommendations (`Products` + `Profiles`).
- **Human Escalation Path**: Direct Gmail notification to the store manager with `status = escalated`.

## 4. Tools
- **Google Sheets Tools (`googleSheetsTool` v4.5)**: `Get order (orders)`, `Get order (returns)`, `Get products`, `Save return`, `Get profile (*)`, `Save preference (*)`.
- **Gmail Tool / Node**: `Email manager` (`gmailTool` on Returns Agent) & `Email the manager (human path)` (`gmail` node).
- **Case Logger**: `Add to Cases sheet` (`googleSheets` append to `Cases`).

## 5. Memory
- **Short-term (Per-Session)**: `Window Buffer Memory` keyed by `sessionId` so follow-up questions resolve without repeating the order ID.
- **Long-term (Cross-Session)**: `Profiles` sheet (`customer_id`, `preference`, `summary`, `status`), read when a customer ID is known and written only on explicit non-sensitive preference requests.

## 6. Handoff
- **Router -> Specialist**: Automatic branch routing by intent (`orders`, `returns`, `products`).
- **Specialist -> Manager (Gmail)**: Triggered when a refund exceeds **2,000 EGP** or the customer is angry; `Case: returns` sets `status = escalated`.
- **Router -> Human Path**: Angry customers or explicit manager requests route directly to `Email the manager (human path)` -> `Case: human` (`status = escalated`).

## 7. Risk & Guardrails
- **Data Grounding**: System prompts strictly require answering **only** from Google Sheets tool outputs; no fabricated orders, prices, or policies.
- **PII / PCI Safety**: Agents explicitly refuse to store, log, or repeat passwords, card numbers, CVVs, or national IDs.
- **Loop / Cost Control**: `maxIterations: 4` on all agents and at most 2 clarifying questions.
