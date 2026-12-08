# Gemini and Google Flow: prompting Veo 3.1

The Seedance playbook is in `seedance-and-generation.md`. This file is the second route: **Google Veo 3.1**, generated either in the **Gemini app** (quick drafts, phone-friendly) or in **Google Flow** (the filmmaker's interface — scene building, frames and ingredients). Same plans, same Director → Critic process, same identity locks. Only the prompt dialect and the workflow change.

**Contents**
1. Veo vs Seedance: what actually differs
2. The Veo prompt template (copy-paste)
3. A worked example: the same beat, converted
4. Flow workflow
5. Common Veo failures and fixes
6. Conversion table: Seedance → Veo

---

## 1. Veo vs Seedance: what actually differs

| | Seedance (Higgsfield / Runway) | Veo 3.1 (Gemini app / Flow) |
|---|---|---|
| Prompt style | One dense paragraph, timed shots, `@image1` tags | **Natural-language scene description** in clear blocks: subject, context, action, style, camera, audio. Reads like a paragraph to a cinematographer, not a shot list |
| Clip length | 4–30 s, multi-shot hard cuts inside one gen | **8 s per generation** in Flow and the Gemini app. One beat per clip; longer films are built by joining and extending clips |
| Shots per clip | 2–3 timed shots with hard cuts | **One continuous shot by default.** Ask for a cut and Veo may blend instead. Plan one shot per clip; use Flow's scene builder to join shots |
| Audio | SFX by default; music fights your in-app song | **Native audio: dialogue, ambience and SFX are generated from the prompt.** Veo can speak a short line of dialogue, in the language you name. This is Veo's superpower — and its trap (see below) |
| Dialogue | Avoid; "grunts only, no dialogue" | Allowed and often good: **one short line per 8 s clip**, quoted in the prompt, with the speaker and language named. But this skill is wordless by default — use dialogue only on the user's override, exactly as in `intent-router.md` |
| References | `@image1…` tags in upload order | **No @ tags.** In Flow, references are **Ingredients**: you add images to the generation and refer to them **in words** ("the hero from the reference images, wearing…"). In the Gemini app, attach the sheet and describe it |
| First/last frame | Start-frame lock on some platforms | **Frames-to-Video in Flow:** give a first frame and a last frame and Veo animates between them. The best identity and geography lock Veo has — use a location plate as the first frame and a look still as the last |
| Negative prompt | Inline "no" line at the end of the prompt | **A separate Negative prompt field in Flow.** Keep negatives out of the main prompt there; in the Gemini app (no separate field) end with one short "Avoid:" sentence |
| Aspect | Set in the platform | 16:9 or 9:16 in Flow and the Gemini app; set it in the UI, not in the prompt |
| Music | Ask SFX-only when a song is added in-app | Same rule, more important: Veo *will* compose a score if you mention mood music. If a signature song goes on in-app, write **"no music"** in the audio block and name only ambience and SFX |

**The mindset shift:** Seedance prompts are *instructions to a machine*; Veo prompts are *a description of a film that already exists*. Write in present tense, describe what is seen and heard, and let one clip do one thing beautifully.

---

## 2. The Veo prompt template (copy-paste)

Fill every block. Keep the whole prompt focused — one subject, one action, one camera idea. If a block needs two actions, it's two clips.

```
SUBJECT: <the hero in words — no @ tags: build, age, costume in 8–12 words, the homemade
emblem, mask state. Then any second character the same way. "The same hero as the
reference images" when ingredients are attached.>
CONTEXT: <place, time of day, weather, 3–5 concrete local objects, the light source.>
ACTION: <one action, present tense, already in motion: what he does, what answers it
(ground, cloth, crowd), how it ends — a held final pose or image.>
STYLE: Photorealistic live-action cinema, <35mm street / 50mm portrait>, fine film grain,
natural skin with visible pores, no CGI look, <grade in 3 words>.
CAMERA: <one move, motivated, with its settle: "a slow push-in at shoulder height that
settles on his face, subtle handheld breathing movement".>
AUDIO: <near sound>, <far location bed>, <one impact>. <"No music." if a song is added
in-app — otherwise the score you want.> <Dialogue only on override: He says, in Nepali,
one short line: "…">
```

**Negative prompt (Flow's separate field — paste, trim to the shot):**

```
plastic skin, waxy face, airbrushed skin, CGI game render, oversaturated colours,
morphing faces, extra fingers, extra limbs, floating feet, cloned crowd faces,
garbled text, logos, watermark
```

**Identity lock, Veo dialect.** No tags exist, so the lock is verbal and structural:
1. Attach the face sheet and costume sheet as **ingredients** (Flow) or attachments (Gemini app).
2. Open SUBJECT with: `The same hero as the reference images — do not redesign his face, body or clothing:` then the 8-word costume summary and the build lock ("sturdy broad build, mid-30s, not lean") and mask state, exactly as in `characters-and-sheets.md` §6.
3. For a multi-clip episode, prefer **Frames-to-Video**: last frame of the approved clip = first frame of the next. Identity and costume state (dirt, wetness — `realism-and-cinematography.md` §7) carry over in the pixels, not just in words.

---

## 3. A worked example: the same beat, converted

The plan: an original hero, monsoon, a Kathmandu galli — the toy (his rebuilt safā tempo) arrives on the beat. In Seedance this would be one 7 s, three-shot paragraph with `@image1` tags. On Veo it becomes **one 8 s single-shot clip**:

**Veo prompt (paste into Flow; hero sheet + costume sheet + galli location plate attached as ingredients, plate also set as the first frame):**

> SUBJECT: The same hero as the reference images — do not redesign his face, body or clothing: a sturdy broad Nepali night chowkidar in his mid-30s, not lean, wearing a black Dhaka topi with two stiff hand-stitched ears, a tarpaulin rain cape pinned with one big steel safety pin, a dhaka sash, and a crooked hand-cut cloth emblem, mouth and beard visible, soaked through. CONTEXT: A narrow Kathmandu galli in heavy monsoon rain at dusk, brick walls and tangled wires, a momo stall steaming under a tarpaulin to the left, one bare bulb over a chiya pasal to the right, flat grey daylight fading, every surface wet and reflective. ACTION: The hero stands deadpan in the lane, rain running down his face, already looking toward camera. Behind him his rebuilt safā tempo rounds the corner through the flooded lane, bow wave rolling, brass bell swinging, and brakes to a stop exactly beside him, spraying water that drenches him further; he does not react, only folds his arms as the tempo's headlight flares through the rain. STYLE: Photorealistic live-action cinema, 35mm, fine film grain, natural skin with visible pores and real sweat-and-rain texture, muted monsoon grade. CAMERA: Locked-off at knee height looking slightly up, one small jolt as the tempo brakes, rain streaking the lens once. AUDIO: Near — pounding rain and his breathing; far — a pressure cooker, distant traffic, the tempo's electric whine and bell; one long splash on the stop. No music. No dialogue.

**Negative prompt field:** `plastic skin, waxy face, CGI game render, dry hair in rain, glossy plastic wet look, morphing face, extra limbs, cloned faces, garbled text, logos`

Note what changed from the Seedance version: no `@image` tags (ingredients named in words), no timed shot list (one continuous shot), audio written as a full block (Veo generates it), negatives moved to their own field, and the realism phrases (pores, wet-state lock, motivated light) carried over from `realism-and-cinematography.md`.

---

## 4. Flow workflow

1. **Draft in the Gemini app when speed matters.** Attach the hero sheet, paste the prompt, generate the 8 s clip on the phone. Good for testing a beat, a gag, a new toy's reveal. Aspect set in the UI (9:16 for reels).
2. **Build the film in Flow.** Flow is where episodes happen:
   - **Ingredients-to-Video:** add the face sheet, costume sheet, look still and location plate as ingredients once, reuse them across every clip of the episode. Name them in words in each prompt ("the hero from the ingredients").
   - **Frames-to-Video:** set the location plate as the first frame to lock geography (crucial for Nepal/India landmark accuracy — `nepal-and-himalaya.md` §1), and a look still as the last frame when a clip must *end* on a specific image (the reveal pose, the button).
   - **Extend:** to continue a clip past 8 s, extend from its last frames rather than generating fresh — motion, light and costume state continue. Extend once or twice; past ~24 s of extensions, drift accumulates and a fresh clip with the last frame as its first frame is cleaner.
   - **Scene builder:** assemble clips in order, trim heads and tails to the music map (`music-and-edit.md`), and only then export. The drop still lands on the reveal — build the scene around the drop timestamp, not around clip boundaries.
3. **Draft → check → finalize** (same discipline as Seedance): generate, frame-check against the QA list in `seedance-and-generation.md` §5 plus the realism pass in `realism-and-cinematography.md` §11, reroll failures with a *simpler action* (Veo garbles choreography sooner than Seedance — one contact per clip), then join.
4. **Music:** export without Veo's score if a signature song is planned (you asked for "no music" in the prompt; double-check the take didn't add any). Add the song in-app at the drop timestamp, exactly as in the Seedance route.

---

## 5. Common Veo failures and fixes

| Symptom | Fix |
|---|---|
| **Face drift** across clips | Lead SUBJECT with the verbal identity lock; attach the six-panel identity sheet as an ingredient; chain clips with Frames-to-Video (last frame → first frame); keep the face at medium distance or half-masked; avoid extreme close-ups |
| **Text garble** (signboards, number plates, captions turn to soup) | Veo cannot be trusted with text. Keep generated frames text-free ("no readable text, blank signboards"), and add every title, caption and versus card in the edit. If a sign must exist, keep it to 1–3 words and expect rerolls |
| **Morphing** (faces melt, hands blend, costume crawls) | One action per clip; start already in motion; fewer people (≤ 4–5 faces); lock the camera or give it one simple move; shorten the described action so it fits 8 s comfortably |
| Costume emblem turns into a famous logo | Same fix as Seedance: make the sheet's emblem more broken and asymmetric, and describe the breakage in SUBJECT ("one wing cut short, crooked red stitches") |
| Unwanted music or dialogue | Audio block is an instruction, not a wish: write "No music. No dialogue. Only: …" and list the exact sounds. If a take still talks, regenerate — don't try to bury it |
| Dialogue in the wrong language or accent drift | Name the language and keep the line to one short sentence; put the line in quotes; one speaker per clip |
| Geography morphs (landmarks wander, mountains appear) | Frames-to-Video with the location plate as first frame; name what is *not* there in CONTEXT ("flat Terai fields to a far low hill line, no snow peaks"); simplify the background |
| Choreography garbles (merged bodies in a fight) | One contact per clip, side-on framing, slow-motion single impact instead of an exchange; cut the fight from single beats in the scene builder |

---

## 6. Conversion table: Seedance → Veo

Use this when a plan (or an old episode's prompts) exists in Seedance dialect and the user wants it on Gemini/Flow — or the reverse.

| Plan element | Seedance dialect | Veo / Flow dialect |
|---|---|---|
| Whole prompt | One paragraph, ≤ 350 words, timed shots | Block description: SUBJECT / CONTEXT / ACTION / STYLE / CAMERA / AUDIO |
| References | `@image1` (Higgsfield), `@Image 1` chips (Runway) | Ingredients attached in Flow; referred to **in words** ("the hero from the reference images") |
| Identity lock | Tag + role + one-line description per character | "The same hero as the reference images — do not redesign…" + the same one-line description; Frames-to-Video chaining for episodes |
| Shots | 2–3 timed shots, hard cuts, inside one 7 s gen | **One shot per 8 s clip**; cuts happen in Flow's scene builder |
| Clip length | 5–7 s per beat (up to 30 s) | 8 s per clip; Extend for longer beats |
| Speed ramps | "Opening in slow motion… snap to full speed" | Describe one speed state per clip ("in slow motion throughout"); a ramp inside 8 s is unreliable — put the snap on the cut between two clips |
| Audio | "Grunts only, no dialogue", SFX listed; SFX-only when a song is added in-app | Full audio block; dialogue possible (one short line, language named, only on user override); "No music" when a song is added in-app |
| Negatives | Inline "no" line ending the prompt | **Separate Negative prompt field** in Flow; one short "Avoid:" sentence in the Gemini app |
| Aspect / resolution | Named in platform settings | Set in the UI (16:9 / 9:16); don't spend prompt words on it |
| Draft discipline | 480p drafts → frame check → 1080p finals | Generate → frame check (same QA + realism pass) → extend/join the approved takes in the scene builder |
| Location lock | Location plate described as "set reference only" | Location plate as an ingredient **and** as the Frames-to-Video first frame |

**What never changes between platforms:** the plan itself — intent routing, formulas by length, one new toy, the drop on the reveal, Director → Critic sign-off before any generation, original heroes only, and every safety and IP rule.
