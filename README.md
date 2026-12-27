# NSFW-AI

Collection of NSFW AI-generated images from Grok conversations.

## Content
- Adult characters only (Emilia and Rem from Re:Zero)
- Generated via Grok Imagine
- Focus on sensual, boudoir, and intimate anime-style scenes

## Images
All images are stored in the `pics/` directory as base64-encoded files (`.jpg.b64`).

### Decode instructions
```bash
# Decode a single image
base64 -d pics/image.jpg.b64 > pics/image.jpg

# Decode all
for f in pics/*.jpg.b64; do base64 -d "$f" > "${f%.b64}"; done
```

## Notes
These are AI-generated images of adult characters. No real people or minors are depicted.

Generated and collected on 2026-12-27.