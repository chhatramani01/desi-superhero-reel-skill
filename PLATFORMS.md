# Platforms: where this skill runs

The method is the same everywhere. Only the packaging changes.

| Platform | How to install | How to use | Notes |
|---|---|---|---|
| **Claude** (Claude Code) | Copy this folder to `~/.claude/skills/desi-superhero-director/` | Just ask — Claude loads `SKILL.md` automatically and pulls files from `references/` as needed | Full experience: Director and Critic run as two real subagents |
| **Claude** (claude.ai) | Zip this folder → Settings → Capabilities → Skills → Upload skill | Ask in any chat; the skill triggers on desi-superhero requests | Director/Critic run as two separated passes in one response |
| **ChatGPT** (Custom GPT) | Create a GPT, paste `gpt/custom-gpt-instructions.md` into Instructions, upload `SKILL.md` + `references/*` as Knowledge — full walkthrough in `gpt/CHATGPT.md` | Chat with the GPT; it runs the same workflow and outputs plans + copy-paste prompts | Director/Critic = two separated passes in the chat; no subagents needed |
| **ChatGPT** (Projects) | Create a Project, paste the same instructions as project instructions, add the skill files **plus your series bible and sheets** as project files | One project per series; start each episode in a fresh chat inside it | Best route for "continue my series" on ChatGPT |
| **Gemini** (Gem) | Create a Gem, paste `gpt/custom-gpt-instructions.md` as the Gem's instructions, upload `SKILL.md` + key references (formulas, story, nepal, gemini-and-flow) as Gem knowledge files | Ask the Gem to plan; generate the clips in the Gemini app or Google Flow using `references/gemini-and-flow.md` | The natural home of the Veo route: plan in the Gem, shoot in Flow |
| **Google Flow / Gemini app** (generation only) | No install — this is a *target*, not a host | Paste the Veo prompts the skill writes (block format, Ingredients, Frames-to-Video) per `references/gemini-and-flow.md` | 8 s clips, native audio, negatives in Flow's separate field |
| **Any other LLM** | Paste `gpt/custom-gpt-instructions.md` as the system prompt / first message | Then send your request as the next message | Works from the condensed rules alone; upload the reference files too if the tool supports attachments, for the full banks and beat sheets |

**Rule of thumb:** plan wherever you chat (Claude, ChatGPT, a Gem, any LLM) — the Director → Critic process and output shapes are identical. Shoot wherever your credits are: Seedance on Higgsfield/Runway (`references/seedance-and-generation.md`) or Veo 3.1 on Gemini/Flow (`references/gemini-and-flow.md`). A plan written for one platform converts to the other with the table in `gemini-and-flow.md` §6.
