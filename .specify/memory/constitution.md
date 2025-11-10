<!--
Sync Impact Report:
Version change: 1.1.0 -> 1.1.1
List of modified principles:
- PRINCIPLE_1_NAME: Test-Driven Development (TDD)
- PRINCIPLE_2_NAME: Python 3.12+ with Type Hints
- PRINCIPLE_3_NAME: Clean Code
- PRINCIPLE_4_NAME: Architectural Decision Records (ADRs)
- PRINCIPLE_5_NAME: Object-Oriented Programming Principles
Added sections:
- Technical Stack
- Quality Requirements
- Code Quality Standards
Removed sections:
- PRINCIPLE_6_NAME and PRINCIPLE_6_DESCRIPTION (as no user input was provided for a 6th principle)
Templates requiring updates:
- .specify/templates/plan-template.md: ⚠ pending
- .specify/templates/spec-template.md: ⚠ pending
- .specify/templates/tasks-template.md: ⚠ pending
- .gemini/commands/sp.adr.toml: ⚠ pending
- .gemini/commands/sp.analyze.toml: ⚠ pending
- .gemini/commands/sp.checklist.toml: ⚠ pending
- .gemini/commands/sp.clarify.toml: ⚠ pending
- .gemini/commands/sp.constitution.toml: ⚠ pending
- .gemini/commands/sp.git.commit_pr.toml: ⚠ pending
- .gemini/commands/sp.implement.toml: ⚠ pending
- .gemini/commands/sp.phr.toml: ⚠ pending
- .gemini/commands/sp.plan.toml: ⚠ pending
- .gemini/commands/sp.specify.toml: ⚠ pending
- .gemini/commands/sp.tasks.toml: ⚠ pending
Follow-up TODOs: None
-->
# Calculator Project Constitution

## Core Principles

### Test-Driven Development (TDD)
All new features and bug fixes must be implemented using a Test-Driven Development (TDD) approach. Tests must be written and failing before any production code is written.

### Python 3.12+ with Type Hints
All Python code must use Python 3.12 or newer. Type hints must be used consistently throughout the codebase to improve readability, maintainability, and enable static analysis.

### Clean Code
Code must be clean, readable, and self-documenting. Adherence to established style guides (e.g., PEP 8) and best practices for clarity and simplicity is mandatory.

### Architectural Decision Records (ADRs)
All significant architectural decisions must be documented using Architectural Decision Records (ADRs). ADRs should capture the context, decision, alternatives considered, and consequences.

### Object-Oriented Programming Principles
Essential Object-Oriented Programming principles, including SOLID, DRY (Don't Repeat Yourself), and KISS (Keep It Simple, Stupid), must be applied to ensure robust, maintainability, and scalable code.

## Technical Stack

*   **Language:** Python 3.12+
*   **Package Manager:** UV
*   **Testing Framework:** pytest
*   **Version Control:** All project files must be managed under Git.

## Quality Requirements

*   **Test Pass Rate:** All automated tests must pass successfully.
*   **Code Coverage:** A minimum of 80% code coverage is required for all new and modified code.
*   **Data Structures:** Dataclasses must be used for defining data structures where appropriate.

### Code Quality Standards

*   **Type Hints:** All functions must include type hints on parameters and return types.
    *   Example: `def add(a: float, b: float) -> float:`
*   **Docstrings:** All functions must include docstrings explaining their purpose.
    *   Example: `"""Add two numbers and return the sum."""`
*   **Naming Conventions:** Follow PEP 8 naming conventions (e.g., `lowercase_with_underscores` for functions).
*   **Line Length:** Lines must be under 100 characters.
*   **No Magic Numbers:** Use named constants instead of magic numbers.
    *   Bad: `if x > 10:`
    *   Good: `if x > MAX_POWER_EXPONENT:`

## Governance

This constitution supersedes all other practices. Amendments require documentation, approval, and a migration plan. All pull requests and reviews must verify compliance with these principles.

**Version**: 1.1.1 | **Ratified**: 2025-11-11 | **Last Amended**: 2025-11-11
