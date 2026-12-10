---
name: canvas-to-web-prototype
description: Use when the user wants to generate an interactive, single-file HTML/Tailwind web prototype based on an approved Idea Canvas (output/idea_canvas.md).
---

# Canvas to Web Prototype

Guide Bob through reading an Idea Canvas and building a complete, clickable, and visually polished single-file web prototype in `prototype/index.html`.

## Workflow

### 1. Identify and Read Input Files
- Look for `output/idea_canvas.md` (or ask the user if stored elsewhere).
- Use `read_file` to understand:
  - **Challenge & Target User:** Context for realistic wording and tone.
  - **Solution:** The overall concept and Bob's role.
  - **Bring it to Life (Section 6):** The specific core interaction and flow to demonstrate.

### 2. Design the Prototype Architecture
Plan a clean 3-step demonstrator in a single file (`prototype/index.html`):
1. **Step 1: Input / Context Screen**  
   User enters, uploads, or selects a realistic scenario (e.g., API spec, architecture diagram, project requirements, logs).
2. **Step 2: AI Processing & Intelligence (Bob in Action)**  
   Visual loading/reasoning state showing what Bob analyzes, validates, or optimizes in real-time.
3. **Step 3: Output & Interactive Results**  
   Rich interactive results view (e.g., generated code, architecture breakdown, decision matrix, recommendations, export options).

### 3. Technical Standards for the Prototype
- **Single File:** Everything in `prototype/index.html` (HTML + CSS + vanilla JavaScript).
- **Styling:** Modern, clean design using Tailwind CSS via CDN (`https://cdn.tailwindcss.com`).
- **Icons:** Lucide icons via CDN (`https://unpkg.com/lucide@latest`).
- **Data:** Pre-populate with realistic, high-quality mock data tailored to the persona so it feels 100% production-like on first click.
- **Interactivity:** Real tab switches, modal popups, toggle states, and working demo buttons so the group can click through the story during their live presentation.
- **No Complex Dependencies:** Zero npm/build steps required. The user opens the file directly in Chrome/Safari.

### 4. Build and Save Prototype
- Use `write_file` to write the complete implementation to `prototype/index.html`.

### 5. Confirm to User
- Provide clear instructions on how to test the prototype:
  - *"Öppna filen `prototype/index.html` direkt i webbläsaren (dubbelklicka i Finder eller kör i browsern)."*
- Offer to make visual tweaks, add animations, or adjust mock data to prepare for the live demo.
