---
description: Organize learning notes into source-linked knowledge without changing originals.
---

Follow `.github/copilot-instructions.md`.

Organize the inbox notes identified in the user's request. If no subset is
specified, consider all Markdown notes in `inbox/`.

1. Read the selected notes, `index.md`, and related existing curated pages.
   If the material exceeds the available context, state the limitation and
   process a clearly named subset; do not claim full coverage.
2. Identify durable explanations, terminology, workflows, decisions,
   contradictions, and open questions.
3. Update existing pages in `knowledge/` where appropriate. Create a new topic
   only when it adds useful information, not one page per inbox file or tag.
4. Link factual additions to their originating notes with relative Markdown
   links and headings where available. Keep inference explicitly labeled.
5. Preserve source-specific scope and uncertainty. Present conflicting accounts
   together with their sources; do not silently select one as truth.
6. Update `index.md` with concise links to useful topics.
7. Leave all original inbox files unchanged. Avoid unrelated edits and
   unnecessary rewrites of existing curated material.

Finish with a concise list of changed files, the inbox notes considered, and any
important unanswered questions. If no meaningful updates are needed, say so
without changing files. Do not commit, push, install tools, or add automation.
