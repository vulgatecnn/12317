## 2026-05-13 - [Documentation-Based Performance Optimization]
**Learning:** In repositories where source code is unavailable, performance leverage is found in "Information Retrieval Efficiency" (navigation scannability) and "Application Startup Speed" (mitigating antivirus-induced latency via folder exclusion guidance).
**Action:** When source code is absent, prioritize optimizing the user's path to the binary and its successful execution through clear, standardized documentation and technical workarounds.

## 2026-05-13 - [Strict Persona Adherence]
**Learning:** PRs must focus strictly on performance-justified changes. Broad documentation overhauls that include non-performance elements (like expanded disclaimers) are seen as "over-reaching" and can block a PR.
**Action:** Limit documentation changes in "Bolt" PRs to those that directly improve scannability (ToC) or application performance (AV exclusion tips), while keeping unrelated sections minimal or original.

## 2026-05-13 - [GitHub Markdown Slug Generation]
**Learning:** GitHub's markdown engine generates header IDs by stripping or prefixing emojis (e.g., `## 📥 下载使用` becomes `#下载使用`). Anchors in a Table of Contents must account for this behavior to ensure functional navigation.
**Action:** When implementing a ToC for headers with emojis, use the stripped text as the slug (e.g., `[📥 下载使用](#下载使用)`).
