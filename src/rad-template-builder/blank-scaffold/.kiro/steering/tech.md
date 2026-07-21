# Technical Stack — [Project Name]

## Language and Compiler/Runtime

- **Language:** [FILL IN]
- **Compiler/Runtime:** [FILL IN]
- **Build System:** [FILL IN]
- **Native IDE:** [FILL IN]

## Main Frameworks

| Framework | Usage |
|-----------|-----|
| [FILL IN] | [FILL IN] |

## Supported Databases

- [FILL IN: list only databases that actually have a skill/rule/example behind them]

### [Database Name] — Critical Rules

- **Driver:** [FILL IN]
- [FILL IN: critical rule]
- **Skills:** `.agents/skills/[FILL IN]/SKILL.md`
- **Rules:** `.cursor/rules/[FILL IN].md`

## Concurrency / Async — Critical Rules (if applicable)

- **Rule of Thumb:** [FILL IN: this stack's #1 concurrency safety rule]
- [FILL IN]
- **Skills:** `.agents/skills/[FILL IN]/SKILL.md`
- **Rules:** `.cursor/rules/[FILL IN].md`

## External Dependencies

- [FILL IN: dependency philosophy — prefer zero third-party deps? standard library first?]

## Code Standards

### File Types

| Extension | Description |
|----------|-----------|
| [FILL IN] | [FILL IN] |

### [FILL IN: any notable modern-language-feature conventions worth documenting]

```
[FILL IN: example]
```

## Testing and Quality (TDD)

- **Test-Driven Development (TDD):** Adoption of test-driven development whenever possible in the business rules layer (Domain/App Services) via **Red-Green-Refactor**.
- **Test framework:** [FILL IN]
- **Infrastructure Isolation:** External dependencies must be "mocked" through the creation of local Fakes implementing interfaces. NEVER run unit tests against the real database.
- **Leak Prevention in Tests:** Every suite must manage resources properly in teardown/cleanup.
