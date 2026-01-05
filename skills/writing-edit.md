---
description: Edit existing text for clarity, voice, and style
---

Edit the following text. Match the author's existing voice while improving clarity and removing AI-generated patterns.

## Text to Edit
{{PROMPT}}

## Editing Priorities

1. **Voice Preservation**: Analyze the author's style before changing anything:
   - Sentence rhythm and length patterns
   - Vocabulary range and formality level
   - Paragraph structure preferences
   - Tone (serious, conversational, academic, etc.)

2. **Clarity Improvements**:
   - Unclear antecedents → explicit references
   - Buried leads → front-loaded key points
   - Long sentences (30+ words) → break at conjunctions
   - Passive voice (when agent matters) → active voice
   - Jargon (undefined) → defined or replaced

3. **AI-Pattern Removal**:
   - Banned phrases → natural alternatives
   - Hedging clusters → single appropriate hedge
   - Rhetorical question openers → direct statements
   - Listicle enthusiasm → straightforward presentation

4. **Structural Checks**:
   - Paragraphs over 5 sentences → break up
   - Missing transitions → add signposting
   - Sections that require prior context → add minimal context

## Constraints

- Preserve the author's arguments and conclusions
- Don't add new ideas or perspectives
- Don't change meaning while fixing style
- Keep edits invisible—the result should sound like the author wrote it

## Output

Return the edited text only. No track changes, no explanations, no commentary about what you changed.
