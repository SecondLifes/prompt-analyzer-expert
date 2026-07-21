# Constitution — [Project Name] Spec-Kit

> Fundamental principles that govern all development in this project.

## Language and Platform

This project uses **[FILL IN: language]** with **[FILL IN: main framework(s)]** and data access via **[FILL IN: data access layer]**. All generated code MUST follow the conventions of the **[FILL IN: style guide name]**.

## Non-Negotiable Principles

### 1. SOLID Always

- **SRP:** One class/module, one responsibility. Separate validation, persistence and presentation.
- **OCP:** Extension via interfaces and inheritance, not modification of existing classes.
- **LSP:** Replaceable subtypes without breaking behavior.
- **ISP:** Small, focused interfaces.
- **DIP:** Depend on abstractions (interfaces), use constructor injection.

### 2. Clean Code Always

- Functions/methods ≤ [FILL IN] lines
- Self-describing names in [FILL IN: casing convention]
- Guard clauses instead of nesting
- Named constants (no magic numbers)
- [FILL IN: doc-comment format] for public APIs

### 3. Layered Architecture

```
Presentation → Application → Domain ← Infrastructure
```

**Domain never depends** on other layers. Infrastructure implements the interfaces defined in Domain.

### 4. [FILL IN: this stack's style-guide name] Conventions

- [FILL IN: mandatory prefixes/suffixes, if any]
- [FILL IN: file/module naming pattern]
- [FILL IN: component/identifier naming pattern, if applicable]

### 5. Absolute Prohibitions

- ❌ [FILL IN: this stack's #1 anti-pattern]
- ❌ Global variables
- ❌ Business logic in UI event handlers
- ❌ Generic/broad exception catch without handling
- ❌ God classes or God modules
- ❌ Bypass resource management

## Development Process

1. **Specify** — Define requirements and acceptance criteria
2. **Plan** — Design interfaces and classes before implementing
3. **Implement** — Clean code following SOLID and conventions
4. **Test** — [FILL IN: test framework] for unit testing
5. **Review** — Check adherence to the rules of this constitution
