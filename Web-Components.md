All web components are imported in `src/ts/index.ts`.

When using TypeDoc to document web components, use the custom `@attribute` field to document the element's attributes.

Mandatory attribute documentation example:
```
@attribute aria-label (required) ARIA label (e.g., `Confirm deleting category Meditation`)
```
Optional attribute documentation example:
```
@attribute aria-label (optional, default: `Confirm`) ARIA label (e.g., `Confirm deleting category Meditation`)
```