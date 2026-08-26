---
name: create-brand-mockup-system
description: Create a cohesive, realistic brand-mockup campaign from a supplied logo, brand kit, website, repository, or visual reference. Use when the user asks for branded product mockups, merchandise, stationery, devices, signage, event booths, billboards, vehicle branding, welcome kits, a complete mockup set, or a repeatable visual-production system. Infer or confirm whether the brand is a physical product, internet service, or hybrid and whether print deliverables belong before selecting applications. Preserve identity faithfully, generate and audit the assets, and always package the final set as a downloadable ZIP.
---

# Create Brand Mockup System

Turn existing identity assets into a product-relevant mockup system. Optimize for a believable brand world, not for placing the same logo on arbitrary objects.

## Workflow

### 1. Collect and inspect sources

- Locate the master logo, preferably SVG or transparent high-resolution PNG.
- Inspect every supplied visual before generating anything.
- If a repository or brand directory is supplied, read its brand notes, tokens, prompts, landing-page styles, and existing campaign assets.
- Identify the business, audience, product, brand position, channels, and intended use.
- Infer what the business sells and how customers experience it from the brief and current production surfaces. Do not start generating yet.
- Treat the master logo as immutable. Never redraw, restyle, respell, simplify, or substitute it unless the user explicitly requests a redesign.

### 2. Classify the product before creating

Record two decisions before selecting any mockup:

1. Product model: physical product, internet service, or hybrid.
2. Print scope: print deliverables are part of the brand, are not part of it, or remain unknown.

- State the inferred classification briefly and cite the evidence from the brief, website, repository, or supplied visuals.
- When either decision cannot be inferred confidently, ask the user these questions before generating:
  - “Does the brand include print deliverables?”
  - “Is the brand a physical product, an internet service, or both?”
- Do not ask merely for confirmation when the sources answer both questions clearly.
- Do not generate while either classification remains materially ambiguous. Different product models require different mockup sets.

### 3. Write a compact brand brief

Capture:

- exact brand name and logo variants;
- primary, secondary, neutral, and background colors;
- typography character, not merely font names;
- materials, lighting, geometry, and photographic tone;
- product truth: what the company actually does;
- product model and print scope from the classification step;
- identity invariants: shapes, spacing, casing, symbol-to-wordmark relationship;
- anti-vibe: visual categories the brand must not resemble;
- approved copy and prohibited fabricated details.

If the source system contains conflicts, prefer current production surfaces over stale brand-book examples and state the choice.

### 4. Select a relevant set

Choose 6–12 applications across at least three roles:

1. Identity proof: cards, stationery, access badge, office sign.
2. Product proof: phone, tablet, desktop, packaging, demo interface.
3. Environment proof: billboard, conference stage, booth, roll-up, reception.
4. Culture proof: shirt, notebook, welcome kit, restrained event merchandise.

Use [mockup-catalog.md](references/mockup-catalog.md) to route by product model and print scope, then select and reject applications. Do not include packaging for an internet-only service, device screens for a physical-only product, or print collateral when print is outside the brand. Do not include a vehicle, cup, apparel item, or unrelated object merely because another reference set used one.

### 5. Establish the anchor system

- Generate one identity mockup and one product mockup first.
- Use one image-generation call per distinct asset.
- Carry the same palette, surface treatment, lighting logic, and typographic tone through later assets.
- Allow each surface to use the brand differently: products may use a small logo, while billboards may use campaign copy and enlarged symbol fragments.
- Continue automatically after an internal quality check unless the user asks to approve each batch.

### 6. Build production prompts

Read [prompt-recipes.md](references/prompt-recipes.md) before generating.

Every prompt must specify:

- the reference image's role;
- exact logo and wordmark invariants;
- asset type and intended use;
- physically plausible scene, material, camera, scale, and lighting;
- controlled palette;
- exact copy in quotation marks;
- explicit exclusions based on the anti-vibe;
- no watermark and no extra logos.

Keep in-image text minimal. Never invent phone numbers, names, URLs, emails, awards, certifications, or product claims. Omit them when the user has not supplied them.

### 7. Generate and inspect

- Use the built-in image-generation tool by default.
- Use the master raster logo as a mandatory reference for every generated asset.
- Inspect each result for identity fidelity, text, realism, relevance, and consistency.
- Regenerate only the failed asset with one targeted correction; do not restart the whole set.
- Preserve successful images unchanged.

### 8. Quality gate

Reject or revise an asset when any of these are true:

- the symbol geometry, wordmark, casing, or spelling drifted;
- copy is unnatural, misspelled, generic, or inconsistent;
- a mockup implies the wrong industry;
- a mockup conflicts with the classified product model or invents a print program;
- the brand looks like gaming, defense, crypto, sports, fashion, or a beverage without strategic reason;
- colors are fluorescent or overused when the palette calls for restraint;
- materials, shadows, perspective, mounting, handles, anatomy, or screens are implausible;
- every surface repeats the full logo and slogan;
- fake contact data or claims appear;
- the interface is a random HUD or analytics dashboard instead of the real product story.

### 9. Package the set

For project-bound work, keep final assets beside the project rather than only in a generated-image cache. Use stable descriptive filenames and add:

- `PROMPTS.md` with the shared direction and per-asset prompt;
- `MANIFEST.md` with filename, purpose, aspect ratio, copy, and status;
- a contact sheet when the set contains more than six images.

- Always create one ZIP containing every approved image, `PROMPTS.md`, `MANIFEST.md`, and the contact sheet when required.
- Give the user a direct download link to the ZIP. Do not finish with only loose images or a folder path.
- Exclude rejected iterations, temporary source conversions, caches, credentials, and unrelated project files from the ZIP.
- Do not overwrite earlier approved assets. Use versioned filenames for iterations.

## Handoff

Lead with the downloadable ZIP and the completed set. Mention the classified product model, print scope, strongest assets, any placeholder or rejected output, and the exact decisions that made the set relevant to the business. Do not claim files were added to a source repository unless that write actually occurred.
