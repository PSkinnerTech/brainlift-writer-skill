# BrainLift Template Reference

Use this reference when a task requires a full BrainLift structure, a section-by-section rewrite, or a completeness audit.

## Canonical Structure

```markdown
# BrainLift: [Topic]

## Owners

- [Owner name]

## Purpose

[One concise North Star statement.]

### In Scope

- [Relevant topic, domain, decision, source type, or learning goal]

### Out of Scope

- [Explicit exclusion that prevents drift]

## DOK 4: Spiky Points of View

- **[SPOV title or assertion]:** [Strong, defensible stance.]
  - **Elaboration:** [Evidence-backed reasoning, implications, tradeoffs, and connections to DOK 3 insights.]

## Experts

- **[Expert name]**
  - **Who:** [Role, affiliation, or credibility marker.]
  - **Focus:** [What they are known for.]
  - **Why Follow:** [How their work advances this BrainLift.]
  - **Where:** [Links or channels.]

## DOK 3: Insights

- **[Insight title]:** [Original conclusion, connection, tension, or pattern.]

## DOK 2: Knowledge Tree

- **[Category]**
  - **[Subcategory]**
    - **Source:** [Source title]
      - **DOK 1 - Facts:**
        - [Raw objective fact]
      - **DOK 2 - Summary:**
        - [Synthesis in the author's words]
      - **Link to source:** [URL]
```

## Section Standards

### Owners

List the people responsible for maintaining the BrainLift. Keep this short. Use real names, team names, or handles depending on the user's context.

### Purpose

Write the purpose as the BrainLift's North Star. It should define what the author is trying to understand, decide, argue, teach, or repeatedly pass to AI.

Good purpose statements:

- Name a specific domain or question.
- Imply what belongs and what does not.
- Make research decisions easier.
- Avoid generic "learn about X" wording.

### Scope

Use `In Scope` for material that directly supports the purpose. Use `Out of Scope` for tempting but distracting areas.

Strong scope boundaries often mention:

- Included domains and excluded domains
- Time horizons
- Audiences
- Types of sources
- Decisions the BrainLift should or should not support
- Work the AI should not perform on the author's behalf

### DOK 2: Knowledge Tree

The knowledge tree is the structured base of the BrainLift. Organize from broad ideas to specific sources.

Each source entry should separate:

- DOK 1 facts: raw, objective claims from the source
- DOK 2 summary: the author's synthesized understanding of those facts
- Source link: enough provenance for later verification

Do not turn the knowledge tree into a flat bibliography. The hierarchy should reveal the author's mental model of the domain.

### DOK 3: Insights

Insights are original conclusions created after processing the knowledge tree. They should not merely restate source summaries.

Good insights often:

- Connect two sources that do not normally sit together
- Identify a hidden constraint or tradeoff
- Surface a mechanism behind an observed pattern
- Reframe a familiar problem
- Point toward a future SPOV

### DOK 4: Spiky Points Of View

A spiky point of view is a strong, reasoned stance that is debatable and useful. It should be difficult for a generic AI model to produce without the author's specific research and judgment.

Each SPOV should:

- Make a clear assertion
- Depend on multiple DOK 3 insights
- Explain why the stance matters
- Name practical implications
- Acknowledge meaningful tradeoffs or counterpressure

Weak SPOVs are broad, bland, or purely predictive. Strong SPOVs change how someone should think or act.

### Experts

Experts keep the BrainLift alive. Include sources the author should continue watching, not just people already cited.

Use the `Who`, `Focus`, `Why Follow`, and `Where` pattern so a future AI model can understand why each expert belongs.

## Revision Checklist

- Purpose is specific enough to filter material.
- Scope boundaries prevent obvious drift.
- Knowledge tree is hierarchical, not a pile of notes.
- Facts and summaries are separated.
- Insights add original synthesis.
- SPOVs are strong, defensible, and tied to insights.
- Experts are relevant and include where to follow them.
- Uncertainty is marked instead of hidden.
- The final document can be pasted into any AI conversation as context.
