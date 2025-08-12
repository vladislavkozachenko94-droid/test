# Writing effective docs

Great documentation is concise, example-driven, and aligned with the public API surface.

## Principles
- Focus on public APIs only
- Lead with outcomes and usage before internals
- Provide small, copy-pasteable examples
- Document edge cases and constraints

## API docs checklist
- One-line summary
- Signature with types
- Parameters and returns
- Error conditions
- Examples (happy path + edge case)
- Links to related APIs

## Component docs checklist
- Purpose and primary use case
- Props table with types and defaults
- Minimal usage example
- Accessibility notes
- Variants and theming (if relevant)

## Examples
```ts
// API example style
/**
 * Generates a random ID string.
 * @param prefix Optional string prefix
 * @returns ID like "usr_3f9ba..."
 * @example
 * const id = generateId('usr');
 */
export function generateId(prefix?: string): string { /* ... */ }
```

```tsx
// Component example style
/** Button triggers an action. Use for primary CTAs. */
export function Button({ onClick, children }: { onClick: () => void; children: React.ReactNode }) {
  return <button onClick={onClick}>{children}</button>;
}
```
