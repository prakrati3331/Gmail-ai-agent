# Codebasics Email AI Agent – Architecture Overview

This agent is designed to automate learner support through Zapier using Gmail + AI agent instructions.

---

## **System Overview**
1. **Gmail Trigger**  
   Detects new incoming learner emails.

2. **AI Processing Layer**  
   - Intent detection  
   - Datasource search  
   - Response generation  
   - Confidence scoring  

3. **Gmail Draft Creation**  
   If confidence ≥ 7

4. **Fallback Logic**  
   If confidence < 7 → mark for manual review.

---

## **Data Flow**

Email → Zapier Trigger → AI Agent →  
• Response Found → Gmail Draft  
• No Match → Manual Review Message

---

## **Design Principles**
- Learner-first communication  
- Zero hallucination (must match brochure text)  
- Strict confidence scoring  
- Warm and helpful tone  
- No copyright content stored in repo  

