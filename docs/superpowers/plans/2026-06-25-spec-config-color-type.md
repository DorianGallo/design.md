# Spec-Config Primitive Type Definitions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move the Color and Dimension type definitions from hardcoded prose in `spec.mdx` into a data-driven `types:` section in `spec-config.yaml`, rendered dynamically the same way typography properties already are.

**Architecture:** Add a `types` map to the YAML config; extend the Zod schema and TypeScript exports in `spec-config.ts` to parse and expose it; add a `typeDefinitions()` pure renderer in `renderers.ts`; replace two hardcoded blocks in `spec.mdx` with a single `{typeDefinitions()}` call; wire the renderer into `generate.ts`; regenerate `docs/spec.md`.

**Tech Stack:** TypeScript, Bun (test runner + script runner), Zod (schema validation), MDX (spec template), remark (markdown processing)

## Global Constraints

- All test files use `bun:test` (`import { describe, it, expect } from 'bun:test'`)
- Run tests from `packages/cli/` with `bun test`
- Run spec generation from `packages/cli/` with `bun run spec:gen`
- Check spec is up to date with `bun run spec:gen --check`
- No new runtime dependencies
- Follow existing Apache 2.0 license header in every new file
- `Dimension` units are NOT duplicated in `types.Dimension` — the renderer reads them from `STANDARD_UNITS`

---

## File Map

| File | Action | What changes |
|---|---|---|
| `packages/cli/src/linter/spec-config.yaml` | Modify | Add `types:` section with Color and Dimension |
| `packages/cli/src/linter/spec-config.ts` | Modify | Add `TypeDefSchema`, `TypeDef` interface, `PRIMITIVE_TYPES` export, extend `SpecConfig` |
| `packages/cli/src/linter/spec-config.test.ts` | Modify | Add structural invariant tests for `PRIMITIVE_TYPES` |
| `packages/cli/src/linter/spec-gen/renderers.ts` | Modify | Add `typeDefinitions()` function |
| `packages/cli/src/linter/spec-gen/renderers.test.ts` | Create | Unit tests for `typeDefinitions()` output |
| `packages/cli/src/linter/spec-gen/generate.ts` | Modify | Bind `typeDefinitions` in MDX scope |
| `packages/cli/src/linter/spec-gen/compiler.test.ts` | Modify | Add `typeDefinitions` to the full spec.mdx compile test |
| `packages/cli/src/linter/spec-gen/spec.mdx` | Modify | Remove hardcoded Color+Dimension prose; add `{typeDefinitions()}` call |
| `docs/spec.md` | Regenerate | Output of `bun run spec:gen` |

---

## Task 1: Schema — add `types` to spec-config.yaml and spec-config.ts

**Files:**
- Modify: `packages/cli/src/linter/spec-config.yaml`
- Modify: `packages/cli/src/linter/spec-config.ts`
- Modify: `packages/cli/src/linter/spec-config.test.ts`

**Interfaces:**
- Produces:
  - `TypeDef` interface: `{ description: string; formats?: readonly string[]; note?: string }`
  - `PRIMITIVE_TYPES: Record<string, TypeDef>` — exported constant
  - `SpecConfig.PRIMITIVE_TYPES` — added to the aggregate type
  - `SPEC_CONFIG.PRIMITIVE_TYPES` — added to the bundle object

---

- [ ] **Step 1: Write the failing tests in spec-config.test.ts**

Open `packages/cli/src/linter/spec-config.test.ts`. Add `PRIMITIVE_TYPES` to the import at the top of the file:

```ts
import {
  loadSpecConfig,
  getSpecConfig,
  STANDARD_UNITS,
  SECTIONS,
  TYPOGRAPHY_PROPERTIES,
  COMPONENT_SUB_TOKENS,
  CORE_COLOR_ROLES,
  RECOMMENDED_TOKENS,
  EXAMPLES,
  CANONICAL_ORDER,
  SECTION_ALIASES,
  resolveAlias,
  VALID_TYPOGRAPHY_PROPS,
  VALID_COMPONENT_SUB_TOKENS,
  PRIMITIVE_TYPES,
} from './spec-config.js';
```

Then append this new `describe` block at the end of the file (before the final blank line):

```ts
describe('spec-config PRIMITIVE_TYPES', () => {
  it('contains Color and Dimension entries', () => {
    expect(PRIMITIVE_TYPES).toHaveProperty('Color');
    expect(PRIMITIVE_TYPES).toHaveProperty('Dimension');
  });

  it('every type has a non-empty description', () => {
    for (const [, def] of Object.entries(PRIMITIVE_TYPES)) {
      expect(def.description.length).toBeGreaterThan(0);
    }
  });

  it('Color has at least one format entry', () => {
    expect(PRIMITIVE_TYPES['Color']!.formats?.length).toBeGreaterThan(0);
  });

  it('Dimension has no formats list (units come from STANDARD_UNITS)', () => {
    expect(PRIMITIVE_TYPES['Dimension']!.formats).toBeUndefined();
  });
});
```

- [ ] **Step 2: Run tests to confirm they fail**

```bash
cd packages/cli && bun test src/linter/spec-config.test.ts
```

Expected: 4 new tests FAIL with something like `PRIMITIVE_TYPES is not exported` or `Cannot read properties of undefined`.

- [ ] **Step 3: Add `types:` section to spec-config.yaml**

Open `packages/cli/src/linter/spec-config.yaml`. Insert the following block **after the `units:` list and before the `sections:` key** (after line 30, before line 32):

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
    note: |
      All color values are internally converted to sRGB for WCAG contrast checking. The original format is preserved for display and export.

      Hex notation (`#RRGGBB`) remains the recommended default for simplicity and broad tooling support.
  Dimension:
    description: "A dimension value is a string with a unit suffix."
```

- [ ] **Step 4: Update spec-config.ts — add TypeDefSchema**

Open `packages/cli/src/linter/spec-config.ts`. After the `PropertyDefSchema` definition (around line 38), add:

```ts
const TypeDefSchema = z.object({
  description: z.string(),
  formats: z.array(z.string()).optional(),
  note: z.string().optional(),
});
```

- [ ] **Step 5: Add `types` to ConfigSchema**

In the same file, inside `ConfigSchema`, add a `types` field after the `color_roles` line:

```ts
  color_roles: z.array(z.string()).min(1),
  types: z.record(z.string(), TypeDefSchema).optional().default({}),
  recommended_tokens: z.record(z.string(), z.array(z.string())),
```

- [ ] **Step 6: Add TypeDef interface**

In the `// ── Interfaces ───` section (around line 89), add after `ComponentSubTokenDef`:

```ts
export interface TypeDef {
  /** Human-readable description of the type. */
  description: string;
  /** List of accepted format strings, rendered as bullets. */
  formats?: readonly string[];
  /** Follow-up note rendered as a separate paragraph. May contain \n\n for multiple paragraphs. */
  note?: string;
}
```

- [ ] **Step 7: Export PRIMITIVE_TYPES constant**

In the `// ── Constant exports ─────` section, after the `EXAMPLES` export (around line 145), add:

```ts
/** Primitive type definitions (Color, Dimension, etc.) for the spec document. */
export const PRIMITIVE_TYPES: Record<string, TypeDef> = config.types;
```

- [ ] **Step 8: Extend SpecConfig interface and SPEC_CONFIG bundle**

In the `SpecConfig` interface (around line 173), add:

```ts
  PRIMITIVE_TYPES: typeof PRIMITIVE_TYPES;
```

In the `SPEC_CONFIG` object (around line 187), add:

```ts
  PRIMITIVE_TYPES,
```

- [ ] **Step 9: Run tests to confirm they pass**

```bash
cd packages/cli && bun test src/linter/spec-config.test.ts
```

Expected: All tests PASS, including the 4 new `spec-config PRIMITIVE_TYPES` tests.

- [ ] **Step 10: Commit**

```bash
git add packages/cli/src/linter/spec-config.yaml packages/cli/src/linter/spec-config.ts packages/cli/src/linter/spec-config.test.ts
git commit -m "feat: add types section to spec-config for Color and Dimension definitions"
```

---

## Task 2: Renderer — add `typeDefinitions()` and wire into generate.ts

**Files:**
- Modify: `packages/cli/src/linter/spec-gen/renderers.ts`
- Create: `packages/cli/src/linter/spec-gen/renderers.test.ts`
- Modify: `packages/cli/src/linter/spec-gen/generate.ts`
- Modify: `packages/cli/src/linter/spec-gen/compiler.test.ts`

**Interfaces:**
- Consumes: `SpecConfig.PRIMITIVE_TYPES` (from Task 1), `SpecConfig.STANDARD_UNITS`
- Produces: `typeDefinitions(config: SpecConfig): string` exported from `renderers.ts`

---

- [ ] **Step 1: Create renderers.test.ts with failing tests**

Create `packages/cli/src/linter/spec-gen/renderers.test.ts`:

```ts
// Copyright 2026 Google LLC
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

import { describe, it, expect } from 'bun:test';
import { typeDefinitions } from './renderers.js';
import { SPEC_CONFIG } from '../spec-config.js';

describe('typeDefinitions', () => {
  it('includes **Color** with its description', () => {
    const result = typeDefinitions(SPEC_CONFIG);
    expect(result).toContain('**Color**');
    expect(result).toContain('A color value is any valid CSS color string');
  });

  it('renders Color formats as bullet list', () => {
    const result = typeDefinitions(SPEC_CONFIG);
    expect(result).toContain('- Hex:');
    expect(result).toContain('- Wide-gamut:');
    expect(result).toContain('- Mixing:');
  });

  it('includes **Dimension** with its description', () => {
    const result = typeDefinitions(SPEC_CONFIG);
    expect(result).toContain('**Dimension**');
    expect(result).toContain('A dimension value is a string with a unit suffix');
  });

  it('appends STANDARD_UNITS inline to Dimension', () => {
    const result = typeDefinitions(SPEC_CONFIG);
    expect(result).toContain('Valid units are:');
    for (const unit of SPEC_CONFIG.STANDARD_UNITS) {
      expect(result).toContain(unit);
    }
  });

  it('does not render units as a bullet list for Dimension', () => {
    const result = typeDefinitions(SPEC_CONFIG);
    const dimensionStart = result.indexOf('**Dimension**');
    const afterDimension = result.slice(dimensionStart);
    expect(afterDimension).not.toMatch(/\n- px/);
    expect(afterDimension).not.toMatch(/\n- em/);
  });

  it('renders Color note paragraph', () => {
    const result = typeDefinitions(SPEC_CONFIG);
    expect(result).toContain('internally converted to sRGB');
    expect(result).toContain('recommended default');
  });
});
```

- [ ] **Step 2: Run tests to confirm they fail**

```bash
cd packages/cli && bun test src/linter/spec-gen/renderers.test.ts
```

Expected: 6 tests FAIL with `typeDefinitions is not a function` or similar.

- [ ] **Step 3: Add typeDefinitions() to renderers.ts**

Open `packages/cli/src/linter/spec-gen/renderers.ts`. Add `TypeDef` to the import at the top:

```ts
import type { SpecConfig, TypographyPropertyDef, SectionDef, ComponentSubTokenDef, TypeDef } from '../spec-config.js';
```

Then append the new function at the end of the file (after `recommendedTokens`):

```ts
/** Primitive type definitions (Color, Dimension, etc.) for the schema section. */
export function typeDefinitions(config: SpecConfig): string {
  return Object.entries(config.PRIMITIVE_TYPES).map(([name, def]: [string, TypeDef]) => {
    let block = `**${name}**: ${def.description}`;
    if (def.formats?.length) {
      block += '\n\n' + def.formats.map((f: string) => `- ${f}`).join('\n');
    }
    if (name === 'Dimension') {
      block += ` Valid units are: ${config.STANDARD_UNITS.join(', ')}.`;
    }
    if (def.note) {
      block += '\n\n' + def.note.trim();
    }
    return block;
  }).join('\n\n');
}
```

- [ ] **Step 4: Run renderer tests to confirm they pass**

```bash
cd packages/cli && bun test src/linter/spec-gen/renderers.test.ts
```

Expected: All 6 tests PASS.

- [ ] **Step 5: Update compiler.test.ts — add typeDefinitions to full spec compile test**

Open `packages/cli/src/linter/spec-gen/compiler.test.ts`. In the `'compiles the full spec.mdx with spec-config scope'` test (around line 61), add `typeDefinitions` to the scope object:

```ts
    const scope = {
      ...cfg,
      frontmatterExample: () => renderers.frontmatterExample(cfg),
      colorsExample: () => renderers.colorsExample(cfg),
      typographyExample: () => renderers.typographyExample(cfg),
      componentsExample: () => renderers.componentsExample(cfg),
      typographyPropertyList: () => renderers.typographyPropertyList(cfg),
      sectionOrderList: () => renderers.sectionOrderList(cfg),
      componentSubTokenList: () => renderers.componentSubTokenList(cfg),
      recommendedTokens: () => renderers.recommendedTokens(cfg),
      typeDefinitions: () => renderers.typeDefinitions(cfg),
    };
```

Also add an assertion in that test to verify the Color definition appears in the output:

```ts
    expect(result).toContain('**Color**');
    expect(result).toContain('oklch()');
```

- [ ] **Step 6: Wire typeDefinitions into generate.ts scope**

Open `packages/cli/src/linter/spec-gen/generate.ts`. In the `scope` object (around line 42), add:

```ts
    typeDefinitions: () => renderers.typeDefinitions(cfg),
```

The full scope object should now be:

```ts
  const scope = {
    ...cfg,
    frontmatterExample: () => renderers.frontmatterExample(cfg),
    colorsExample: () => renderers.colorsExample(cfg),
    typographyExample: () => renderers.typographyExample(cfg),
    componentsExample: () => renderers.componentsExample(cfg),
    typographyPropertyList: () => renderers.typographyPropertyList(cfg),
    sectionOrderList: () => renderers.sectionOrderList(cfg),
    componentSubTokenList: () => renderers.componentSubTokenList(cfg),
    recommendedTokens: () => renderers.recommendedTokens(cfg),
    typeDefinitions: () => renderers.typeDefinitions(cfg),
  };
```

- [ ] **Step 7: Run all tests to confirm everything still passes**

```bash
cd packages/cli && bun test
```

Expected: All tests PASS (the full spec.mdx compile test will still pass because spec.mdx hasn't been updated yet — `typeDefinitions` is now in scope but not called from the template).

- [ ] **Step 8: Commit**

```bash
git add packages/cli/src/linter/spec-gen/renderers.ts packages/cli/src/linter/spec-gen/renderers.test.ts packages/cli/src/linter/spec-gen/generate.ts packages/cli/src/linter/spec-gen/compiler.test.ts
git commit -m "feat: add typeDefinitions renderer and wire into spec generator scope"
```

---

## Task 3: Template — update spec.mdx and regenerate docs/spec.md

**Files:**
- Modify: `packages/cli/src/linter/spec-gen/spec.mdx`
- Regenerate: `docs/spec.md`

**Interfaces:**
- Consumes: `typeDefinitions()` from Task 2 (available in MDX scope)

---

- [ ] **Step 1: Update the import lines in spec.mdx**

Open `packages/cli/src/linter/spec-gen/spec.mdx`. Line 1 currently imports `STANDARD_UNITS` from spec-config — that direct usage is being removed. Update line 1 to remove `STANDARD_UNITS`:

**Before (line 1):**
```mdx
import { SPEC_VERSION, STANDARD_UNITS, SECTIONS, TYPOGRAPHY_PROPERTIES, COMPONENT_SUB_TOKENS, CORE_COLOR_ROLES, RECOMMENDED_TOKENS, EXAMPLES } from '../spec-config.js'
```

**After (line 1):**
```mdx
import { SPEC_VERSION, SECTIONS, TYPOGRAPHY_PROPERTIES, COMPONENT_SUB_TOKENS, CORE_COLOR_ROLES, RECOMMENDED_TOKENS, EXAMPLES } from '../spec-config.js'
```

Update line 2 to add `typeDefinitions` to the renderers import:

**Before (line 2):**
```mdx
import { frontmatterExample, colorsExample, typographyExample, componentsExample, typographyPropertyList, sectionOrderList, componentSubTokenList, recommendedTokens } from './renderers.js'
```

**After (line 2):**
```mdx
import { frontmatterExample, colorsExample, typographyExample, componentsExample, typographyPropertyList, sectionOrderList, componentSubTokenList, recommendedTokens, typeDefinitions } from './renderers.js'
```

- [ ] **Step 2: Replace hardcoded Color and Dimension prose in spec.mdx**

In `spec.mdx`, find and replace the block from the hardcoded `**Color**` paragraph through the hardcoded `**Dimension**` line. The section to replace is lines 46–60:

**Remove this (lines 46–60):**
```mdx
**Color**: A color value is any valid CSS color string. Supported formats include:

- Hex: `#RGB`, `#RGBA`, `#RRGGBB`, `#RRGGBBAA`
- Named colors: `red`, `cornflowerblue`, `transparent`
- Functional: `rgb()`, `rgba()`, `hsl()`, `hsla()`, `hwb()`
- Wide-gamut: `oklch()`, `oklab()`, `lch()`, `lab()`
- Mixing: `color-mix(in srgb, ...)`

All color values are internally converted to sRGB for WCAG contrast checking. The original format is preserved for display and export.

Hex notation (`#RRGGBB`) remains the recommended default for simplicity and broad tooling support.

{typographyPropertyList()}

**Dimension**: A dimension value is a string with a unit suffix. Valid units are: {STANDARD_UNITS.join(', ')}.
```

**Replace with:**
```mdx
{typeDefinitions()}

{typographyPropertyList()}
```

After this edit, the schema section should flow: `{typeDefinitions()}` (Color + Dimension) → `{typographyPropertyList()}` (Typography) → `**Token References**:`.

- [ ] **Step 3: Run all tests to confirm nothing broke**

```bash
cd packages/cli && bun test
```

Expected: All tests PASS.

- [ ] **Step 4: Regenerate docs/spec.md**

```bash
cd packages/cli && bun run spec:gen
```

Expected output:
```
✅ Generated docs/spec.md (N lines)
```

- [ ] **Step 5: Verify the regenerated spec is accepted by the --check gate**

```bash
cd packages/cli && bun run spec:gen --check
```

Expected output:
```
✅ docs/spec.md is up to date.
```

- [ ] **Step 6: Inspect the generated output to confirm Color and Dimension appear correctly**

```bash
grep -A3 "\*\*Color\*\*" docs/spec.md
grep -A1 "\*\*Dimension\*\*" docs/spec.md
```

Expected for Color: bold name, followed by format bullets, followed by sRGB note.
Expected for Dimension: bold name with inline "Valid units are: px, em, rem." on the same paragraph.

- [ ] **Step 7: Commit**

```bash
git add packages/cli/src/linter/spec-gen/spec.mdx docs/spec.md
git commit -m "feat: replace hardcoded Color/Dimension prose in spec.mdx with typeDefinitions() renderer"
```

---

## Self-Review

**Spec coverage check:**

| Spec requirement | Task that covers it |
|---|---|
| Add `types:` to spec-config.yaml with Color and Dimension | Task 1, Step 3 |
| Zod schema validates the new `types` field | Task 1, Steps 4–5 |
| `TypeDef` interface exported from spec-config.ts | Task 1, Step 6 |
| `PRIMITIVE_TYPES` constant exported | Task 1, Step 7 |
| `SpecConfig` interface and `SPEC_CONFIG` bundle include `PRIMITIVE_TYPES` | Task 1, Step 8 |
| Structural invariant tests for `PRIMITIVE_TYPES` | Task 1, Step 1 |
| `typeDefinitions()` renderer in renderers.ts | Task 2, Step 3 |
| Dimension units come from `STANDARD_UNITS`, not duplicated | Task 2, Step 3 (name === 'Dimension' branch) |
| Color note renders both paragraphs | Task 2, Step 3 (`def.note.trim()`) |
| `typeDefinitions` bound in generate.ts scope | Task 2, Step 6 |
| Full spec.mdx compile test updated | Task 2, Step 5 |
| Hardcoded Color prose removed from spec.mdx | Task 3, Step 2 |
| Hardcoded Dimension prose removed from spec.mdx | Task 3, Step 2 |
| `STANDARD_UNITS` removed from spec.mdx import | Task 3, Step 1 |
| `typeDefinitions` added to spec.mdx import | Task 3, Step 1 |
| docs/spec.md regenerated | Task 3, Steps 4–5 |

**Placeholder scan:** No TBDs, no "similar to above", all code shown explicitly. ✓

**Type consistency:**
- `TypeDef` defined in Task 1 Step 6, imported in Task 2 Step 3 — matches.
- `PRIMITIVE_TYPES: Record<string, TypeDef>` used in Task 2 renderer — matches Task 1 export.
- `typeDefinitions(config: SpecConfig): string` defined in Task 2, called in Task 3 — matches.
- `SpecConfig.PRIMITIVE_TYPES` added in Task 1, used in `renderers.ts` via `config.PRIMITIVE_TYPES` — matches.
