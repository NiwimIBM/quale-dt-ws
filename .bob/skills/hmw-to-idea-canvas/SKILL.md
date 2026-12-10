---
name: hmw-to-idea-canvas
description: Use when the user wants to brainstorm, broaden, and challenge solution concepts based on their How Might We (HMW) questions, select a winning idea, and generate an Idea Canvas document (output/idea_canvas.md).
---

# HMW to Idea Canvas (Ideation & Konceptutveckling)

Guide Bob through acting as an innovation sparring partner: broadening the team's ideas with creative concepts (1 per HMW / distinct perspectives), helping the team select their winning idea, and documenting it in `output/idea_canvas.md`.

## Workflow

### 1. Identify and Read Input Files
- Look for `output/hmw.md` (and optionally `output/rank_challenges.md` and persona document) to understand the persona, prioritized challenges, and formulated HMW questions.
- Use `read_file` on `templates/idea_canvas.md` to ensure correct formatting for the final output.

### 2. Sparring & Idébreddning (Human-First Ideation)
- Acknowledge the team's internal brainstorming in the room.
- Generate **3 focused and distinct solution concepts** (1 per Top 3 HMW question from `output/hmw.md`):
  - **Koncept 1 (för HMW #1):** Praktisk accelerator med direkt tidsbesparing.
  - **Koncept 2 (för HMW #2):** Intelligent agent eller automationsflöde som minskar friktion.
  - **Koncept 3 (för HMW #3):** Modigt eller nyskapande koncept ("wild idea") som tänjer på gränserna.
- For each concept, provide:
  1. **Idénamn:** Short, memorable product/agent name.
  2. **Kärnlösning:** 2-3 sentences explaining how it works and what Bob/AI does.
  3. **Värde:** Concrete benefit for the persona.

### 3. Review Gate & Idea Selection (Mandatory)
- Present the 3 ideas in the chat.
- Ask the team:
  - *Vilken idé (er egen från rummet, en av Bobs 3 idéer, eller en kombination) väljer ni att bygga prototyp på under eftermiddagen?*
  - *Vad vill ni döpa er lösning till?*
  - *Vilken specifik kärnfunktion ska vi visa i webbprototypen under er 3-minuters demo?*

### 4. Generate Idea Canvas Document
Once the team has confirmed their choice:
- Use `write_file` to save the structured canvas to `output/idea_canvas.md` adhering strictly to `templates/idea_canvas.md`.
- Populate all 6 sections:
  1. **Challenge:** The core problem being solved.
  2. **Target User:** Primary persona.
  3. **How Might We:** The selected HMW question.
  4. **Solution:** How the solution works and Bob's specific role in the flow.
  5. **Value:** Quantifiable/qualitative value for the user/organization.
  6. **Bring it to Life:** The exact scope and flow to demonstrate in `prototype/index.html`.

### 5. Confirm to User
- Link to [`output/idea_canvas.md`](output/idea_canvas.md).
- Prompt the team to proceed to building the web prototype with `canvas-to-web-prototype`.
