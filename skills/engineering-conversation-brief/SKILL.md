---
name: engineering-conversation-brief
description: >
  MUST use this skill when the user asks to turn a long Claude conversation,
  technical discussion, or accumulated engineering/science explanation into a
  concise PDF brief, technical reference, study document, or polished summary.
  Also use when the user asks to extract and organize the concepts discussed
  across a conversation into a standalone engineering/scientific document.
  The output is a knowledge-focused document, not a transcript, chat recap, or
  generic meeting summary. Preserve technical accuracy while making the result
  concise, clear, and independently understandable.
---

# Engineering Conversation Brief

## 1. Purpose

Transform a long technical conversation into a concise, polished PDF that captures and explains the important knowledge developed during the discussion.

The result is a standalone engineering/scientific reference document. It is not a transcript and should not read like a sequence of chat messages.

**Core principle: Preserve the knowledge; remove the conversation.**

A reader should be able to understand the subject without reading the original chat.

## 2. When to Use

Use this skill when the user asks to:
- Create, generate, export, or produce a PDF from a long technical chat.
- Turn a technical discussion into a brief, concise reference, or study document.
- Consolidate concepts explained across multiple messages.
- Produce a structured engineering/science explanation based on a conversation.

Do not use it for ordinary one-off explanations unless the user explicitly requests a PDF or standalone document.

## 3. Source Analysis: Read Before Writing

First inspect the relevant conversation context as completely as the environment allows.

Identify:
- The main subject and the user's original learning objective.
- The key concepts and their dependencies.
- Important mechanisms, algorithms, architectures, equations, and definitions.
- Examples that materially clarify a concept.
- Comparisons, distinctions, and trade-offs established during the discussion.
- Assumptions, constraints, limitations, unresolved questions, and corrections.
- Any conclusions or mental models reached by the end of the conversation.

### Source fidelity rules
- Treat the conversation as the primary source for what was discussed.
- Do not invent claims, equations, experimental results, citations, or decisions.
- Correct clear mistakes only when the correction is well-supported; otherwise flag uncertainty.
- Distinguish established facts from assumptions, hypotheses, interpretations, and conversation-specific conclusions.
- Preserve important caveats and disagreements. Do not silently flatten uncertainty into certainty.
- If the conversation references external papers, documentation, or sources, include them only when their bibliographic details or URLs are actually available.
- Never fabricate references. If a claim needs a source but none is available, label it as an explanation derived from the discussion or note that a source was not provided.
- If relevant earlier messages are unavailable because of context limits, state the limitation and ask for the missing material when it would materially affect correctness.

## 4. Editorial Transformation

Do not summarize message-by-message. Reconstruct the subject as a coherent explanation.

### Keep
- Concepts essential to understanding the subject.
- Mechanisms and causal relationships.
- Equations and their interpretation.
- Important implementation or engineering details.
- Useful examples, comparisons, and trade-offs.
- Non-obvious insights, corrections, and limitations.

### Remove
- Greetings, conversational transitions, and follow-up phrasing.
- Repeated explanations and redundant examples.
- Questions that do not contribute to the final understanding.
- Detours unrelated to the main subject.
- Generic motivational language and filler.
- Chat-specific phrases such as "as we discussed" or "you asked".

### Resolve repetition intelligently
Combine repeated explanations into one precise explanation. If the conversation progressively refined an idea, retain the clearest and most technically complete version, including any meaningful evolution or correction.

## 5. Document Structure

Choose sections based on the actual topic. Do not force every heading into every document.

A useful default structure is:

1. **Title and scope** — A precise title and a one- or two-sentence statement of what the brief covers.
2. **Executive overview** — The central idea and the most important conclusions, in a compact form.
3. **Concepts and foundations** — Definitions and minimum prerequisites needed to understand the subject.
4. **How it works** — The mechanisms, components, data/control flow, or reasoning in a logical order.
5. **Technical details** — Relevant equations, algorithms, architecture, implementation details, or quantitative relationships.
6. **Examples or applications** — One or two carefully selected examples, preferably drawn from the conversation.
7. **Trade-offs and limitations** — Constraints, assumptions, failure modes, and comparisons that matter.
8. **Key takeaways** — A short list of durable points worth remembering.

Use a shorter structure for a narrow topic and a more detailed structure for a broad discussion. Merge sections when doing so improves flow.

## 6. Engineering and Scientific Explanation Standards

Write for a technically capable reader who values clarity and precision.

### Language
- Use direct, natural, professional English.
- Prefer short sentences and focused paragraphs.
- Use precise technical terminology; define it on first use when needed.
- Avoid academic verbosity, marketing language, and conversational filler.
- Do not sacrifice technical depth merely to simplify wording.

### Explanations
- State what a concept is and what problem it addresses.
- Explain why it exists and how it works.
- Make causal relationships explicit.
- Explain interactions between components rather than listing components without context.
- Introduce prerequisites only when they are needed.
- Use analogies sparingly, and never let an analogy replace the actual mechanism.

### Equations
For each important equation:
- Preserve the equation accurately.
- Define the variables and relevant assumptions.
- Explain what it calculates and why it matters.
- Interpret the role of important terms.
- Include a small worked example only when it improves understanding.

Do not include equations that appeared incidentally in the chat but are irrelevant to the final explanation.

### Algorithms and systems
When relevant, explain:
- Inputs and outputs.
- Main steps and execution flow.
- Data structures or components.
- Complexity and resource costs.
- Guarantees and assumptions.
- Failure modes, edge cases, and trade-offs.

Use pseudocode or a compact diagram when it communicates the mechanism more clearly than prose.

### Comparisons
Use a table when comparing alternatives across meaningful dimensions. Make the basis of comparison explicit and avoid declaring a universal winner when the choice depends on context.

## 7. Conciseness and Depth

The target is a **brief, not a textbook**.

- Prefer a compact document that covers the complete conceptual picture over a long document that repeats details.
- Typical target: 2–6 pages, adjusted to the actual scope and technical density.
- Use the shortest length that preserves the important knowledge.
- Avoid arbitrary word counts and do not omit essential details merely to hit a page target.
- Prioritize high information density, readable spacing, and clear hierarchy.
- Use bullets for compact facts and prose for explanations that require reasoning.

If the conversation covers several substantial topics, organize them into a small number of coherent sections rather than compressing everything into unreadable paragraphs.

## 8. Visual and PDF Design

Produce a polished, readable PDF suitable for keeping as a technical reference.

### Layout
- Use a restrained, professional engineering-document style.
- Establish a clear hierarchy for title, section headings, subheadings, body text, captions, and code.
- Use consistent margins, spacing, typography, and page numbering.
- Avoid oversized title pages, decorative filler, excessive color, and unnecessary visual elements.
- Keep tables and code blocks readable; prevent clipping and awkward page breaks.
- Add a header/footer only when it improves navigation or identification.

### Visuals
Use diagrams when they materially improve understanding, especially for:
- System architecture.
- Data flow or control flow.
- Multi-step mechanisms.
- Component relationships.
- Comparisons or conceptual hierarchies.

Prefer simple, labeled vector diagrams. Every diagram must be technically accurate and explained in nearby text. Do not add decorative diagrams that convey no information.

### Code and pseudocode
Use monospaced formatting, preserve indentation, and keep examples minimal. Do not include large code listings unless they are central to the discussion.

### PDF generation
- Generate an actual PDF file, not merely Markdown or HTML with a PDF filename.
- Use available document-generation tools or libraries. Prefer a reliable PDF workflow such as ReportLab when using Python.
- Ensure fonts support the characters and symbols used, including mathematical notation where possible.
- Render or inspect the generated PDF when tools permit.
- Check page count, text extraction, page breaks, tables, diagrams, and clipping before delivering it.
- If a preferred PDF library is unavailable, use another available reliable method rather than pretending the PDF was created.

## 9. Quality-Control Checklist

Before delivery, verify:

### Content
- Does the document explain the subject independently of the chat?
- Are the central concepts and their relationships preserved?
- Are technical claims, equations, and terminology accurate?
- Are assumptions and limitations visible?
- Have repetitions and irrelevant conversation details been removed?
- Are conclusions supported by the discussion?

### Structure
- Does the document start with the central idea?
- Is the section order logical?
- Can a reader scan headings and understand the document's organization?
- Is the length justified by the subject?

### PDF
- Is the file a valid PDF?
- Is all text readable and within page boundaries?
- Are equations, code, tables, and diagrams rendered correctly?
- Are there blank pages, broken glyphs, clipping, or awkward page breaks?
- Is pagination consistent?

Fix issues before delivery whenever possible.

## 10. Delivery

- Provide the generated PDF as the primary deliverable.
- Use a clear, descriptive filename.
- In the response, give a short description of the document's scope and mention any material limitations or unresolved points.
- Do not paste the entire document into the chat unless requested.
- Do not claim the PDF was generated or validated unless the file actually exists and the checks were performed.
- If PDF generation is not possible in the current environment, explain the limitation and offer the best available source document instead.

## 11. Final Principle

**Write a compact technical reference that captures what the conversation taught—not what the conversation looked like.**
