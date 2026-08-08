# Project Lifecycle

```text
Idea
  ↓
Research
  ↓
Prototype
  ↓
Validation
  ↓
Active Development
  ↓
Alpha
  ↓
Beta
  ↓
Production
```

The common path is not mandatory. A project may move from Research to Archived, from Prototype to Retired, from Production to Maintenance, or from any stage to Historical when preserving lineage is the right outcome.

## Promotion requirements

Promotion between major stages requires evidence appropriate to the system:

- **Idea to Research:** a defined problem, question, or hypothesis and a recorded scope.
- **Research to Prototype:** a testable design or experiment with known assumptions and limitations.
- **Prototype to Validation:** reproducible checks, test cases, measurement methods, and documented results.
- **Validation to Active Development:** a decision that the evidence justifies sustained implementation, with an owner and current technical direction.
- **Active Development to Alpha or Beta:** a bounded intended use, explicit risk limitations, operating instructions, and relevant security or privacy review gates.
- **Beta to Production:** documented release criteria, operational ownership, support/rollback plan, and evidence that the system satisfies its stated production scope.

Evidence must be linked to the relevant repository or durable record. Labels may not be promoted because of aspirational product language, a UI mockup, a simulator result, an unaudited codebase, or a deployment configuration alone.

The vocabulary used by this process is defined in [Project Status](../../PROJECT_STATUS.md).
