> VISUAL VERDICT: the open-source low-poly models are **REJECTED_FOR_CORE_ART**. They are kept for technical prototypes only. 3C and the original CodePets art remain the visual baseline.

# KidsCode CodePets Art Assets

Public art-asset repository for KidsCode CodePets. This repository is intentionally separate from the product codebase so large images, review boards, and art manifests do not pollute the application repository.

- Status: **public, art-only**
- Current character: CP001 小码 Codey
- Current direction: 3C
- 3C-A visual status: `VISUALLY_ACCEPTED_AS_BASELINE`
- 3C-A engineering status: **not accepted** (alpha/safe-margin/three-view/A-pose pending)
- 3C-B image: **not yet produced** (expected from ChatGPT; Agent imports and checks)
- No API keys, tokens, accounts, or production data are stored here.
- Remote: https://github.com/ydjb7g9yyc-create/kidscode-codepets-art (public)

---

## Current asset: CP001 S03 3C

![CP001 3C candidate](assets/CP001/3C/original/CP001-S03-3C-CANDIDATE.png)

| Item | Value |
|---|---|
| File | `assets/CP001/3C/original/CP001-S03-3C-CANDIDATE.png` |
| Size / mode | 724 × 724 RGBA |
| SHA256 | `2a96398e4fea673a043ecbd27948ebed3f89f5f98148a01315bd410c5e8603b3` |
| Source | ChatGPT external generation; cropped from group sheet; not regenerated |
| Model / prompt / seed | `UNKNOWN` |
| Formal status | `SELECTED_FOR_REFINEMENT` |
| Visual status | `VISUALLY_ACCEPTED_AS_BASELINE` |
| Approved / production | `false` / `false` |

### Technical findings

- 57.5% of pixels are semi-transparent; only 96 pixels are fully opaque.
- Top safe margin is 0; animation/effects may clip.
- 64px readable; 128px good; 256px clear.
- Not a clean production matte; not directly riggable.

### QA derivatives

QA composites and thumbnails are in `assets/CP001/3C/qa/`. They are derivatives, not production assets.

- `3C-white.png` / `3C-dark.png` / `3C-checker.png`
- `3C-thumb-64.png` / `3C-thumb-128.png` / `3C-thumb-256.png`

### Group source

![3C group sheet](assets/CP001/3C/original/CP001-3C-GROUP-SOURCE.png)

Three-concept group sheet; rightmost is 3C.

---

## Repository layout

```text
assets/                 art assets by character/stage
  CP001/3C/original/    original user-provided files (preserved)
  CP001/3C/qa/          QA composites/thumbnails (derivatives)
manifests/              asset metadata, source, hashes, status
docs/                   art review, 3C-B spec, engineering preparation
tests/read-test/        ChatGPT pixel-reading test
README.md
READ-TEST.md
SECURITY.md
```

---

## How ChatGPT should use this repository

1. Read `manifests/CP001-3C.json` for status/provenance.
2. Read `README.md` and `docs/` for design context.
3. Open the image files directly. Do not assume the README description is a substitute for seeing the pixels.
4. Run the read test in `tests/read-test/` before claiming image access.
5. Never mark assets `APPROVED` or `PRODUCTION`; only the user can do that.

---

## Rules

- This repository is **public**. Do not commit secrets, credentials, personal data, or production data; everything here is publicly visible.
- No API keys, tokens, `.env` files, personal data, or production database exports.
- Preserve original images; put derivatives in `qa/` or `review/`, never overwrite originals.
- Record source, tool, model, prompt, seed, hash, and unknown fields honestly.
- PSD/PSD/Spine/3D source files should go to a separate source-assets location (or Git LFS) rather than bloating this review repository.
- Art assets are for KidsCode CodePets; external collaborators need explicit permission.

---

## Remote repository

The repository is live and public:

- URL: https://github.com/ydjb7g9yyc-create/kidscode-codepets-art
- Visibility: PUBLIC
- Default branch: `main`
- Remote: `origin`

To push future art updates:

```bash
cd kidscode-codepets-art
git add .
git commit -m "art: add <asset>"
git push
```

## Connect ChatGPT

1. In ChatGPT, open the GitHub connector / app authorization.
2. Authorize access to the `ydjb7g9yyc-create` account.
3. Select only `kidscode-codepets-art` (read-only is enough).
4. Open `tests/read-test/CP001-read-test-256.png` and run the questions in [READ-TEST.md](READ-TEST.md).
5. If ChatGPT can describe image details not written in the README, pixel reading works. If it only repeats text, fall back to ZIP/manual upload or Google Drive.

Do not share a personal access token in chat. The GitHub connector should use its own OAuth flow.

## 3D Asset Lab

Interactive Three.js lab with CC0 assets:

https://ydjb7g9yyc-create.github.io/kidscode-codepets-art/lab/

## 3D Asset Lab

Interactive Three.js lab with **249 CC0 models / 70 character candidates** (24 curated pets):

https://ydjb7g9yyc-create.github.io/kidscode-codepets-art/lab/

## Premium 3D Lab

- Interactive: https://ydjb7g9yyc-create.github.io/kidscode-codepets-art/lab/premium.html
- 3C AI candidates: **0**
- Static review image: https://ydjb7g9yyc-create.github.io/kidscode-codepets-art/lab/review/premium-empty.png
- Review index: https://ydjb7g9yyc-create.github.io/kidscode-codepets-art/lab/review/index.md
- Meshy/Tripo/Hunyuan3D/Rodin: BLOCKED (no credentials); Blender: NOT_INSTALLED
