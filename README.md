# Architecture

Traditional research assistants typically rely on a single language model to perform planning, research, validation, and report generation in one conversation.

While this approach is simple, it has several limitations:

- No separation of responsibilities.
- Difficult to validate evidence independently.
- Weak citation traceability.
- Higher risk of hallucinations.
- Limited ability to improve research through iterative feedback.

This project adopts a **multi-agent architecture** where each agent has a single responsibility. Instead of one model doing everything, specialized agents collaborate through an orchestrator that controls the workflow and enforces validation before generating the final report.

```text .
                User
                  │
                  ▼
          Orchestrator Agent
                  │
                  ▼
          Researcher Agent
                  │
                  ▼
         Structured Findings
                  │
                  ▼
          Validator Agent
                  │
          accepted?
          ├───────────────┐
          │               │
          ▼               ▼
   Research Again     Writer Agent
                          │
                          ▼
              Grounded Final Report
```

### Why this architecture?

This design separates research into independent stages:

- **Researcher** focuses only on gathering evidence.
- **Validator** verifies the quality, consistency, and grounding of the research.
- **Writer** transforms validated findings into a clear report without introducing new information.
- **Orchestrator** coordinates the workflow and manages retries when validation fails.

This separation improves reliability, maintainability, and makes the system easier to extend with additional agents or tools in the future.
