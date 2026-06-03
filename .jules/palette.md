## 2026-06-01 - GitHub Anchor Generation for Emoji Headers
**Learning:** GitHub's internal anchor generation for headers with emojis (e.g., `## 📥 下载使用`) includes a leading hyphen in the slug if there is a space after the emoji (resulting in `#-下载使用`). While removing the space simplifies the slug, it reduces Markdown readability and may be rejected by reviewers.
**Action:** Prefer standard Markdown header spacing (one space after `#`) for readability and use the matching GitHub anchor slug (including the leading hyphen) in the Table of Contents.
