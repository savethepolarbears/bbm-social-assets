---
name: add-social-assets
description: Add, check, and publish images in bbm-social-assets (the public jsDelivr-served image host for BBM social scheduling). Use when adding a new batch of Facebook posts or story frames, verifying image sizes/metadata, or producing CDN URLs for scheduled posts.
---

# Adding social assets

This repo has no build or tests. It is a disposable public image host; files on
`main` are served through jsDelivr.

## Layout and naming

- One folder per brand/channel/month: `<brand>-<channel>-<YYYY-MM>/`
  - `vt-fb-2026-12/`, `vt-fb-2027-01/` – ViaTravelers Facebook feed photos
  - `vt-stories-2026-12/` – ViaTravelers story frames
- Lowercase, hyphenated file names with the brand prefix:
  `vt-<subject>.jpg`; story frames are numbered in order:
  `vt-story-<n>-<slug>.jpg`.
- JPEG only. Existing conventions:
  - Feed photos: long edge 2048 px (e.g. 2048x1536, 2048x1365), keep the EXIF
    `ImageDescription` (used as alt text / caption source).
  - Story frames: exactly 1080x1920 (9:16).

## Check images before committing

Tools come from `.agents/environment.json` (ImageMagick, exiftool, jpegoptim).

```bash
identify -format '%f %wx%h %b\n' <folder>/*.jpg        # dimensions + size
exiftool -s -s -s -ImageDescription <folder>/*.jpg     # alt text present?
jpegoptim --max=85 --preserve <folder>/*.jpg           # optional: shrink in place
convert in.jpg -resize '2048x2048>' -quality 85 out.jpg # resize oversized feed photo (ImageMagick 6)
```

Do not strip EXIF (`--strip-all`) on feed photos – the description is used.

## Publish

Commit and push to `main` (one commit per image or per batch, e.g.
`VT FB Jan 2027: vt-positano.jpg`). Public URL format:

```
https://cdn.jsdelivr.net/gh/savethepolarbears/bbm-social-assets@main/<folder>/<file>.jpg
```

Verify with `curl -sI <url> | head -1` (expect `HTTP/2 200`). jsDelivr caches
`@main` for up to 12h; to replace an image, use a new file name rather than
overwriting, or pin a commit SHA (`@<sha>`) in the URL.
