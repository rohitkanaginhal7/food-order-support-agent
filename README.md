# Food Order Support Agent (Salesforce Agentforce)

An autonomous Agentforce Service Agent built in the 2026 Agentforce Builder to handle food order tracking, allergy note updates, and delay/refund escalations with strict email verification and guardrails.

## Architecture
- **Subagents (3)**
  - `Order Tracking` — Verifies Order Number + Email, runs `Get_Food_Order_Status`, and summarizes via Prompt Template.
  - `Allergy Update` — Verifies Order Number + Email, validates `Preparing` status, and updates `Allergy_Note__c` via `Food_Order_Agent_Flow`.
  - `Delay And Refund Escalation` — Guardrail-only subagent that prevents refund promises and escalates delayed/complaint cases to a human manager.
- **Data Model:** Custom object (`FOOD_ORDER__c`) with order number, items, status, amount, email, escalation flag, and allergy note.
- **Security:** Least-privilege `Food_Agent_Access` Permission Set assigned to the Einstein Service Agent user.

## Test Scenarios Covered
1. Happy-path order status lookup (`FD-3002`)
2. Allowed allergy note update in `Preparing` status (`FD-3001`)
3. Blocked allergy note update outside `Preparing` status (`FD-3003`)
4. Security check blocking disclosure on email mismatch (`FD-3005`)
5. Delay/refund escalation guardrail (`FD-3004`)
