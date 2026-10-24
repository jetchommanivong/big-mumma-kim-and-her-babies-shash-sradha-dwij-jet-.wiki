# Research Findings

## Interviews

### 1. Photographers love candid photos

> _P10:_ "I **actually hate telling people to pose**. The moment you **tell someone to pose, they just stop looking natural**."

> _P10:_ "Did they ask me if they could take a photo of me? Then I might start nitpicking it. But if it's **in the moment, I don't mind**."

> _P8:_ "**I prefer it when they don't notice**. That's why I love using a long lens."

### 2. Memorable photos are in social context

> _P1_, on the last photo taken: "We usually take a selfie at some point… It's a bit of a **milestone** to reach a certain point."
> _(In reference to them going on runs with their partner every week.)_

> _P2_, on the last photo taken: "I don't usually tend to have my own photos taken… the situations I've been in are mostly more **group-based settings**."

> _P10_, on the last photo taken — at **Coachella**: "We were all taking photographs of each other."

### 3. Unflattering photos are fun (in the right context)

> _P10_, on one of their favourite photos to share: "It's just me trying my best to get home… **my face looks super plastered**, I'm holding a pizza in my hand, I'm confused. But I think that **story tells a lot**."

> _P5_, on a friend practising **flash portraits** at dinner: "You see some weird photos, also some pretty photos… it was quite fun."

[View Thematic Analysis Here](https://github.com/jetchommanivong/big-mumma-kim-and-her-babies-shash-sradha-dwij-jet-/blob/main/01-research/synthesis/thematic-analysis/thematic-analysis-board.pdf)

---

## Secondary Research

### 1. Taking photos makes an experience better

Across 9 studies, photographing an experience increased enjoyment. **But the benefit vanished as soon as photographing got in the way** _(Diehl et al., 2016)_.

People doing an activity took half as many photos as people watching one, and said it pulled them out of it _(Diehl et al., 2016)_.

### 2. People don't mind photos being taken if consent is implied or informed beforehand

People will accept being recorded for a clear purpose but want to be told and asked **before anything is shared** _(Nguyen et al., 2009)_.

Acceptance depended on the setting and the stated reason, **not on the technology** itself _(Nguyen et al., 2009)_.

---

## Idea Validation

Insights from our participant chat about our idea.

### 1. Most people reject unflattering photos taken

P1, P3, P4, P5 and P7 all explicitly said they would not want an unflattering photo taken while playing — **_even though several of those same people found unflattering photos from other contexts_** (parties, cake-smashing, walking the dog) funny or memorable.

### 2. But consent flips the answer for several participants

P2, P6 and P8 all said they'd be fine with photos taken while playing, as they knew they were being photographed. The problem isn't gameplay itself; it's being caught off guard. The concept of a laser-tag-triggered camera actually works: participants will know the vest triggers a camera when hit, so there's consent beforehand.

### 3. The single biggest variable across every participant: where does the photo go afterwards?

P9 and P10 were the most explicit — the difference between a photo being fine or not fine was about who gets to see it and whether it's shared publicly. **_They specifically said they'd only be comfortable if unflattering photos of them were accessible only to them._** This is probably the single most important design constraint to come out of this whole research round.

### 4. Certain photo types are near-universally bad, regardless of context

Eating/chewing, mid-word, and "confused/disgusted" candid expressions came up repeatedly as the worst offenders (P2, P3, P7, and P9–10's "clipped" mentions). These are mouth-related, off-guard, unposed moments — not the "laughing with friends" candids.

---

## Paper Prototype - User Testing
<img width="439" height="564" alt="Screenshot 2026-09-22 at 11 40 01 am" src="https://github.com/user-attachments/assets/64eb45d4-cb71-4dc6-97f8-a83ab7e2d156" />
<img width="392" height="358" alt="Screenshot 2026-09-22 at 11 40 15 am" src="https://github.com/user-attachments/assets/1e8a7a59-bd4e-40fe-9be6-93eb27aa6541" />
<img width="326" height="607" alt="Screenshot 2026-09-22 at 11 40 30 am" src="https://github.com/user-attachments/assets/3e5cb9b9-e421-461f-a923-7ae1c6d14475" />
<img width="343" height="256" alt="Screenshot 2026-09-22 at 11 40 40 am" src="https://github.com/user-attachments/assets/229668d5-2bd8-4782-bd04-9bd1904cc1af" />

### 1. The activity is engaging enough to distract from the photography, making the images truly candid

Across three pairs, the **_photography is mentioned only once_**, by P3–4, flatly, in a list of **_things that were good: "Got pictures taken."_**

> _P5–6:_ "It's fun, especially when you have someone running away. It's exciting, you have to run, you have to dodge, you have to aim."

> _P3–4:_ "Got to run around after a long lecture."

### 2. Unflattering photos are fun (in the right context)

> _P3–4:_ "**_The sillier the better_**, you know the game you're signing up for. In this day and age, a camera is in our pockets."

> _P5–6:_ "Don't care about looking bad in photos; **_the bad photos make it more fun_**."

### 3. The hit doesn't register in the body; need some form of feedback

> _P1–2:_ "**_Haptic feedback_** would be good, a **_vibration? Lights? Sounds?_**"

> _P3–4:_ "Would prefer to have feedback when getting shot."

> _P5–6:_ "Feedback for the person being shot. **_Sound or vibration_**; it can be both."

### 4. Classroom is not the right context

> _P1–2_ wanted **_places to hide_** and interact with.

> _P5–6_ wanted "**_obstacles_** and a battleground" and would "love to play in a CSGO environment."

> _P5–6:_ "It's fun to chase each other in a limited space. **_If it's too big, people will just run_**."

### 5. Timer better than lives (game mechanics)

> _P1–2:_ "Would **_prefer a countdown_** timer over lives."

> _P3–4:_ "**_Timer would be more fun_**… It's a fast-paced game. Alternatively, it's hard to kill each other if it's lives."

### 6. Criticism of the cardboard prototype

> _P1–2:_ the suit was "cumbersome"; they "couldn't exactly aim."

> _P5–6:_ "The gun is too lo-fi," and "It depends on how easy it is to use the gun we design; is it easy to use, easy to aim."

### What we changed after the paper prototype

Our tutor's feedback from the same session shaped the first change: **the camera should be a third party, not a participant.** The best photos catch natural reactions, not people looking at the lens.

| Finding | What we changed |
| --- | --- |
| **1. The game distracts from the camera** | We kept laser tag as the activity and took the camera out of the players' hands. In the paper prototype, a teammate took a phone photo to stand in for the camera. In the final build, cameras mounted on the guns fire automatically when a hit registers on the vest. Nobody aims a camera, so nobody poses for one. |
| **2. Unflattering photos are fun** | Photos stay unposed and unfiltered. Because our idea validation found that people only accept unflattering photos if they control who sees them, each player reviews their own photos and chooses what to keep or delete. |
| **3. A hit needs to be felt** | We added hit feedback. A servo presses a **shock collar** remote when the vest registers a hit, and the gun's sound board plays a shot sound on every trigger pull. The bench tests below set the level and placement. |
| **4. The space needs cover, not more room** | The game runs in a small, contained **3 m × 3 m** taped arena with an obstacle to hide behind and dodge around. |
| **5. Timer over lives** | Play runs in **timed rounds**, with no lives, no points and no winner. The photos are the payoff. |
| **6. The cardboard gear was hard to use** | The cardboard gun became a **toy gun shell** with an infrared emitter and a laser dot for aiming. The cardboard suit became a **fabric vest**, sewn and fitted to players, with the electronics in a waist pouch. |

---

## Bench Tests

Before the tradeshow we ran two short bench tests in Week 11: one to check that the guns could cover the arena, one to set the shock level. Participant numbers are separate for each test.

[Full results and charts: Bench Tests](Bench-Tests)

### 1. One receiver covers the whole arena

5 participants fired as many shots as they could in 15 seconds from 2 m, 3 m and 4 m (just under the arena's 4.2 m diagonal), at one receiver and then at two.

- At a normal pace (20 shots or fewer in 15 seconds), **100%** of shots registered at 2 m and 3 m, and **98%** at 4 m.
- One receiver registered **84%** of all shots and two registered **86%**, a gap small enough to be chance.

### 2. Rapid fire loses hits

The faster people fired, the fewer shots registered: **99%** at 20 shots or fewer in 15 seconds, **78%** at more than 25. Each hit triggers a photo and the collar, and the system needs a moment between hits.

### 3. The upper arm is the place for the collar

11 participants, seated, tried the collar on the wrist and the upper arm and rated each level: "not felt, felt, right for the game, or too much?"

- **8 of 11** preferred the upper arm.

> _P10:_ "Arm feels more immersive in the context of a game."

### 4. Level 13 is the median "right for the game"

On the upper arm, "right for the game" ranged from 1 to 40, with a median of **13**. The old level 2 was too weak for 10 of 11 people.

We chose 13 for three reasons:

- It is the most representative single level, and calibrating each player in a 15-minute slot wasn't possible.
- Lower levels would fail at the shock's job. Level 8 sat below "right for the game" for 8 of 11 people.
- People rated the shock seated and at rest. In the game they're moving, aiming and dodging, and the shock competes for their attention.

3 of 11 found 13 too much, so the consent form names the shock, and anyone can say "stop" to pause the game.

### What we changed after the bench tests

| Finding | What we changed |
| --- | --- |
| The arena is covered | Kept the **3 m × 3 m** arena |
| One receiver is as good as two | **One receiver** per vest |
| Rapid fire loses hits | Told players about the **cooldown** in the brief: the gun "reloads" after a hit |
| The upper arm feels more like part of the game | Collar on the **upper arm** |
| 13 is the median "right for the game" | **Level 13** for every player, up from 2 |

---

## Final Playtest

On 18 October we ran the full game with three pairs (6 participants). Each pair played two 2-minute rounds, swapping gear at half-time so each player wore the collar once. Then they reviewed their photos. Two testers took observation notes, and every participant filled in a 28-question exit questionnaire and answered six questions out loud. Participant numbers are separate from earlier tests.

[Full results and charts: Final Playtest](Final-Playtest)

### 1. The game is social

- **6 of 6** said what the other player did affected what they did, and **5 of 6** felt connected to them.
- **6 of 6** enjoyed it when the other player got zapped.
- Testers saw every player laugh and react visibly or out loud to the shock. Players teased each other, asked their partner what was happening, and one copied their partner's shock reaction while not wearing the collar.
- **5 of 6** said having people watch made it more fun, though 3 of 6 also felt self-conscious.
- **5 of 6** would be comfortable playing with complete strangers at a UQ freshers event.

### 2. The photos felt like memories, and people wanted to share them

- **6 of 6** agreed the photos captured real moments.
- Would share: **4 yes, 2 maybe, 0 no**. Instagram 5, group chat 3.
- 215 photos were taken and 62 kept (29%). One player had 78 to go through.

> _P6:_ "They feel a lot like memories, **very dreamlike because of their blur** and unique angles."

> _P3:_ "Every photo is valuable because of how it **brings back memory** of that time."

### 3. Energy dropped after a minute

Testers saw players tire between 60 and 90 seconds in every pair.

> _P6_, after 1 minute 15 seconds: "I am tired guys."

### 4. One obstacle made players circle

Testers saw circling in all three pairs, and **5 of 6** asked for more obstacles without being prompted.

> _P3_ said they "felt like they kept on **hugging the only obstacle**."

> _P4:_ "More obstacles, **not just in the centre**. Make it more asymmetrical."

### 5. Level 13 worked in play

- **6 of 6** said the shock made the game more exciting.
- Shock level: **4 about right, 2 too weak, 0 too strong.**

> _P2:_ "Felt like they were **in a video game**."

### 6. Gear came loose

The shock remote and a power bank fell out of the waist pouch, and an ESP32-CAM held on with double-sided tape came off its gun.

### What we changed after the final playtest

| Finding | What we changed |
| --- | --- |
| Energy dropped after a minute | Two rounds of **60 seconds** |
| One obstacle made players circle | **2–3 obstacles** placed unevenly |
| Level 13 worked in play | Kept **level 13** |
| Gear came loose | One **bigger pouch with proper zips**, and the ESP32-CAMs **zip-tied** to the guns |
| Too many photos to review | Each player reviews **only their own photos from the round they were shocked in** |
