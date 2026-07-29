---
name: photo-to-illustration
description: Transform portrait and fashion photographs into hand-drawn editorial illustrations with black ink line work, flat color blocks, and cross-hatching. Use when users want to convert a photo to an illustration, turn a picture into a fashion sketch, or apply a line-art/flat-illustration style. Works with any image-to-image AI model.
---

# Photo to Illustration

Transform portrait and fashion photographs into a hand-drawn editorial illustration style. The output features visible black ink pen line work, flat matte color blocks, simplified facial features, natural fabric folds, light cross-hatching for shadow areas, and a clean solid background.

## When to Use

- User says "convert this photo to illustration", "turn this into a sketch", "make this look like a fashion drawing"
- User provides a portrait or full-body fashion photo and wants a stylized illustration version
- User asks for 照片转插画 / 照片转手绘风格

NOT for: general photo filters, oil painting, watercolor, anime, or other unrelated art styles.

## How to Generate

Call any image-to-image model with the following parameters:

### Core Prompt

```
Transform this photograph into a hand-drawn fashion editorial illustration. Use visible black ink pen line work, flat matte color blocks with minimal gradient, simplified facial features, natural fabric folds, light cross-hatching for shadow areas. Match the exact clothing colors from the original photo — do not shift or reinterpret colors. Dark garments must stay deep and rich, not lightened or washed out; light and white garments must stay light and bright. Preserve the subject's pose and overall composition. Remove photorealistic skin textures, fabric details, and complex backgrounds — use a clean solid backdrop with no drop shadows or shading behind the subject. High-quality 2D illustration, no text, no watermark, no frame.
```

### Key Parameters

| Parameter | Recommended | Notes |
|-----------|-------------|-------|
| Image strength / fidelity | 0.65 | Balances stylization with likeness. 0.5 for more stylized, 0.8 for closer to photo |
| Quality | High / Best | Use the highest quality setting available |
| Mode | Image-to-image | Requires both an input photo and the text prompt |

### Full-Body Shot Variant

For photos showing the entire body and outfit:

```
Transform this full-body photograph into a fashion illustration. Use black ink contour lines, flat coloring with subtle shading via cross-hatching, simplified facial features, natural fabric folds. Preserve the exact pose, clothing cut and colors, proportions, and footwear. Match the exact clothing colors from the photo — do not shift or reinterpret them. Dark garments must stay deep and rich; light and white garments must stay light and bright. Use a clean solid studio backdrop with no drop shadows or shading behind the subject. Editorial illustration style, 2D, no text, no watermark.
```

## Adjustments

If the result is not ideal:

| Problem | Solution |
|---------|----------|
| **Face doesn't match original** | Increase image strength/fidelity to 0.75–0.85. Note: heavy stylization will always alter facial features to some degree. |
| **Not stylized enough** | Decrease image strength/fidelity to 0.4–0.55 |
| **Dark clothing too light/washed out** | Append to prompt: "dark garments like black pants must remain deep black, not gray — preserve the original darkness and richness of all dark-colored clothing" |
| **Light clothing too dark** | Append to prompt: "keep light-colored and white garments light and bright — do not darken or over-saturate them" |
| **Colors don't match original** | Add specific color notes: "the subject wears a [color] [garment] and [color] [garment]" |
| **Background has shadows/lines behind subject** | Append to prompt: "no drop shadows or shading behind the subject, clean flat solid background only" |
| **Pose or composition wrong** | Add to prompt: "preserve the exact hand position, head tilt, and body posture" |

## Fidelity Guide

| Strength/Fidelity | Effect | When to Use |
|-------------------|--------|-------------|
| 0.35–0.50 | Heavily stylized, looser likeness | Abstract or highly stylized preference |
| 0.50–0.65 | Balanced (default) | Most photos |
| 0.65–0.80 | Closer to original, subtle stylization | Need stronger likeness |
| 0.80–0.95 | Very close to photo, minimal stylization | Near-photorealistic preference |

## Subject Variations

See `references/prompts.md` for prompt adjustments based on:
- Close-up portraits vs. full-body shots
- Male vs. female subjects
- Formal/business attire vs. casual/streetwear

## Credits

This skill was developed through extensive iterative testing (9+ versions) across multiple photo types. Key learnings:
- Image-to-image models have inherent limits in preserving exact facial identity under strong stylization
- Clothing color fidelity requires explicit instructions for both dark and light garments
- "Natural fabric folds" preserves garment structure better than "simplified clothing folds"
- Background instructions must explicitly forbid drop shadows and shading
