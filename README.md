# Image to Prompt: Turn Reference Images into Reusable AI Prompts

English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md)

**Image to prompt** is a structured method for converting a reference image into an editable generation brief. It identifies subject, composition, camera, light, materials, color, typography, and exclusions instead of guessing a single vague caption.

[Analyze an image with the free Image to Prompt tool](https://image3.org/image-to-prompt?utm_source=github&utm_medium=repo&utm_campaign=github_image_to_prompt&utm_content=readme_primary)

![Image to prompt workflow separating product, material, light, palette, and prompt blocks](assets/image-to-prompt-workflow.webp)

## Why structured analysis wins

The goal is not to recover a hidden original prompt—there may never have been one. The goal is to create a prompt that explains the visible evidence well enough to reproduce the important qualities while remaining easy to modify.

Use six layers:

1. **Subject:** identity, form, material, surface condition, pose, and action.
2. **Composition:** crop, scale, balance, foreground, background, and negative space.
3. **Camera:** viewpoint, focal-length feel, depth of field, and perspective.
4. **Lighting:** source direction, softness, contrast, reflections, and shadow behavior.
5. **Style:** realism, era, medium, palette, texture, and emotional tone.
6. **Constraints:** aspect ratio, required details, forbidden artifacts, and text policy.

## Copy-ready template

```text
[Image type] featuring [primary subject and defining details].
COMPOSITION: [crop, placement, layers, negative space, aspect ratio].
CAMERA: [angle, lens feel, distance, depth of field].
LIGHTING: [key direction, softness, fill, rim, reflections, contrast].
MATERIALS: [surface, texture, translucency, wear, micro-details].
COLOR: [dominant palette, accent colors, saturation, tonal range].
STYLE: [visual language and mood using descriptive attributes].
KEEP: [critical identity or geometry constraints].
AVOID: [likely artifacts, unwanted text, logos, anatomy errors].
```

Use [Image3 Image to Prompt](https://image3.org/image-to-prompt?utm_source=github&utm_medium=repo&utm_campaign=github_image_to_prompt&utm_content=workflow) to create the first draft, then verify every claim against the source image.

## Product photography example

![Underwater smartphone product image used for material and lighting analysis](assets/underwater-smartphone-product.webp)

This image is useful because it requires separate instructions for glass, metal, water, bubbles, caustic light, and legible product geometry. A strong image-to-prompt analysis specifies how those materials interact; “phone underwater” does not. Open the [complete prompt and source details](https://image3.org/prompts/gpt-image-2/underwater-smartphone-product-shoot?utm_source=github&utm_medium=repo&utm_campaign=github_image_to_prompt&utm_content=example_product).

## Portrait example

![Minimal personal-branding portrait showing controlled crop, palette, and light](assets/minimalist-branding-portrait.webp)

For portraits, distinguish physical identity from art direction. Describe crop, pose, expression, wardrobe, background, and light while avoiding unsupported identity or sensitive-trait inferences. See the [full portrait prompt](https://image3.org/prompts/gpt-image-2/minimalist-personal-branding-portrait?utm_source=github&utm_medium=repo&utm_campaign=github_image_to_prompt&utm_content=example_portrait).

## Accuracy checklist

- Separate visible facts from interpretation.
- Use measurable spatial language: upper-left, eye level, one-third scale.
- Describe light through evidence in shadows and reflections.
- Name materials only when their behavior supports the claim.
- Quote visible text exactly or request no text; never invent wording.
- Replace artist or brand imitation with visual attributes when possible.
- Run a generation test and change only one prompt layer at a time.

## FAQ

### Can image-to-prompt recover the exact original prompt?

No. Many prompts can produce similar images, and editing, seeds, model settings, or reference inputs may not be visible. Treat the output as a useful reconstruction.

### How long should the prompt be?

Long enough to preserve the important evidence, but not a list of synonyms. Product and UI images generally need more geometric constraints than expressive landscapes.

### What about copyrighted references?

Analyze composition and technique, then create an original result. Do not assume that access to an image grants permission to reproduce protected characters, logos, or artwork.

## References and maintenance

All showcased examples link to their source prompt pages. Results vary by model and version, so retain a test image and record settings. Last reviewed: **July 16, 2026**.

See [CONTRIBUTING.md](CONTRIBUTING.md) before adding examples. MIT covers repository text and templates; source media keeps its own applicable rights.
