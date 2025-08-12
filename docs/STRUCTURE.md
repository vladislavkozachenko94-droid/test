# Documentation Structure

This folder organizes all documentation for the project. When code exists, keep API surface and examples current with releases/changes.

- `api/`: Auto-generated or curated API reference for all public functions, classes, and modules
- `components/`: UI components and their props/usage patterns (if applicable)
- `examples/`: End-to-end examples and runnable snippets
- `guides/`: Tutorials, how-tos, and conceptual overviews

## Authoring conventions

- Use sentence case for titles
- One top-level heading per file
- Keep examples copy-pasteable and minimal
- Prefer relative links (e.g., `../api/your-api.md`)

## Templates

Use the following templates when adding docs:

### API Template
```
# <API Name>

Short one-line description.

## Signature
```
<code signature or snippet>
```

## Parameters
- <name> (<type>): description

## Returns
- <type>: description

## Description
Explain behavior, edge-cases, and constraints.

## Examples
```ts
// concise example
```

## See also
- Related APIs
```

### Component Template
```
# <ComponentName>

Short description and primary use case.

## Props
- <prop> (<type>, default: <value>): description

## Usage
```tsx
// minimal usage
```

## Accessibility
Notes on a11y.

## Examples
```tsx
// richer example
```

## See also
- Related components/APIs
```