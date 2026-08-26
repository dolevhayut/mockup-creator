# Production Prompt Recipes

## Shared scaffold

```text
Use case: product-mockup or ads-marketing
Asset type: <specific artifact and aspect ratio>
Input image: mandatory identity reference. Preserve the exact <brand> symbol silhouette and exact wordmark; do not redraw, restyle, respell, simplify, or substitute it.
Scene: <physically plausible environment>
Subject: <object, product, or installation>
Brand application: <where the full logo, symbol fragment, pattern, or copy appears>
Style: <brand position and photographic/rendering treatment>
Palette: <exact brand colors and restraint rules>
Composition: <camera angle, framing, negative space, scale>
Text: "<exact approved copy>"
Constraints: realistic materials and shadows; no invented contact details or claims; no extra logos; no watermark.
Avoid: <anti-vibe categories, colors, motifs, and common failure modes>
```

## Prompt rules

- Name one principal visual idea per asset.
- Describe the physical application before stylistic adjectives.
- Repeat logo invariants in every prompt.
- State where the full logo belongs and where only a symbol fragment or pattern belongs.
- Quote exact copy and keep it short enough for the viewing distance.
- Replace vague terms such as “futuristic” with material, light, geometry, and mood.
- Include intended industry and audience when adjacent visual categories could confuse the brand.
- Use “restrained edge light” instead of “neon” for premium technology brands.

## Identity mockup recipe

```text
Create a realistic <card/sign/notebook> in <material>. Apply the full logo once at a natural production scale. Use the symbol as a subtle <debossed relief/crop/translucent pattern> elsewhere. Show believable printing, mounting, texture, perspective, and contact shadows. Omit contact fields that were not supplied.
```

## Product-device recipe

```text
Show a believable product state on <device>. The UI must demonstrate <real product job> rather than generic analytics. Use the full logo in one interface location. Keep screens legible and physically integrated with the device. Show one approved headline at most.
```

## Billboard recipe

```text
Build the layout around one exact headline readable from a distance. Use large negative space, one supporting symbol-derived composition, and a small logo signature. No paragraph copy, fake metrics, or interface screenshots unless the viewing distance supports them.
```

## Stage or booth recipe

```text
Use architectural scale and realistic event infrastructure. Put the product story on screens and the symbol in the environment. Keep audience, cables, fixtures, lighting, viewing distance, and mounting believable. Avoid arena lighting and sci-fi portals.
```

## Welcome-kit recipe

```text
Use a fitted rigid box with 3–5 relevant objects. Give the inside lid the full logo and distribute subtle symbol fragments across no more than two items. Avoid repeating the logo on every object and exclude random gadgets.
```

## Targeted revision examples

- “Change only the wordmark to match the reference; keep composition, materials, lighting, and objects unchanged.”
- “Remove only the fabricated phone number and URL; preserve the card design and logo.”
- “Reduce violet saturation and glow by half; keep all geometry and typography unchanged.”
- “Replace the generic dashboard with the supplied product interface; preserve the device and scene.”
