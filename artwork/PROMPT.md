# Image generation prompt

The project asset was generated with the built-in OpenAI image generation tool. The commissioner-provided Baiyan character sheet was used as a visual reference only and is not included in this repository.

```text
Use case: stylized-concept
Asset type: Codex Desktop pet pose board and sprite anchor
Primary request: Create an original, production-ready 3-by-3 pose board for Baiyan / 白砚, retaining her white short bob, white cat ears, purple-grey eyes, right-side black bow, black “41” hoodie, black shorts, socks and trainers.
Input image: supplied Baiyan character sheet, visual reference only.
Scene/backdrop: perfectly flat solid #00ff00 chroma-key background, no floor.
Pose layout: exactly nine separate full-body poses in a clean 3x3 grid: idle; run right; run left; wave; joyful hop; frustrated; waiting; typing at a small dark unbranded laptop; presenting a completed task.
Style: polished Japanese chibi game sprite, crisp outlines and soft cel shading, readable at 192x208 pixels.
Constraints: equal scale; no overlap; no panel borders; no text except hoodie number “41”; no watermark, logos, shadows, cropped limbs, extra characters, or green in the character.
```

The source image used a removable chroma-key background. The local `remove_chroma_key.py` helper created `artwork/generated/baiyan-pose-board.png`; `scripts/build_assets.py` crops the board and deterministically creates the atlas and previews.
