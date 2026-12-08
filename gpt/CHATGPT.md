# Using this skill in ChatGPT (and any LLM)

This skill was born as a Claude skill. Nothing in it is Claude-only except the file layout — the method (intent routing, Director → Critic, formulas by length, identity locks, platform prompt dialects) works in ChatGPT exactly as well, if you set it up once. Three routes, from most to least integrated:

## Route 1: Custom GPT (best for repeat use)

1. In ChatGPT, go to **Explore GPTs → Create** (a paid plan is required to create one).
2. **Name:** `Desi Superhero Director`. **Description:** copy the `description:` line from `SKILL.md`.
3. **Instructions:** paste the full contents of `gpt/custom-gpt-instructions.md` (in this folder). It is a self-contained condensed version of the whole method, sized to fit the Custom GPT instructions box.
4. **Knowledge:** upload `SKILL.md` and every file in `references/` as knowledge files. The condensed instructions tell the GPT to consult them for detail (formulas, gag banks, Nepal/India setting banks, Veo and Seedance dialects).
5. **Conversation starters** (suggested): "Make me a 5-second desi superhero clip" · "Continue my series — here's my series bible" · "Convert this Seedance prompt to a Veo/Flow prompt" · "Build me a Nepali hero for a Pokhara episode".
6. Leave code interpreter / browsing as you prefer; the skill itself needs neither. Image generation is useful for character sheets if your plan includes it.

## Route 2: ChatGPT Projects (best for a series)

1. Create a **Project** named after your series (e.g. "Tempodai — Series").
2. **Project instructions:** paste `gpt/custom-gpt-instructions.md`, same as above.
3. **Project files:** upload `SKILL.md`, the `references/` files, **plus your series bible, character sheets and last episode's plan**. This is the route where "continue my series" works best, because the bible and sheets live in the project permanently.
4. Start each episode in a fresh chat inside the project: "Episode 4 — open on the last episode's final image."

## Route 3: Paste-the-prompt (any LLM, no setup)

Open `gpt/custom-gpt-instructions.md`, copy everything below its title line, and paste it as the **first message** (or the system prompt, if the tool offers one) in ChatGPT, Gemini, or any capable LLM. Then send your request as the next message. Without the uploaded reference files the model works from the condensed rules alone — plans stay correct, but the deep banks (all 17+10 gag types, full beat sheets, full setting banks) are summarised rather than complete. For a one-off clip this is plenty; for a series, use Route 1 or 2.

## What changes vs Claude — and what doesn't

| | Claude | ChatGPT |
|---|---|---|
| Skill loading | Automatic: Claude reads `SKILL.md` and pulls references as needed | You paste the condensed instructions once; knowledge files supply the detail |
| Director → Critic | Two real subagents in Claude Code; two passes on claude.ai | **Two separated passes in one chat:** the GPT must write the plan, then start a clearly separated Critic pass that attacks only the plan (not its own reasoning), then revise. The instructions enforce this — never accept a plan that skipped the Critic pass |
| File outputs | Saves plans and run sheets to disk | Ask it to output the plan/run sheet in the chat, or as a downloadable file via its file tools if enabled |
| Generation | Via connected MCP tools (Higgsfield etc.) where available | ChatGPT doesn't generate the videos itself: it outputs copy-paste prompts and run sheets for Seedance/Higgsfield/Runway or Gemini/Flow — same as Claude without an MCP |

Everything else — intent routing, the five (now seven) things that matter, formulas by length, identity locks, realism rules, Nepal and India region packs, safety and IP rules, output shapes — is identical, because it's the same documents.
