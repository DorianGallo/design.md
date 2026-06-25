---
name: spec-config-color-type
description: Add a data-driven `types` section to spec-config.yaml so Color and Dimension definitions are generated from config rather than hardcoded in spec.mdx
metadata:
  type: project
  issue: 97
  branch: fix/spec-config-color-type
---

# Design: Data-driven primitive type definitions (issue #97)

## Problem

`spec-config.yaml` is the single source of truth for the DESIGN.md format specification, but the Color and Dimension type definitions are hardcoded as static prose in `spec.mdx`. Anyone reading only the YAML cannot learn what a Color value is. The goal is to make these definitions fully data-driven — the same pattern already used for typography properties and component sub-tokens.

## Solution overview

Add a `types:` map to `spec-config.yaml`. Each entry describes one primitive type (Color, Dimension) with its description, optional accepted-format list, and optional follow-up note. A new `typeDefinitions()` renderer in `renderers.ts` converts this map to markdown. The two hardcoded blocks in `spec.mdx` are replaced with a single `{typeDefinitions()}` call.

---

## 1. `spec-config.yaml` — new `types:` section

Inserted after `units:`, before `sections:`.

```yaml
types:
  Color:
    description: "A color value is any valid CSS color string. Supported formats include:"
    formats:
      - "Hex: `#RGB`, `#RGBA`, `#RRGGBB`, `#RRGGBBAA`"
      - "Named colors: `red`, `cornflowerblue`, `transparent`"
      - "Functional: `rgb()`, `rgba()`, `hsl()`, `hsla()`, `hwb()`"
      - "Wide-gamut: `oklch()`, `oklab()`, `lch()`, `lab()`"
      - "Mixing: `color-mix(in srgb, ...)`"
    note: "All color values are internally converted to sRGB for WCAG contrast checking. The original format is preserved for display and export.\n\nHex notation (`#RRGGBB`) remains the recommended default for simplicity and broad tooling support."
  Dimension:
    description: "A dimension value is a string with a unit suffix."
    # no formats — units are appended automatically from the top-level `units` array
```

**Key decision:** `Dimension` has no `units` field in the type definition; the renderer appends "Valid units are: px, em, rem." from the already-existing top-level `STANDARD_UNITS`. This avoids duplication.

---

## 2. `spec-config.ts` — schema, interface, exports

### Zod schema additions

```ts
const TypeDefSchema = z.object({
  description: z.string(),
  formats: z.array(z.string()).optional(),
  note: z.string().optional(),
});

// inside ConfigSchema:
types: z.record(z.string(), TypeDefSchema).optional().default({}),
```

### New TypeScript interface

```ts
export interface TypeDef {
  description: string;
  formats?: readonly string[];
  note?: string;
}
```

### New constant and SpecConfig extension

```ts
export const PRIMITIVE_TYPES: Record<string, TypeDef> = config.types;

// Add to SpecConfig interface:
PRIMITIVE_TYPES: typeof PRIMITIVE_TYPES;

// Add to SPEC_CONFIG bundle:
PRIMITIVE_TYPES,
```

---

## 3. `renderers.ts` — `typeDefinitions()` function

New pure renderer. `Dimension` is the only type that gets units appended (by name match), keeping all other types generic.

```ts
export function typeDefinitions(config: SpecConfig): string {
  return Object.entries(config.PRIMITIVE_TYPES).map(([name, def]) => {
    let block = `**${name}**: ${def.description}`;
    if (def.formats?.length) {
      block += '\n\n' + def.formats.map(f => `- ${f}`).join('\n');
    }
    if (name === 'Dimension') {
      block += ` Valid units are: ${config.STANDARD_UNITS.join(', ')}.`;
    }
    if (def.note) {
      block += '\n\n' + def.note;
    }
    return block;
  }).join('\n\n');
}
```

---

## 4. `spec.mdx` — replace hardcoded blocks

**Remove** lines 46–60 (the Color and Dimension static paragraphs).

**Replace** with:

```mdx
{typeDefinitions()}
```

Update the import at the top of `spec.mdx`:

```mdx
import { ..., typeDefinitions } from './renderers.js'
```

---

## 5. `generate.ts` — bind renderer into scope

```ts
typeDefinitions: () => renderers.typeDefinitions(cfg),
```

---

## 6. Tests

### `spec-config.test.ts` — structural invariants

- `PRIMITIVE_TYPES` contains at least `Color` and `Dimension`.
- Each entry has a non-empty `description`.
- Type names are unique (already guaranteed by `z.record`, but worth asserting).

### `renderers.test.ts` (new file, or added to `compiler.test.ts`)

- `typeDefinitions()` output includes `**Color**` and `**Dimension**`.
- `typeDefinitions()` output includes at least one format bullet for Color.
- `typeDefinitions()` output includes `STANDARD_UNITS` values for Dimension.
- `typeDefinitions()` output does NOT include a `units` bullet list for Dimension (units are appended inline, not as a list).

### Regenerate spec

Run `bun run spec:gen` and verify `bun run spec:gen --check` passes (CI gate).

---

## Files changed

| File | Change |
|---|---|
| `packages/cli/src/linter/spec-config.yaml` | Add `types:` section |
| `packages/cli/src/linter/spec-config.ts` | Add `TypeDefSchema`, `TypeDef`, `PRIMITIVE_TYPES`, extend `SpecConfig` |
| `packages/cli/src/linter/spec-gen/renderers.ts` | Add `typeDefinitions()` |
| `packages/cli/src/linter/spec-gen/spec.mdx` | Replace hardcoded Color+Dimension prose with `{typeDefinitions()}` |
| `packages/cli/src/linter/spec-gen/generate.ts` | Bind `typeDefinitions` in scope |
| `packages/cli/src/linter/spec-config.test.ts` | Add invariant tests for `PRIMITIVE_TYPES` |
| `packages/cli/src/linter/spec-gen/compiler.test.ts` | Add renderer output tests |
| `docs/spec.md` | Regenerated output |

## Out of scope

- Composite types (Typography) — not a primitive, not referenced in the issue.
- Runtime linter validation using the types map — no change to linter behaviour.
- Adding more types beyond Color and Dimension — YAGNI.
