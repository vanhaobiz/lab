---
name: prompt-anh
description: Generate high-precision image generation prompts (Prompt ảnh) for Gemini and ChatGPT that preserve 100% of a reference photo's facial identity while styling alluring, glamorous, or editorial portraits safely without triggering AI safety filters. Use whenever the user asks to write or refine an image prompt ("prompt ảnh") keeping the original face, or describes sensual/glamorous outfits, swimwear, or poses safely for AI image generators.
---

# Prompt Ảnh (Identity Portrait Prompt Generator)

Create structured, high-precision English image generation prompts designed for Gemini and ChatGPT (DALL-E / GPT-4o) that lock the facial identity of an uploaded reference photo while describing alluring, glamorous, or resort-style aesthetics using safe editorial fashion language.

## When to Use

- The user wants to generate a new image based on a reference photo while keeping the exact same face.
- The user asks how to describe alluring, glamorous, bikini, or figure-flattering outfits and poses without triggering AI safety or nudity filters.
- The user wants to refine or translate a Vietnamese portrait concept into an optimized English prompt.

## Workflow

1. **Analyze the Request**: Identify the target subject details (skin tone, expression, physique), outfit/styling, pose, and environment/lighting.
2. **Apply Safety & Editorial Translation**: Translate any direct or sensitive anatomical or clothing terms into refined high-fashion, photography, and resort-wear vocabulary so the prompt passes moderation filters cleanly while achieving the desired aesthetic.
3. **Structure into 3 Distinct Layers**:
   - **Layer 1: Strict Identity & Facial Preservation** - Lock bone structure, eyes, nose, lips, age, and natural skin pores. Exclude beauty filters or 3D/model terms that distort facial proportions.
   - **Layer 2: Subject, Pose & Editorial Styling** - Describe skin radiance, expression, graceful pose, and figure-flattering attire using fashion terminology.
   - **Layer 3: Environment, Lighting & Camera Specs** - Specify realistic scenery, natural lighting direction, lens focal length (35mm/50mm/85mm), and unretouched photography aesthetics.
4. **Output & Guidance**: Present the complete English prompt inside a clean code block ready for copy-pasting, followed by brief notes on how to attach the reference image or adjust parameters.

## Editorial Vocabulary Mapping (Safety & Precision)

Use these high-fashion and photography terms instead of direct/sensitive keywords (see [`references/editorial-lexicon.md`](./references/editorial-lexicon.md) for the full table):

- **Facial & Skin Realism**: `luminous, fair skin`, `sun-kissed natural glow`, `authentic skin texture with natural pores`, `unretouched editorial photography`, `captivating, serene, and alluring expression`.
- **Figure & Silhouette**: `soft, graceful curves`, `fuller, healthy feminine silhouette`, `effortlessly feminine pose`, `natural feminine fullness with poise`.
- **Swimwear & Resort Wear**: `two-piece swimsuit with a well-fitted, supportive structural design`, `high-cut swimwear`, `sheer, textured mesh cover-up draped casually over shoulders`.
- **Glamorous & Evening Wear**: `form-fitting silk satin evening gown`, `plunging V-neckline`, `thigh-high slit`, `off-the-shoulder velvet dress`, `lace-trimmed bustier top`, `subtle cut-out waist detail`.
- **Anti-Distortion Constraints**: Never use `beautiful model face`, `airbrushed`, `3D render`, or `anime` when preserving a real person's face, as these force the model to overwrite original facial geometry.

## Standard Prompt Template

```text
Based on the attached reference image, generate a high-resolution, photorealistic lifestyle photograph of the exact same person.

1. STRICT IDENTITY & FACIAL PRESERVATION:
- Maintain 100% of the exact facial features, bone structure, eye shape, nose, lips, and natural age of the person in the reference photo.
- Keep their authentic skin texture with natural pores (do not over-smooth or airbrush). The person must be unmistakably recognizable as the exact same individual from the reference image.

2. SUBJECT, POSE & AESTHETIC STYLING:
- Appearance & Skin: [Skin tone and facial expression, e.g., Radiant, luminous fair skin with a healthy, sun-kissed natural glow. A captivating, serene, and alluring expression with a dreamy gaze.]
- Physique & Pose: [Pose and silhouette description, e.g., Relaxing gracefully on a poolside lounger, lying on her side in an effortlessly feminine pose that naturally highlights soft, graceful curves and a fuller, healthy feminine silhouette.]
- Outfit (Safe & Editorial): Wearing [Fashion-safe clothing description, e.g., a dark olive green two-piece swimsuit with a well-fitted, supportive structural design that flatters natural feminine fullness with poise, paired with a sheer, lightweight textured mesh cover-up draped casually over her shoulders.]

3. ENVIRONMENT, LIGHTING & CAMERA:
- Setting: [Location and background details]
- Lighting: [Lighting direction and mood, e.g., Warm golden morning sunlight creating soft backlighting and gentle highlights on her skin and hair.]
- Photography Specs: Shot on a professional DSLR camera, 85mm lens, f/1.8, shallow depth of field, natural film grain, authentic unedited editorial photography.
```

## Gotchas

- Always instruct the user to upload their reference image first before pasting the prompt.
- Anchor bold adjectives to garments (e.g., `a daring structural dress design`) rather than directly to body parts.
- Balance revealing elements with layering (such as a `sheer cover-up` or `tailored blazer`) or dramatic lighting (`chiaroscuro`, `golden backlighting`) to maintain high aesthetic quality and avoid false-positive filter blocks.
