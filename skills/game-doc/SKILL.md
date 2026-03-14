---
name: game-doc
description: Generate a simple game design document. Asks the user a series of questions and fills out a structured template.
argument-hint: "[output-filename]"
disable-model-invocation: true
allowed-tools: Read, Write, Edit, Glob
---

# Game Design Document Generator

Create a game design document for a solo game jam by interviewing the user and filling out the template.

## Process

1. **Read the template** at [template.md](template.md) to understand the document structure.

2. **Ask questions one group at a time.** Do not dump all questions at once. Ask in this order:

   **Round 1 — Concept**
   - What is the game jam theme?
   - What genre is it? (e.g., platformer, RPG, puzzle, roguelike)
   - What three words should guide the design of this game as the mantra?
   - Describe the core concept in 1-2 sentences.
   - What is the game's title (working title is fine)?

   **Round 2 — Gameplay**
   - What are the 2-4 core mechanics? (brief description of each)
   - What does a typical play session look like?
   - How does the player win or progress?
   - How does the player interact with the game?

   **Round 3 — Content & World**
   - Describe the setting/world/story.
   - What are the main characters or entities?
   - What key levels, areas, or stages exist?

   **Round 4 — Art & Music**
   - What art style are you going for?
   - What music and audio style are you going for?

   **Round 5 — Scope**
   - Any key milestones or deadlines?
   - What tools are you going to use to build this?
   - Any known technical constraints or requirements?

3. **After all rounds**, fill out the template with the user's answers. Expand terse answers into clear, readable prose where appropriate, but stay faithful to what the user said.

4. **Write the completed document** to the filename provided in `$ARGUMENTS`. If no filename was given, use `game-design-doc.md` in the current working directory.

5. **Show the user a brief summary** of what was created and where the file was saved.

## Guidelines

- Keep questions conversational and concise.
- If the user says "skip" or "not sure" for any question, mark that section as "TBD" in the document.
- If the user volunteers extra information, incorporate it into the appropriate section.
- Do not invent details the user did not provide.
