# Project Documentation

This repository currently has no source files committed. The documentation scaffold is prepared, so when code is added, you can generate comprehensive docs for all public APIs, functions, and components.

- See `docs/` for structured documentation:
  - `docs/api/`: Public APIs and functions
  - `docs/components/`: UI components and usage
  - `docs/examples/`: End-to-end examples and snippets
  - `docs/guides/`: How-to guides and best practices

## When you add code

Add your source files under an appropriate directory (for example, `src/`, `packages/`, `lib/`, etc.). Once code exists, you can generate docs using one of the following approaches depending on language:

### TypeScript/JavaScript
- Use `typedoc` for TypeScript or `tsdoc` comments.
- Example setup:
  1. `npm i -D typedoc typedoc-plugin-markdown`
  2. Add `typedoc.json` (see below)
  3. `npx typedoc`

Example `typedoc.json`:
```
{
  "entryPoints": ["src/index.ts"],
  "out": "docs/api",
  "plugin": ["typedoc-plugin-markdown"],
  "excludePrivate": true,
  "excludeProtected": true,
  "hideGenerator": true
}
```

### Python
- Use `pdoc` or `sphinx`.
- Example with `pdoc`:
  1. `pip install pdoc`
  2. `pdoc -o docs/api src`

### Go
- Use `godoc`/`pkgsite`-compatible comments, or `gomarkdoc`:
  1. `go install github.com/princjef/gomarkdoc/cmd/gomarkdoc@latest`
  2. `gomarkdoc ./... > docs/api/REFERENCE.md`

### Java
- Use `javadoc`:
  1. `javadoc -d docs/api $(git ls-files '*.java')`

## Authoring style

- Document only public APIs and components.
- Start each API with a one-line summary, followed by parameter/returns tables and examples.
- Prefer small, copy-pasteable examples.
- Cross-link related APIs and guides using relative links.

## Navigation

- API Reference: `docs/api/`
- Components: `docs/components/`
- Guides: `docs/guides/`
- Examples: `docs/examples/`