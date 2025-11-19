# Zapier Workflow – Codebasics Email Support Agent

This document describes the full Zapier automation logic.

---

## **Trigger**
### Gmail: New Email
- Account: prakrati3331@gmail.com  
- Label/Mailbox: **INBOX**  
- Additional filters recommended:
  - Exclude emails sent by self  
  - Exclude automated replies  
  - Optionally restrict to unread messages  

---

## **Step 1 — Extract Email Content**
Pass the email body + subject + metadata to the AI agent.

---

## **Step 2 — AI Agent Execution**
Agent uses:
- System prompt from `agent_instructions.md`
- The two brochure datasources

Agent must:
- Identify if the email contains a question  
- Search brochures  
- Draft response if answer found  
- Provide confidence score  

---

## **Step 3 — Conditional Logic**

### If confidence ≥ 7:
**Action:**  
Gmail → Create Draft Reply  
Content: agent's drafted message

### If confidence < 7:
**Action:**  
Return text:  
`"Response needs manual attention"`

---

## **Notes on Loop Prevention**
- Do NOT trigger agent for emails coming from your own address  
- Avoid using Gmail: Send Email (draft only)  
- Optionally use a custom label such as “Process”  

---

End of workflow.
