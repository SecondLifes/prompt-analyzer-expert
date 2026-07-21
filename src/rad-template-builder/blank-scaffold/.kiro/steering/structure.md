# Structure and Conventions — [Project Name]

## Layered Architecture

```
src/
├── Domain/           ← Entities, Value Objects, repository interfaces
├── Application/      ← Services, Use Cases, DTOs
├── Infrastructure/   ← Concrete implementations, data access
└── Presentation/      ← UI layer, ViewModels
```

## Dependency Rule

```
Presentation → Application → Domain ← Infrastructure
```

- **Domain** never depends on other layers
- **Application** depends only on Domain (interfaces)
- **Infrastructure** implements Domain interfaces
- **Presentation** depends on Application (via interfaces)

## File/Module Naming

### Standard
```
[FILL IN: this stack's canonical file naming pattern, e.g. {Project}.{Layer}.{Domain}.{Feature}.{ext}]
```

### Examples per Layer

| Layer | Standard | Example |
|--------|--------|---------|
| Domain | [FILL IN] | [FILL IN] |
| Application | [FILL IN] | [FILL IN] |
| Infrastructure | [FILL IN] | [FILL IN] |
| Presentation | [FILL IN] | [FILL IN] |

## Component Naming (if this stack has a component-based UI)

| Component | Prefix | Example |
|-----------|---------|---------|
| [FILL IN] | [FILL IN] | [FILL IN] |

## File/Module Sections

```
[FILL IN: canonical section order for a source file in this language]
```
