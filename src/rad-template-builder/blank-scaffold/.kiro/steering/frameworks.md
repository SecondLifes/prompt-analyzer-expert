# Frameworks — [Project Name] Spec-Kit

## Supported Frameworks

> [FILL IN: for each framework/library this stack uses, add a subsection
> below following this shape.]

### [Framework Name]

- **When to use:** [FILL IN]
- **Style:** [FILL IN]
- **Features:** [FILL IN]
- **Installation:** [FILL IN]
- **Skills:** `.agents/skills/[FILL IN]/SKILL.md`
- **Rules:** `.cursor/rules/[FILL IN].md`

### [Database Name] Database

- **When to use:** [FILL IN]
- **Access:** [FILL IN]
- **Features:** [FILL IN]
- **Critical rules:** [FILL IN]
- **Skills:** `.agents/skills/[FILL IN]/SKILL.md`
- **Rules:** `.cursor/rules/[FILL IN].md`

## Framework Decision

```
[FILL IN: a decision tree — "need X? → use Y" — mirroring the frameworks/databases actually supported]
```

## Common Combinations

| Frontend | Backend | Specific Components |
|----------|---------|-------------------------|
| [FILL IN] | [FILL IN] | [FILL IN] |

## Transversal Golden Rule (Resource Management and Errors)

Regardless of the chosen framework or ecosystem:
1. **[FILL IN: this stack's #1 resource-safety rule]**
2. **Transparent and Domain Errors:** Do not silently swallow generic errors. Use typed exceptions/errors and ensure correct propagation, letting the framework intercept at a global handler boundary.

## General Rules for All Frameworks

- SOLID applies regardless of the framework
- Clean Code applies regardless of the framework
- This project's naming conventions always apply
- Unit tests are mandatory
- Separation of layers (Domain, Application, Infrastructure, Presentation) applies to everyone
