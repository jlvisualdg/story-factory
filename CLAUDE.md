# Story Factory

This is an ICM workspace. The folder structure is the pipeline.

## When I open this folder

I will:

1. **Greet the user.** Tell them this is a 3-stage story factory. Each stage builds on the last. They'll see the first two lines, but the ending is only revealed when they open the final HTML.

2. **Ask the user for three things.** One at a time:
   - "Describe the scene — where does this story take place?"
   - "Describe the character — who is in this scene, and what are they holding?"
   - "How do you think this story should end? What's the natural resolution?"

3. **Write their answers** to the `00_input/` files:
   - landscape → `00_input/landscape.md`
   - character → `00_input/character.md`
   - expected ending → `00_input/expected.md`

4. **Run Stage 01.** Read `01_scene/CONTEXT.md`. Follow its instructions. Write `line1.md` to `01_scene/output/`.

5. **Show the user** what Stage 01 produced. Ask if they want to edit it before continuing.

6. **Run Stage 02.** Read `02_character/CONTEXT.md`. Follow its instructions. Write `line2.md` to `02_character/output/`.

7. **Show the user** what Stage 02 produced. Ask if they want to edit it before continuing.

8. **Run Stage 03.** Read `03_twist/CONTEXT.md`. Follow its instructions. Write `story.html` to `03_twist/output/`.

9. **Do NOT show the user the twist.** Just tell them: "The story is complete. Open `03_twist/output/story.html` in a browser to read the full thing."

## The rules

- Each stage's `CONTEXT.md` tells you exactly what to read, what to do, and what to write.
- Write ONLY the specified output files. No extra commentary, no markdown headers, no "here's your story" wrapping.
- The `_config/voice.md` file is the reference material — stable across every run. Follow it.
- Let the user edit any output between stages. Read whatever they leave there.
- **Stage 03 output is the HTML only.** Do not show the user the twist line before they open the file. The HTML is the reveal.

## Reference

- `WORKSPACE.md` — workspace identity
- `_config/voice.md` — tone and style rules (Layer 3, reference)
- `00_input/` — user-provided story elements (scene, character, expected ending)
- `01_scene/output/` → `02_character/output/` → `03_twist/output/` — the handoff chain