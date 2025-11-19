# Codebasics Email Response AI Agent  
A Zapier AI Agent designed to support the learner experience team at Codebasics. It reads incoming emails, identifies intent, searches official brochures for answers, and drafts a reply following Codebasics communication guidelines.

---

## 🔧 Features  
- Detects whether the email contains a learner question  
- Searches only in:
  - Data Science Bootcamp brochure  
  - Data Analytics Bootcamp brochure  
- Drafts a professional, warm, Codebasics-style email  
- Applies strict confidence scoring before responding  
- Automatically creates a Gmail draft if confidence ≥ 7  
- Flags emails for manual review if confidence < 7  

---

## 📁 Repository Structure

codebasics-email-agent/
│
├── README.md
│
├── instructions/
│ ├── agent_instructions.md
│ ├── workflow.md
│ └── architecture.md
│
├── datasources/
│ └── datasource_info.md
│
└── screenshots/
└── (optional screenshots)



---

## 🗂 Instructions Folder  
Contains all intelligence of the AI agent:
- `agent_instructions.md`: System prompt for the agent  
- `workflow.md`: Zapier workflow & logic  
- `architecture.md`: High-level design  

---

## 📄 Datasources  
The PDF brochures referenced by the agent **are not included** due to copyright.  
Instead, their details and access notes are inside:


## 🚀 How to Recreate the Agent in Zapier  
See full steps inside:


---

## 📦 License  
This repository contains configuration & documentation only.  
PDF brochures belong to **Codebasics** and cannot be redistributed.

---

## 🤝 Contributing  
Feel free to fork, modify, or expand the architecture for your own automation workflows.



