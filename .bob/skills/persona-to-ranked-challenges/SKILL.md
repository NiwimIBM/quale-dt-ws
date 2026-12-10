---
name: persona-to-ranked-challenges
description: Use when the user wants to analyze, evaluate, and rank persona pain points/challenges into a Top 3 list based on impact and AI suitability, and generate a ranked challenges document following the template.
---

# Persona to Ranked Challenges

Guide Bob through analyzing a persona's pain points and ranking the top 3 challenges using the standard project templates.

## Workflow

### 1. Identify and Read Input Files
- **Always ask the user which persona file to use as input** before reading anything, unless they already named a specific file in their request.
  - Use `glob` (e.g. `output/persona_*.md`) to find candidate persona documents and offer them as options via `ask_followup_question`.
  - Allow the user to provide a different path if the right file is not listed.
  - Do not auto-pick a persona file, even if only one candidate exists; confirm it with the user.
- Use `read_file` to read the persona's role, goals, and especially section `# 3. Smärtpunkter & Utmaningar (Challenges)`.
- Use `read_file` to inspect `templates/rank_challenges_template.md` to ensure correct output structure.

### 2. Evaluate and Analyze Pain Points
Analyze each challenge across two dimensions:
1. **Smärtnivå & Tidsförlust (Hög/Medel/Låg):** Impact and time spent for the role and organization.
2. **Feasibility (Hög/Medel/Låg):** How well the problem can be solved and examplified with a simple SPA built by Bob.

Formulate clear rationales for each challenge:
- Why it creates value or why it is critical.
- Concrete examples of how Bob/AI can contribute.
- Clear reasons for why lower-ranked challenges were discarded/deprioritized.

### 3. Present Proposed Ranking & Ask for Feedback (Mandatory Review Gate)
- Present the proposed Top 3 ranking, evaluation criteria, rationales, and discarded challenges clearly to the user in the conversation.
- **Always ask for feedback at least once before creating the output file.** Use `ask_followup_question` (or ask clearly in the chat) to confirm whether the user agrees with the ranking or wants adjustments, additions, or different priorities.
- Incorporate any feedback, adjustments, or approval provided by the user before proceeding to file generation.

### 4. Generate Ranked Challenges Document
Once the user has reviewed and approved or provided final feedback:
- Use `write_file` to save the completed document to `output/rank_challenges.md` (or user-specified output path) matching `templates/rank_challenges_template.md`.
- Populate metadata header (Grupp, Persona, Fokusroll, Datum).
- Populate Section 1 summary table with Top 3 ranking markers (🥇, 🥈, 🥉).
- Populate Section 2 with in-depth analysis and concrete Bob capabilities for each Top 3 item.
- Populate Section 3 with discarded challenges and clear justifications.

### 5. Confirm to User
- Provide a concise summary of the ranking results and point the user to the generated output file link.
