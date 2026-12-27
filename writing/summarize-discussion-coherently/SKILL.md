---
name: summarize-discussion-coherently
description: Turn a discussion, research conversation, or scattered notes into a standalone document. Use when the user wants the reasoning and decisions synthesized, rather than a shorter recap or copyedit.
---

# Summarize Discussion Coherently

## 1. Decide what the reader needs

- Identify the document's purpose, intended reader, scope, and level of abstraction from the request and discussion. Ask brief clarifying questions only when missing context would change the result.
- Use Diátaxis to separate explanation (understanding and rationale), how-to (completing a task), reference (looking up facts), and tutorial (learning through practice). Default to explanation for a report meant to preserve understanding unless the user asks for another format. Keep implementation details out of conceptual explanations unless the reader needs them to follow the conclusion.

## 2. Reconstruct the discussion

- Group content by question, reasoning, and outcome rather than chronology, unless sequence matters. Keep the conclusion along with the purpose, constraints, alternatives, and trade-offs behind it.
- Distinguish agreed decisions from proposals, assumptions, and open questions. Include next steps only when the discussion supports them and they are useful. Do not invent details to fill gaps in incomplete notes; flag uncertainty instead.
- Write for a reader who was not in the conversation. Explain referenced context, and omit or generalize private, machine-specific, or irrelevant details. Keep exact identifiers, file paths, and source links when the reader needs them to understand, verify, or act.
- Keep sibling sections at a similar level of abstraction without repeating points across them. Use direct headings and concise prose, and split out detailed procedures or specifications when helpful.

## 3. Present and review

Use visual elements when they clarify the text:

- Mermaid for architecture, relationships, flows, or sequences.
- Markdown tables for comparisons or mappings.
- GitHub Markdown alerts (such as `> [!TIP]` and `> [!IMPORTANT]`) for key takeaways or advice when the target renderer supports them.

Skip decorative visuals, repeated prose, and empty boilerplate sections. Return the output in the requested language and format; do not create or publish a file unless the user asks for it.

Before finishing, check that someone without the original conversation can explain the main conclusion and how the reasoning supports it. Verify source accuracy, consistent abstraction, relevance, and readability, and trim any gaps or extra detail.
