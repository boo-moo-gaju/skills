---
name: summarize-discussion-coherently
description: Turn a discussion, research conversation, or scattered notes into a coherent standalone document for later reading. Use when the user wants the reasoning or decisions synthesized, not merely a shorter recap or a copyedit of existing prose.
---

# Summarize Discussion Coherently

## 1. Decide what the reader needs

- Identify the document's purpose, intended reader, scope, and level of abstraction from the request and discussion. Ask briefly only if missing information materially changes the result.
- Use Diátaxis to separate explanation (understanding and rationale), how-to (completing a task), reference (looking up facts), and tutorial (learning through practice). For a report meant to preserve understanding, prefer explanation unless the user needs a different outcome. Keep implementation details out of conceptual explanations unless necessary to understand the conclusion.
- Choose a logical throughline, such as PREP, SCQA, a decision memo, or an issue-structured summary. Do not force a template or name the framework in the output unless requested.

## 2. Reconstruct the discussion

- Organize by question, reasoning, and outcome rather than chronology, except where sequence matters. Preserve the conclusion and the relevant purpose, constraints, alternatives, and trade-offs that explain it.
- Distinguish agreed decisions from proposals, assumptions, and unresolved questions. Include next steps only when supported and useful. Do not invent details or fill gaps in partial source material; identify material uncertainty.
- Write for someone who has not read the conversation. Explain necessary references; omit or generalize private, machine-specific, or irrelevant details. Retain exact identifiers, paths, and source links when needed for understanding, verification, or action.
- Keep sibling sections at a comparable level of abstraction, and avoid repeating content across sections. Use direct headings and concise prose; separate detailed procedures or specifications when useful.

## 3. Present and review

Use visual structure actively when it helps the reader:

- Mermaid for architecture, relationships, flows, or sequences.
- Markdown tables for meaningful comparisons or mappings.
- GitHub Markdown alerts, such as `> [!TIP]` and `> [!IMPORTANT]`, for useful advice or consequential facts when the renderer supports them.

Avoid decorative visuals, duplicated prose, and empty required sections. Return the document in the requested language and format; generating or publishing a file is not implied by a summary request.

Before finishing, check that a reader without the conversation can explain the main conclusion and why it follows. Verify fidelity to the source, consistent abstraction, relevance, and visual clarity. Revise any gaps or unnecessary detail.
