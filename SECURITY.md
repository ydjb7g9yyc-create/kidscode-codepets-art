# Security & Access

- Repository visibility: **private**.
- Contents: art assets, manifests, design/review documents only.
- No API keys, tokens, `.env` files, passwords, production database exports, or personal data.
- Original images are preserved; QA derivatives are separate.
- Do not make the repository public without the owner's decision.
- External collaborators/ChatGPT should have read-only access unless the owner explicitly grants more.
- If a credential is accidentally committed, rotate it immediately and remove it from history; do not rely on deleting the file alone.

## Recommended access

- Owner: admin.
- ChatGPT connector: read-only.
- Art collaborators: read-only or branch-based PRs, never direct push to `main` unless agreed.

## File size

- Keep review images under ~5 MB each where possible.
- Do not use Git LFS for files ChatGPT must read directly; LFS pointers may not be readable as images.
- Store PSD/Spine/3D source files in a separate source-assets location or LFS, not in this review repository.
