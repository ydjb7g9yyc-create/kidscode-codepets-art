# KidsCode CodePets Art Assets

Private art-asset repository for KidsCode CodePets. This repository is intentionally separate from the product codebase so large images, review boards, and art manifests do not pollute the application repository.

- Status: **private, art-only**
- Current character: CP001 小码 Codey
- Current direction: 3C
- 3C-A visual status: `VISUALLY_ACCEPTED_AS_BASELINE`
- 3C-A engineering status: **not accepted** (alpha/safe-margin/three-view/A-pose pending)
- 3C-B image: **not yet produced** (expected from ChatGPT; Agent imports and checks)
- No API keys, tokens, accounts, or production data are stored here.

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

- This repository is **private**. Do not make it public without the owner's decision.
- No API keys, tokens, `.env` files, personal data, or production database exports.
- Preserve original images; put derivatives in `qa/` or `review/`, never overwrite originals.
- Record source, tool, model, prompt, seed, hash, and unknown fields honestly.
- PSD/PSD/Spine/3D source files should go to a separate source-assets location (or Git LFS) rather than bloating this review repository.
- Art assets are for KidsCode CodePets; external collaborators need explicit permission.

---

## Push to a private GitHub repository

This local folder is ready to become `kidscode-codepets-art` (or another private repo name).

The machine currently has no GitHub CLI, no GitHub SSH key, and no GitHub remote. Choose one:

### Option A: GitHub web + HTTPS

1. Create a **private** repository on GitHub, e.g. `kidscode-codepets-art`.
2. In this folder:

```bash
git remote add origin https://github.com/<your-account>/kidscode-codepets-art.git
git branch -M main
git push -u origin main
```

GitHub will prompt for credentials/token. Do not paste a token into chat.

### Option B: Install GitHub CLI and log in

Install `gh` using your preferred method, run `gh auth login`, then:

```bash
gh repo create kidscode-codepets-art --private --source=. --remote=origin --push
```

---

## Read test

See [READ-TEST.md](READ-TEST.md). The test verifies whether ChatGPT's GitHub connector can actually read pixels, not just filenames and text.
