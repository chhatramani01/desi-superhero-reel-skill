# Realism and cinematography: killing the "AI look"

The single biggest upgrade in v2. Audiences now spot AI video in two seconds, and what gives it away is almost never resolution — it's **skin with no pores, cloth that ignores gravity, light that comes from nowhere, and a camera that moves like a video game**. This file is the realism layer for every sheet, prompt and clip in this skill. Apply it on top of `shot-grammar.md` (which covers *what* shot) — this file covers *how real it feels*.

**Contents**
1. The realism stack (priority order)
2. Skin: the #1 tell
3. Physics, gravity and cloth
4. Lighting: every light has a source
5. Lens language and depth of field
6. The negative-prompt bank (the "AI plastic look")
7. Continuity locks: dirt, wear and wetness states
8. Environment realism: crowds, traffic, weather
9. Camera realism: motivated moves only
10. Sound realism
11. The realism pass (Critic add-on)

---

## 1. The realism stack

When a prompt is getting long, spend words in this order. Cut from the bottom, never from the top.

| Priority | Layer | Why |
|---|---|---|
| 1 | Skin texture | The eye goes to faces first; plastic skin kills everything else |
| 2 | Light source | Motivated light makes a cheap set look like a film set |
| 3 | Physics | One impossible movement (floating cloth, weightless landing) breaks the spell |
| 4 | Continuity state | Dirt/wetness that resets between shots reads as "different video" |
| 5 | Environment behaviour | A crowd that doesn't react, traffic that doesn't flow, exposes the stage |
| 6 | Camera behaviour | Impossible moves subconsciously read as CGI |
| 7 | Sound | Real ambience sells scale more cheaply than any visual |

**Master realism line** (paste near the top of every video prompt, after the look paragraph):

> Photorealistic live action, shot on a real camera in a real location: natural skin with visible pores and imperfections, physically accurate cloth and gravity, light only from sources visible in the scene, no beauty filter, no CGI look.

---

## 2. Skin: the #1 tell

AI skin fails in predictable ways: too smooth, too even, waxy under the eyes, sweat that looks like glitter, beards that look painted on. Fix it in the **sheet prompt first** (a plastic sheet produces plastic clips), then reinforce one short phrase per clip.

**Rules**
- **Pores and texture, always.** Every face sheet and every close-up prompt carries a texture phrase.
- **Asymmetry is real.** Real faces are uneven: one eyelid heavier, a crooked smile line, a mole, an old scar, uneven stubble. Give every original character **one small asymmetry** and lock it in the identity line — it also fights face drift, because the model has something specific to hold.
- **Sweat behaves like sweat.** It beads on the forehead and upper lip, runs in one track, darkens cloth at the collar and underarms. In heat or after a fight, the hero is *supposed* to be sweaty — a dry hero in a May afternoon chase is the fake-looking one.
- **Dust and grime sit on skin.** In a village, market or monsoon scene: dust on the forearms and feet, mud specks on the calves, turmeric or flour on a cook's hands. Clean skin in a dirty place is a render.
- **Skin reacts.** A slap or impact leaves a brief red flush, not a wound. Effort reddens the face. Fear pales it slightly. Keep it subtle and bloodless (safety rules still apply).
- **Age honestly.** Elders get wrinkles, sun spots and thin skin; labourers get sun-darkened forearms and pale covered skin. Never let the model "beautify" — say so in words.
- **Wet skin ≠ shiny plastic.** Wet skin has droplets and darkened hair, not a glossy highlight everywhere. (See §7 wetness states.)

**Ready-to-paste phrases**
- Sheet: `photorealistic skin with visible pores, fine facial hair, natural asymmetry, one small mole on the left cheek, no beauty filter, no airbrushing, do not beautify, slim or age the face`
- Close-up: `skin glistening with real sweat, beads on the forehead, dust on the forearms, uneven stubble`
- Elder: `deeply wrinkled sun-worn skin, age spots, thin grey hair, realistic hands with prominent veins`
- After effort: `face flushed and breathing hard, sweat-darkened collar, hair stuck to the forehead`

---

## 3. Physics, gravity and cloth

Video models cheat physics by default. You have to ask for weight.

**Rules**
- **Everything lands.** A jump, a fall, a thrown object: it comes down, it has weight, the ground answers (dust burst, mud splash, a knee bend to absorb it). Superhero landings still obey this — the ground cracks or the dust blooms; the hero's knees bend. A landing with no ground reaction is the most common "game cutscene" tell.
- **Cloth has weight and lag.** A cape, dupatta, gamchha or lungi follows the body a half-beat late, settles when he stops, and hangs limp when wet. Cloth that moves *with* the body like a solid shell is CGI. Say what the cloth does in each shot: billows, snaps, clings, drips.
- **Hair moves last and least.** Short hair barely moves; long hair and beards swing with delay and clump when wet or sweaty.
- **Objects have momentum.** A thrown kadhai spins and keeps spinning; a water tanker sways after it brakes; a hanging sign keeps swinging after the hero passes. One line — "the sign keeps swinging" — sells a whole street.
- **Bodies are heavy.** A big villain sits down and the charpai creaks and sags. Two people grappling shift each other's weight; feet slide in mud. Ask for the *consequence*, not just the action.
- **Water is honest.** Rain streaks run down faces and cloth, puddles ripple and reflect, splashes go up *and out*, wet ground is darker and reflective. Dry hair in heavy rain is an instant fail — reroll, don't excuse it.
- **Dust and smoke drift, they don't billow in loops.** Dust hangs in backlight, settles slowly, and a passing vehicle leaves a trailing cloud that thins — never a repeating smoke cycle.

**Ready-to-paste phrases**
- `he lands heavily, knees bending, dust bursting outward from his feet`
- `the wet gamchha cape clings to his back, dripping, no longer billowing`
- `cloth moves with realistic weight and a half-beat of lag`
- `the thrown kadhai spins through the air and clatters, still spinning, across the concrete`
- `rain runs down his face in tracks; his hair is soaked flat`

---

## 4. Lighting: every light has a source

Unmotivated light is the second-biggest tell. In a real location, light comes from something you can point at. Name it, and let it behave.

**Rules**
- **Name the source in every shot:** low sun, a tube light, a bare bulb on a wire, a shop's fluorescent strip, headlights, a phone torch, diyo flames at Tihar, the blue flicker of a TV through a window. If the prompt can't name it, the model will invent studio light.
- **One dominant source per shot.** Mixed sources are fine (warm bulb + cool dusk) if both are named and placed. Three unnamed sources = render.
- **Light falls off.** A bulb lights the hero and the wall behind him goes dark. Ask for falloff and shadows — flat, shadowless brightness is the AI look.
- **Golden hour is a direction, not a filter.** Low sun from one side, long shadows, dust glowing in the backlight, faces half-lit. If the sun is behind the hero, his face is in shadow unless a bounce (a white wall, a pale road) is named.
- **Night is mostly dark.** A night galli has pools of light and black between them. Resist "bright night": keep most of the frame dark, expose for the bulb or the headlight beam, let faces fall into partial shadow.
- **Weather changes light.** Monsoon daylight is flat, grey and directionless — no golden rim light in a downpour. Post-rain light is clean and reflective. Fog eats contrast with distance.
- **Practical flicker is allowed, once:** a dying tube light, a voltage dip when the fridge kicks in (a very desi detail), diyo flames moving in wind. Don't stack flickers.

**Ready-to-paste phrases**
- `lit only by a single bare bulb on a wire overhead, hard shadows, the lane falling to black beyond it`
- `low sun from camera-left, long shadows, dust glowing in the backlight, faces half in shadow`
- `flat grey monsoon daylight, no direct sun, wet surfaces reflecting the sky`
- `headlights cut through dust haze, everything outside the beams is dark`

---

## 5. Lens language and depth of field

The original skill already shoots on "anamorphic lenses". Go further: pick a lens per shot and keep depth of field honest.

**Rules**
- **Two working lenses cover 90% of shots:**
  - **35mm** — streets, chases, fights, groups. Some environment, mild distortion at the edges, faces stay honest at arm's length.
  - **50mm** — portraits, reactions, reveals, ECU inserts. Compression, calmer backgrounds, the "film" look.
  Wider than 35mm only for a deliberate effect (a tiny hero under a huge sky). Longer than 85mm only for a compressed crowd or heat-haze shot.
- **Anamorphic behaviour, named once per prompt:** horizontal lens flare only from a real bright source in frame (headlight, bulb, low sun), slight oval bokeh, edges a touch softer than the centre. Never ask for flare with no source — that's the render look.
- **Depth of field discipline:**
  - The subject of the shot is sharp. Full stop.
  - Background blur follows distance: a crowd 10 m behind a 50mm portrait is soft; the same crowd in a 35mm street wide is mostly readable. **Everything-blurred backgrounds in wide shots are the AI portrait-mode tell.**
  - Never blur the thing the gag lives on. If the joke is the bystander's face, he's in focus.
  - Rack focus is one move, used once, between two named subjects — not a default.
- **Film texture:** fine grain, slightly lifted blacks in daylight, highlights that roll off (a blown white sky at noon is honest; a perfectly gradient sky is not). Ask for grain in the look line, not per shot.
- **Aspect discipline:** letterbox and lens choice must agree across an episode. Don't mix a 21:9 anamorphic epic shot into a 9:16 reel episode without a reason.

**Ready-to-paste phrases**
- Look line: `shot on 35mm, fine film grain, soft highlight roll-off, anamorphic lenses with flare only from real light sources in frame`
- Portrait: `50mm portrait framing, the hero sharp, the market behind him softly out of focus but still readable`
- Wide: `deep focus street wide, faces in the crowd still readable, no artificial background blur`

---

## 6. The negative-prompt bank (the "AI plastic look")

End every prompt with the standard "no" line from `seedance-and-generation.md`, and add the realism negatives that fit the shot. On platforms with a separate negative field (Google Flow — see `gemini-and-flow.md`), put these there instead of inline.

**Core bank (pick 4–8 per prompt, don't dump all of them):**

```
no plastic skin, no waxy face, no airbrushed skin, no beauty filter,
no CGI game render, no video-game cutscene look, no 3D render,
no oversaturated colours, no HDR glow, no perfect symmetry,
no flawless teeth, no doll eyes, no floating feet, no sliding feet,
no morphing, no melting cloth, no extra fingers, no text, no logos
```

**Shot-specific additions**
- Rain/wet scene: `no dry hair in rain, no glossy plastic wet look`
- Night scene: `no bright studio night lighting, no evenly lit faces`
- Crowd scene: `no cloned faces, no identical crowd members, no frozen bystanders`
- Fight: `no weightless bodies, no floating jumps, no impact without ground reaction`
- Close-up: `no smoothed skin, no porcelain skin, no symmetrical face`

**A warning:** negative lists have diminishing returns. Past ~10 items the model starts ignoring the whole line. The positive phrases in §§2–5 do more work than any negative — describe the real thing, then ban the fake one.

---

## 7. Continuity locks: dirt, wear and wetness states

Face drift gets all the attention, but **state drift** is what makes a multi-clip episode feel stitched together. Lock each character's physical state per clip, in the identity line, and only let it move in one direction: cleaner → dirtier, drier → wetter, never back.

**The three state scales**

| State | Levels (use these words) |
|---|---|
| **Dirt** | clean → dusty → mud-specked → mud-caked |
| **Wetness** | dry → damp patches → soaked → dripping |
| **Damage/wear** | intact → scuffed → torn (name where: "cape torn at the left hem") |

**Rules**
- **Write the state into every clip's identity lock:** `…mouth and beard visible; costume state: dusty, mud-specked calves, cape damp at the hem (continuing from the previous clip)`.
- **States only escalate inside an episode** unless a scene change explains a reset (he goes home, time passes, rain stops *and* a later time of day is established). The Critic flags any unexplained reset.
- **Wear is part of the costume sheet.** Generate the sheet with the costume already lived-in (faded dye, a patched knee, frayed hem) so "clean costume" never exists. A brand-new-looking homemade costume is itself a realism fail — nobody's jugaad suit is factory-fresh.
- **Props keep their state too:** the toy vehicle keeps its mud from the chase; the villain's talc puff from gag 9 leaves his collar white for the rest of the fight.
- **Weather state is a location lock:** if it starts raining in clip 3, the ground in clip 4 is wet even if the rain has stopped, and it stays wet.

**Ready-to-paste phrase**
- `continuity: same dirt and wetness state as the previous clip — mud-specked, cape soaked and dripping, no reset`

---

## 8. Environment realism: crowds, traffic, weather

- **Crowds behave, they don't pose.** People in the background are *doing* something — buying, waiting, arguing, filming on phones — and they react to the hero a half-second *after* he passes, not in choreographed unison. One or two named background actions per shot ("a woman pulls her child back by the shoulder", "the momo seller keeps steaming, glancing up") beat "a busy crowd" every time. Never let two background faces be identical.
- **Traffic has logic.** Vehicles queue, honk, and inch; a tempo waits for passengers; nobody drives through a crowd; a blocked lane backs up behind the blockage. Parked vehicles stay parked in the same place across shots of the same scene (part of the location plate lock in `characters-and-sheets.md`).
- **Animals are unimpressed.** The buffalo, the street dog, the goat carry on being animals. Their indifference is both the joke and the realism — an animal that "acts" breaks both.
- **Weather is consistent across the episode's timeline.** Same sky, same wetness, same wind direction in the flags, banners and drying clothes. Wind moves everything in one direction at one strength.
- **Sound of the place matches the picture** (see §10): a location that looks like a bazaar must not sound like a studio.

**Ready-to-paste phrases**
- `background crowd busy with their own errands, reacting late and unevenly, no two faces alike, nobody looking at the camera`
- `traffic queued and honking behind the blocked lane, a tempo waiting with its door open`
- `same overcast sky and wet ground as the previous scene, flags and banners blowing from the left`

---

## 9. Camera realism: motivated moves only

A real camera is carried, mounted or tracked by a human with a body and a budget. If a move couldn't be done by a small film crew in that galli, it reads as CGI.

**Rules**
- **Every move has a motivation:** the camera pushes in because the moment tightens, pans because the hero moves, cranes because the reveal is big. A move that exists "because epic" is the tell.
- **Handheld means micro, not earthquake.** Real handheld: a slow drift, tiny breathing corrections, a small overshoot when it stops. Ask for `subtle handheld, gentle breathing movement, no shake` — and never for fight scenes at full speed, where the model turns shake into soup. For impacts, a *locked* camera with one small jolt on the hit reads far more real.
- **Speed limits:** a tracking shot moves at the speed of the thing it tracks. A drone-style rise in a village lane needs a reason (and a height limit — rooftops, not satellites). No flying through walls, keyholes or crowds.
- **One move per shot** (existing rule) — and the move must *end*. A camera still drifting when the shot cuts feels like a render; ask for the settle: `push-in that settles on his face`.
- **Zooms are rare in real cinema here:** prefer a dolly/push. A crash zoom is a deliberate comedy/thriller choice — once per film, on purpose (the original worked example uses one correctly).
- **The camera never passes through anything.** Not a person, not a gate, not rain "into" a face. If the framing needs to change that much, it's two shots.

**Ready-to-paste phrases**
- `slow motivated push-in that settles, subtle handheld breathing movement`
- `locked-off camera, one small jolt as the impact lands`
- `tracking at walking pace beside him, camera at shoulder height, never rising above the rooftops`

---

## 10. Sound realism

The original skill is music-first (`music-and-edit.md`) and wordless by default. This section is about the *bed* under the music — the layer that makes a place real.

- **Every location has a bed:** bazaar (vendors, a distant loudspeaker, bicycle bells), galli (pressure cookers, a TV through a window, children), Terai highway (trucks, crows, wind in sugarcane), Kathmandu rooftop (pigeons, a water pump, distant traffic and temple bells). Name 2–3 bed sounds in the audio line.
- **Distance is real:** far sounds are quieter and duller; a honk across the chowk is not as loud as the hero's breath. Ask for one near sound and let the rest sit back.
- **Impacts sound like their materials:** mud is a wet thud, not a cinematic boom; a kadhai rings; a body in mud does not explode. Reserve the bass hit for the one reveal per clip.
- **Silence is a sound:** the 0.3–1 s dip before the drop works because the bed *stops* — a pressure cooker cut off, the crowd holding. Write the dip as "all ambience cuts" so the generator (or the edit) actually removes the bed.
- **On Veo/Flow, audio is native** — write dialogue and ambience as instructions, not hopes (see `gemini-and-flow.md`). On Seedance, keep the existing rule: if a song is added in-app, ask for SFX only, no generated music.

**Ready-to-paste audio lines**
- `Audio: near — his breathing and cloth; far — bazaar bed, bicycle bells, a distant loudspeaker; one wet mud thud on the landing; no music, no dialogue`
- `Audio: all ambience cuts to silence for half a second before the reveal, then the crowd gasps unevenly`

---

## 11. The realism pass (Critic add-on)

Add these to the Critic checklist in `director-critic.md` for every plan:

- [ ] Every face has a texture phrase (pores/sweat/dust) in its sheet and in any close-up prompt
- [ ] Every shot names its light source; night shots are mostly dark; no golden light in a downpour
- [ ] Lens named per shot (35mm workhorse / 50mm portrait); background blur matches distance; the gag's subject is in focus
- [ ] Every landing, throw and impact has a ground/body reaction; cloth behaviour is written for capes, dupattas, gamchhas
- [ ] Dirt/wetness/damage state is written per clip and only escalates; weather state carries across clips
- [ ] Crowd has named background actions and late, uneven reactions; traffic follows its own logic
- [ ] Every camera move is motivated, physically possible for a small crew, and settles; handheld is micro only
- [ ] The negative line includes the plastic-look bank (4–8 items, shot-specific)
- [ ] The audio line names a location bed with near/far distance, and the dip actually cuts it

**If a generated clip fails realism:** don't reroll blind. Name the failed layer (skin / light / physics / state / crowd / camera), add that layer's phrase from this file, simplify the action, and reroll once — the same rule as `seedance-and-generation.md` §6, one level deeper.
