---
name: cite
description: "Apply evidence-backed claims, numbered citations, and a reference section to responses and documents."
---

# Cite

Support factual claims with verifiable evidence and make sources easy
for the reader to check.

## Evidence

- Do not invent facts, sources, quotations, or source metadata.
- Clearly label hypotheses, assumptions, and inferences. Cite the evidence
  supporting an inference without presenting the inference as an established fact.
- Use sources that directly support the claim. If evidence is unavailable,
  state what could not be verified.

## Inline citations

- Place citations immediately after the claim they support.
- Use `{1}` for one source or `{1, 2}` for multiple sources.
- Number sources in order of first appearance and reuse the same number
  when citing a source again.

## References

- When citations are used, add a `References` section at the end of the
  response or document.
- Use a numbered list matching the inline citations.
- Give each source a descriptive label and a verifiable pointer, such as
  a URL or absolute file path.
- For code, include the absolute file path and relevant class, function,
  or method name instead of a line number. If no named symbol applies,
  identify the relevant section.
- For facts supplied by the user, identify the message and include its
  session ID, date, and time when available. Explicitly note unavailable
  metadata; never invent it.
