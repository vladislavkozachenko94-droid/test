# Docs

This is the home for project documentation. Start below:

- API Reference: `./api/`
- Components: `./components/`
- Guides: `./guides/`
- Examples: `./examples/`

## Generating API docs

Choose the tool for your stack and output into `docs/api/`.

### TypeScript/JavaScript (TypeDoc)
- Install: `npm i -D typedoc typedoc-plugin-markdown`
- Config: `typedoc.json` at repo root
- Run: `npx typedoc`

### Python (pdoc)
- Install: `pip install pdoc`
- Run: `pdoc -o docs/api src`

### Go (gomarkdoc)
- Install: `go install github.com/princjef/gomarkdoc/cmd/gomarkdoc@latest`
- Run: `gomarkdoc ./... > docs/api/REFERENCE.md`

### Java (javadoc)
- Run: `javadoc -d docs/api $(git ls-files '*.java')`

## Conventions
- One concept per page
- Examples first; theory after
- Keep code snippets minimal and runnable
- Cross-link related pages with relative links