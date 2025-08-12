# Component Library

No components are documented yet. Add one page per public component in this folder.

## Authoring rules
- Document only public/stable components
- Provide props table with types and defaults
- Include minimal usage and an advanced example

## Template
```
# <ComponentName>

Short description.

## Props
- <prop> (<type>, default: <value>): description

## Usage
```tsx
// minimal usage
```

## Examples
```tsx
// advanced usage
```

## Accessibility
Key a11y considerations.
```

## Example: Button
```
# Button

Button triggers a user action; use for primary CTAs.

## Props
- onClick (() => void): callback when clicked
- children (React.ReactNode): button label

## Usage
```tsx
<Button onClick={() => alert('Clicked!')}>Save</Button>
```
```