# Palette UX Journal

## 2025-05-14 - Documentation UX Enhancement
**Learning:** In documentation-heavy repositories where the README acts as the primary interface, applying GitHub-native alert blocks ([!IMPORTANT], [!WARNING], etc.) and a Table of Contents significantly improves "Information Retrieval Efficiency" and user scannability.
**Action:** Use alert blocks for critical paths (downloads, warnings) and provide ToC for longer documents.

## 2025-05-14 - GFM Header Slugging with Emojis
**Learning:** GitHub Flavored Markdown (GFM) strips emojis and certain punctuation when generating header slugs. For a header like `## 📥 下载使用`, the correct slug is `#下载使用`, not `#-下载使用`.
**Action:** When creating a Table of Contents for headers with emojis, ensure the slug correctly reflects GFM's stripping behavior to avoid broken links.
