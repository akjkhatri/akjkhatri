## Hi, I'm Anand 👋

**Senior Java Tech Lead & Consultant | Agentic AI development | Fintech & payments**, based in the United Kingdom.

I've spent 14+ years building and modernising business-critical systems across payments, banking, automotive AI and music licensing. Now I also build AI agents and Claude skills for that kind of work, where a confident wrong answer costs money. I stay responsible for the architecture, review, tests and security.

### Agentic AI projects

**[payment-triage-agent](https://github.com/akjkhatri/payment-triage-agent)** · Java 21, Spring Boot 4, Spring AI, Ollama
An AI agent that explains why a card payment failed and can ask for a reversal, which only another person can approve.
- Business rules run in Java, not in the prompt, and prompt injection tests assume the model has already been fooled
- Every call to its tools is recorded, with an append-only audit trail for reversals
- Tested on 30 questions with a real model: [23 right at first](https://github.com/akjkhatri/payment-triage-agent/blob/main/docs/evals/2026-12-25-run-1.md), then [29 on the same questions](https://github.com/akjkhatri/payment-triage-agent/blob/main/docs/evals/2026-12-25-run-2.md) after fixes, with the mistakes published

**[db-modernization-skills](https://github.com/akjkhatri/db-modernization-skills)** · Claude skills, Python, PostgreSQL, Flyway
Three Claude skills that turn a legacy database into a clean PostgreSQL schema, one requirement at a time.
- A project memory in Git, so decisions survive between AI sessions
- Checks for lineage, GDPR/PCI and business sign-off before any migration is written
- Migrated money is compared with the legacy data to the penny, row by row

### How I build with AI
- **Rules belong in code.** A prompt can ask, but only code can enforce.
- **People approve what matters.** The agent proposes and a person decides.
- **Measure, then trust.** Tests check the code; evals check the model's answers.
- **Give the AI a memory.** Decisions live in the repo, not in a chat.

### Skills

| Area | Tools and topics |
|---|---|
| **Agentic AI** | Claude Code, Claude skills, hooks, agents, MCP, Spring AI, tool calling, evals, guardrails, prompt injection testing |
| **Java** | Java 17 to 25, Spring Boot, Spring Cloud, microservices, Apache Kafka, REST, GraphQL |
| **Data** | PostgreSQL, Redis, Flyway, data migration, Oracle Service Bus modernisation |
| **Cloud and delivery** | AWS, Docker, Kubernetes, Terraform, GitHub Actions, Testcontainers |
| **Fintech** | Payments, ISO 8583, KYC, AML screening, FX, cross-border remittance |

### Career highlights
- Led the migration of a bank's middleware to **120+ REST microservices** (Habib Bank)
- Designed **cross-border remittance, KYC and FX** flows (HubPay)
- Built **40+ integration microservices** for an AI customer-retention product (AutoEngage)

### Connect
[LinkedIn](https://www.linkedin.com/in/akjkhatri) · [Medium](https://medium.com/@akjkhatri) · I write about Java, fintech architecture and building AI agents you can check.
