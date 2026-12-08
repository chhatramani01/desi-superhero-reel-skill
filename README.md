# Desi Superhero Director: a cinematic AI-video skill for Nepal + India

![Desi Superhero Director — a hero over Kathmandu at golden hour](assets/showcase/thumbnail.jpg)

Turn a one-line idea into a **cinematic, wordless desi superhero film**: a Nepalese or Indian village or small-town hero shot like a Hollywood blockbuster, with deadpan desi humour. It works at any length, from a 5-second clip to a 3-minute episode, with AI video models like **Seedance 2.5** on Higgsfield or Runway — or **Veo 3.1** in the Gemini app and Google Flow. And it runs on **Claude, ChatGPT and Gemini** alike (see `PLATFORMS.md`).

## Showcase: what comes out of it

| Kathmandu — the hero lands in Durbar Square rain | Mumbai — a heroine over the local train at dusk |
|---|---|
| ![Concept: a Nepali hero landing in a monsoon-soaked Kathmandu square](assets/showcase/concept-kathmandu.jpg) | ![Concept: an Indian superheroine soaring above a Mumbai local train](assets/showcase/concept-mumbai.jpg) |

Same method, two home grounds: archetype substitution, one new toy per episode, the reveal on the music drop — and a realism layer (real skin, motivated light, honest physics) so the frames read as film stills, not renders.

## What's new in v2

- **Realism upgrade** — `references/realism-and-cinematography.md`: photoreal skin (pores, sweat, dust, asymmetry), motivated lighting, lens and depth-of-field discipline, real physics and cloth, dirt/wetness continuity locks, crowd and traffic behaviour, motivated camera moves, and a negative-prompt bank that kills the "AI plastic look".
- **Nepal region pack** — `references/nepal-and-himalaya.md`: Nepali hero archetypes and trades, dhaka/topi/khukuri-as-emblem costume rules, Kathmandu gallis and Durbar Squares, Pokhara, the Terai and hill towns (with geographically accurate mountain rules), Dashain/Tihar/Indra Jatra set pieces, lok geet and sarangi/madal music, Nepal-local stakes and gags, and Nepali / Nepal Bhasa / Maithili / Tharu language options. India coverage in `story-and-series.md` is unchanged — one region per film, done right, never mixed.
- **Gemini / Flow prompt pack** — `references/gemini-and-flow.md`: how Veo 3.1 prompting differs from Seedance, a copy-paste Veo template, a worked Seedance→Veo conversion, the Flow workflow (Ingredients, Frames-to-Video, Extend, scene builder), and fixes for face drift, text garble and morphing.
- **ChatGPT port** — `gpt/CHATGPT.md` + `gpt/custom-gpt-instructions.md`: run the identical method as a Custom GPT, in a ChatGPT Project, or by pasting the condensed instructions as a system prompt into any LLM. Director → Critic becomes two separated passes — same argument, same sign-off.

## What it does
1. **Understands what you want.** A "5 sec clip" means one wow beat; an "episode" means a full story. It asks at most 5 quick questions, each with a default.
2. **Builds your cast:** an original hero with a homemade, logo-free costume, plus villains, sidekicks and props, with ready character-sheet prompts.
3. **Director + Critic** plan every scene and argue until they agree — on any platform. No video is generated before that.
4. **Writes the prompts in the right dialect:** timed Seedance paragraphs with the right reference syntax per platform, or Veo block prompts for Gemini/Flow.
5. **Saves credits:** cheap drafts first, frame-checked for realism, then only the good scenes are finalized.
6. **Music-first edit plan:** the big reveal lands on your song's drop, plus a cover and a caption.

## Install

**Claude**
- **Claude Code:** copy this folder to `~/.claude/skills/desi-superhero-director/`.
- **Claude.ai:** zip this folder, then go to Settings → Capabilities → Skills → Upload skill.

**ChatGPT**
- **Custom GPT:** create a GPT, paste `gpt/custom-gpt-instructions.md` into its Instructions, and upload `SKILL.md` + `references/` as Knowledge. Step-by-step: `gpt/CHATGPT.md`.
- **Projects:** one project per series — same instructions, plus your series bible and sheets as project files.

**Gemini**
- Create a **Gem**, paste `gpt/custom-gpt-instructions.md` as its instructions, and upload `SKILL.md` + the key references as knowledge. Plan with the Gem, then generate in the Gemini app or Google Flow using `references/gemini-and-flow.md`.

**Any other LLM:** paste `gpt/custom-gpt-instructions.md` as the system prompt and ask. Full mapping in `PLATFORMS.md`.

Then just ask: *"Mujhe ek 5 sec ka desi superhero clip chahiye"*, *"Make episode 2 of my desi hero, a fight at the sabzi mandi"*, or *"Make me a Nepali hero — a tempo driver in Kathmandu, monsoon episode."*

## Files
| Path | What |
|---|---|
| `SKILL.md` | The workflow the assistant follows |
| `PLATFORMS.md` | How to install and use the skill on Claude, ChatGPT, Gemini and other LLMs |
| `gpt/` | The ChatGPT port: setup guide + self-contained condensed instructions |
| `references/` | The intent router, formulas by length, story and series (India), **Nepal and the Himalaya**, shot grammar, **realism and cinematography**, music and edit, characters and sheets, Director/Critic, Seedance and generation, **Gemini and Flow**, look and packaging |
| `assets/showcase/` | The thumbnail and concept stills at the top of this README |
| `scripts/` | `frame_sheet.sh` (QA contact sheet), `join_clips.sh` (join clips at −14 LUFS) |
| `evals/` | Test prompts used to check the skill |

Made by **@neuraltech.ai**. This is an **enhanced fork** of the original skill — v2 adds the realism layer, the Nepal region pack, the Gemini/Flow prompt pack and the ChatGPT port, and keeps the original method and credit intact. Builds original heroes only; no official superhero names or logos.
