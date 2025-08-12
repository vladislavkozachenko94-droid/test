# API Reference

No public APIs detected yet. When code is added, generate docs into this folder. See the root `README.md` for generation options (TypeDoc, pdoc, gomarkdoc, javadoc).

## How to structure API pages
- One file per public function/class/module
- Include signature, params/returns, description, and examples
- Cross-link related APIs

## Sample API page
```
# add

Adds two numbers and returns the sum.

## Signature
```ts
function add(a: number, b: number): number
```

## Parameters
- a (number): First addend
- b (number): Second addend

## Returns
- number: Sum of `a` and `b`

## Examples
```ts
add(2, 3) // 5
add(-1, 1) // 0
```

## See also
- subtract
```