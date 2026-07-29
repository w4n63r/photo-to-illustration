# Photo to Illustration

[![skills.sh](https://skills.sh/b/w4n63r/photo-to-illustration)](https://skills.sh/w4n63r/photo-to-illustration)

A reusable AI skill that transforms portrait and fashion photographs into hand-drawn editorial illustrations.

## What It Does

Converts photos into a distinct illustration style featuring:
- Black ink pen line work
- Flat matte color blocks
- Cross-hatching shadow technique
- Simplified facial features with preserved expression
- Natural fabric folds
- Clean solid backgrounds

## Quick Use

Copy the prompt below into any image-to-image AI tool (Midjourney, DALL-E, Stable Diffusion, etc.):

```
Transform this photograph into a hand-drawn fashion editorial illustration. Use visible black ink pen line work, flat matte color blocks with minimal gradient, simplified facial features, natural fabric folds, light cross-hatching for shadow areas. Match the exact clothing colors from the original photo — do not shift or reinterpret colors. Dark garments must stay deep and rich, not lightened or washed out; light and white garments must stay light and bright. Preserve the subject's pose and overall composition. Remove photorealistic skin textures, fabric details, and complex backgrounds — use a clean solid backdrop with no drop shadows or shading behind the subject. High-quality 2D illustration, no text, no watermark, no frame.
```

**Recommended image strength / fidelity: 0.65**

## Install as a Skill

```bash
npx skills add w4n63r/photo-to-illustration
```

## Documentation

See [SKILL.md](skills/photo-to-illustration/SKILL.md) for complete documentation including:
- Full-body shot variant
- Close-up portrait variant
- Male/female subject adjustments
- Formal/casual attire adjustments
- Troubleshooting guide
- Fidelity parameter guide

## Development

This skill was developed through 9+ iterative versions of prompt optimization, tested across multiple real photographs. Key improvements from testing:

1. **Clothing color preservation**: Added explicit instructions for both dark and light garments
2. **Fabric detail balance**: Changed from "simplified clothing folds" to "natural fabric folds" for better garment structure
3. **Background cleanup**: Added explicit prohibition of drop shadows and shading behind subjects
4. **Color matching**: Upgraded from "preserve outfit colors" to "match exact clothing colors — do not shift or reinterpret"
5. **Face limitation acknowledged**: Image-to-image models inherently alter facial features under strong stylization

## License

MIT
