# Development Guide

Blogic University Next.js App Router template.

## Structure

- `src/`: App source root
- `src/hooks/`: React hooks
- `src/types/`: Types and constants
- `src/helpers/`: Utility functions
- `src/components/`: React components

## Commands

Use `npm` only. Do not use `pnpm`, `yarn`, or `bun`.

- Type check: `npm run ts`
- Format: `npm run lint` (biome.js)
- Lint: `npm run format` (biome.js)

## Code Rules

- Do not use `any`.
- Do not use classes.
- Import Zod as:

```ts
import * as z from "zod";
```
