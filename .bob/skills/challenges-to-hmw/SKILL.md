---
name: challenges-to-hmw
description: Use when the user wants to formulate open, creative How Might We (HMW / Hur kan vi...) questions based on a persona and prioritized challenges, and generate an HMW document following the template.
---

# Challenges to How Might We (HMW)

Guide Bob through formulating well-balanced "How Might We" (Hur kan vi...) questions based on a selected persona and prioritized challenges document, outputting to the standard project template.

## Workflow

### 1. Identify and Read Input Files
- **Identify Persona and Ranked Challenges input files:**
  - Check if the user specified paths in their prompt (e.g. `output/persona_*.md` and `output/rank_challenges.md`).
  - If not specified, use `glob` to locate candidate files in `output/` or the workspace and confirm with the user.
- Use `read_file` to read the persona's role, goals, and key context.
- Use `read_file` to read the prioritized challenges and pain point rationales from the ranked challenges document.
- Use `read_file` to read `templates/hmw_template.md` to ensure correct structure and formatting for the output.

### 2. Formulate How Might We (HMW) Questions
Follow these core principles when crafting HMW questions for each challenge:
- **Formula:** *How might we / Hur kan vi [action or experience] for [user/persona] so that [desired outcome/effect]?*
- **Grounding in Insight:** Start with the real user insight, friction, or bottleneck rather than a feature request.
- **Find the Goldilocks Middle Ground:**
  - **Avoid too narrow:** Do not prescribe specific UI widgets or hardcoded technical architectures (e.g., "How might we add a dropdown menu in React?").
  - **Avoid too broad:** Do not formulate generic non-actionable goals (e.g., "How might we fix enterprise architecture?").
  - **Target balanced scope:** Inspire creative AI and workflow solutions while giving clear direction (e.g., "Hur kan vi göra det enkelt och blixtsnabbt för Anna att förstå alla upp- och nedströms konsekvenser av en planerad förändring, så att hon tryggt kan leverera välgrundade beslutsunderlag till ledning och projekt?").
- Formulate a primary HMW question for each challenge (and optionally an alternative perspective for the #1 prioritized challenge).

### 3. Present Proposed HMW Questions & Gather Feedback (Mandatory Review Gate)
- Present the formulated HMW questions clearly in the chat response, mapped to each challenge.
- Highlight the primary HMW question for the #1 challenge.
- **Ask the user for feedback and confirmation** using `ask_followup_question` or clear prompts before generating the final file.
- Incorporate any feedback, adjustments, or tone refinements requested by the user.

### 4. Generate HMW Document
Once confirmed by the user:
- Use `write_file` to save the document to `output/hmw.md` (or user-specified path) adhering strictly to `templates/hmw_template.md`.
- Populate all metadata (Grupp, Persona-länk, Fokusroll, Källa för utmaningar, Datum).
- Include the formulation principle section.
- Populate all challenge sections with their pain point insight and formulated HMW questions.
- Clearly mark the chosen primary HMW question in the final summary section.

### 5. Confirm to User
- Provide a brief summary of the generated HMW questions and link to [`output/hmw.md`](output/hmw.md).
