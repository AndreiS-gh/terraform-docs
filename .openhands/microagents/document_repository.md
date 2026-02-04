
---
name: Document Repository
type: knowledge
version: 1.0.0
agent: CodeActAgent
triggers:
  - document repository
description: This microagent is designed to document the repository it is placed in.
---

### Capabilities
This microagent can be used to:
- Generate README.md content.
- Create or update contribution guidelines.
- Add or modify license information.
- Provide general documentation for the repository.

### Limitations
- It does not have direct access to external documentation tools or APIs.
- All documentation generation is based on the context provided and the files within the repository.

### Usage
To use this microagent, trigger it with phrases like "document the repository" or "create documentation". The agent will then analyze the repository and propose documentation changes.
