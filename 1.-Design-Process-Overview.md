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

Before the tradeshow we had two questions that building alone couldn't answer. Can the guns and vests cover our 3 m × 3 m arena? And how strong should the shock be? In Week 11 we ran a short bench test for each. Dwij wrote both test plans, and Dwij and Sradha ran them with participants. Participant numbers are separate for each test.

| Test | What we found | What we decided |
| --- | --- | --- |
| Range | Hits registered across the whole arena. At a normal firing pace, 98–100% of shots registered at every distance up to 4 m. | Keep the **3 m × 3 m** arena |
| Range | One receiver registered about as many shots as two (84% vs 86%). | **One receiver** per vest |
| Range | The faster people fired, the fewer shots registered (99% down to 78%). | Tell players about the **cooldown** in the brief: the gun "reloads" after a hit |
| Shock | 8 of 11 preferred the upper arm, and needed lower levels there. | Collar on the **upper arm** |
| Shock | The median "right for the game" level on the upper arm was 13. | **Level 13** for every player |

---

### 1. Range test

#### What we wanted to know

The tradeshow runs in a classroom, so the arena had to fit in roughly 3 m × 3 m. We weren't looking for the system's maximum range. We wanted to know whether a hit registers reliably anywhere inside that square, whether a vest needs one receiver or two, and how the system copes when people fire as fast as they can.

#### How we ran it

- **5 participants.** The receiver sat on a stand at chest height, facing the shooter. Hits were counted from the serial monitor.
- **Three distances:** 2 m, 3 m (the arena's width) and 4 m (just under its 4.2 m diagonal, the longest shot possible inside it).
- At each distance, participants fired **as many shots as they could in 15 seconds**, first at one receiver, then at two.
- That made 30 runs and 659 shots in total.

#### Results

![Hit rate at each distance](images/range-by-distance.png)

| Distance | 1 receiver | 2 receivers | All shots |
| --- | --- | --- | --- |
| 2 m | 90% (97 of 108) | 87% (97 of 111) | 89% |
| 3 m | 80% (94 of 118) | 93% (95 of 102) | 86% |
| 4 m | 84% (92 of 109) | 79% (88 of 111) | 82% |

**The arena is covered.** Most shots registered at every distance, and 13 of the 30 runs registered every shot, including 4 runs at 4 m. The low points on the chart aren't about distance. Every run that registered less than 80% came from someone firing 25 or more shots in 15 seconds. At a normal pace (20 shots or fewer in 15 seconds), 100% of shots registered at 2 m and 3 m, and 98% at 4 m (51 of 52).

**One receiver is enough.** Across all distances, one receiver registered 84% of shots (283 of 335) and two registered 86% (280 of 324). That gap is small enough to be chance (two-proportion z-test, z = 0.71, p = 0.48). Neither setup was consistently better: two receivers did better at 3 m, and one did better at 2 m and 4 m.

**Rapid fire loses hits.**

![Faster firing, fewer registered shots](images/range-firing-rate.png)

| Shots fired in 15 s | Runs | Shots registered |
| --- | --- | --- |
| 20 or fewer | 12 | 99% (173 of 174) |
| 21 to 25 | 6 | 87% (123 of 142) |
| More than 25 | 12 | 78% (267 of 343) |

Hit rate fell steadily as firing speed rose (Spearman's ρ = −0.74, p < 0.001, across 30 runs). The participant who fired slowest registered 98% of shots; the one who fired fastest registered 69%. Each hit is decoded on the vest and then triggers a photo and the collar, and the system needs a moment between hits to do that. Shots that arrive faster than that don't register.

#### What we changed

- **Kept the 3 m × 3 m arena.** Every distance a shot can travel inside it registered reliably.
- **One receiver per vest.** A second receiver added wiring and build time without adding hits.
- **Told players about the cooldown.** Instead of letting players think their shots were missing, the game master's brief says the gun "reloads for a moment" after a hit, so there's no point spamming the trigger. A technical limit became a rule of the game, and it stops the camera and the servo being triggered over and over.

#### Limitations

- 5 participants.
- The receiver was still and unobstructed, so the test doesn't show how often a moving player's body blocks a shot.
- Firing speed wasn't controlled, so the one-vs-two receiver comparison mixes in different firing speeds.
- We didn't test beyond 4 m, because the arena doesn't need it.

---

### 2. Shock level test

#### What we wanted to know

In the lo-fi playtest, every pair said a hit didn't register in their body and asked for feedback when they were shot. The shock collar is that feedback. During the build it sat at level 2. We needed to know where on the body it should go and how strong it should be.

#### How we ran it

- **11 participants** (5 men, 6 women), **seated**.
- **Consent first.** We checked for pacemakers and heart conditions, and anyone could stop at any time without giving a reason. The collar never went on the neck or chest.
- We tested the collar on the **wrist** and the **upper arm**.
- Starting at level 1, we gave one pulse at a time and stepped up. After each pulse we asked: *"Not felt, felt, right for the game, or too much?"* We stopped at the first "too much".

#### Results

**Placement: upper arm.** 8 of 11 preferred the upper arm. From our notes of what participants said:

> "Arm feels more immersive in the context of a game." (P10)

> "Would prefer it on the arm because it feels truer to the game, as it's closer to the body." (P8)

The arm also needed less. 9 of 11 chose a lower "right for the game" level on the arm than on the wrist, and the other 2 chose the same level (Wilcoxon signed-rank test, p = 0.004). "Too much" followed the same pattern.

**Levels on the upper arm**

![Shock levels on the upper arm](images/shock-upper-arm.png)

| | Lowest | Median | Middle half of participants | Highest |
| --- | --- | --- | --- | --- |
| First felt | 1 | 1 | 1 | 2 |
| Right for the game | 1 | **13** | 8–25 | 40 |
| Too much | 3 | **18** | 12–30 | 80 |

- **Everyone felt it straight away.** 10 of 11 felt the first pulse at level 1.
- **Level 2 was too weak.** It sat below "right for the game" for 10 of 11 people.
- **People want very different levels.** "Right for the game" ranged from 1 to 40.
- **Gender:** men's median "right for the game" on the arm was 25, women's was 11.5. But the ranges overlapped heavily, and with 11 people the difference isn't reliable (Mann–Whitney U, p = 0.17). We didn't set the level by gender.

#### Why we chose 13

Calibrating each player wasn't possible in a 15-minute tradeshow slot, so we needed one level for everyone. This is how the candidate levels compare against the 11 participants:

| Level | At or below their "right for the game" | Above "right", below "too much" | At or above "too much" |
| --- | --- | --- | --- |
| 8 | 9 | 1 | 1 |
| 10 | 8 | 1 | 2 |
| **13** | **6** | **2** | **3** |
| 15 | 5 | 1 | 5 |
| 18 | 4 | 1 | 6 |

1. **13 is the median "right for the game".** It is the single most representative level: half the participants wanted 13 or more.
2. **A lower level would fail at the shock's job.** Level 8 was the safest setting on paper, but it sat below "right for the game" for 8 of 11 people. The shock exists to make a hit felt, and a shock most players barely notice doesn't do that.
3. **The bench ratings were given seated, at rest.** Participants sat still, waiting for each pulse, with nothing else to pay attention to. In the game, players are running, aiming and dodging, with adrenaline up, and the shock competes with all of that for their attention. The same level feels milder in play than on the bench. The final playtest bore this out at level 13: 4 of 6 players said the level was about right, 2 said too weak and none said too strong, and all 6 said the shock made the game more exciting. One player described it as "not uncomfortable, but more like a distraction from aiming at the opponent".
4. **Safeguards cover the players with lower tolerance.** 3 of 11 participants found 13 too much on the bench. For players like them:
    - the consent form names the shock before anyone plays
    - we check for pacemakers and heart conditions
    - anyone can say "stop" and the game pauses immediately
    - each player wears the collar for one 60-second round only
    - there's a cooldown between hits

#### What we changed

- **Collar on the upper arm**, not the wrist.
- **Level 13 for every player**, up from level 2.

#### Limitations

- 11 participants, mostly classmates.
- Ratings were given seated, in one session per person, not mid-game.
- At level 13, 3 of 11 participants were at or above their "too much" level.
- The difference between men and women is a pattern we noticed, not a reliable result.

---

## Final Playtest

On 18 October we ran the full game with three pairs (6 participants). We wanted to know whether *Quick, Duck!* works as a social experience, how people react to their photos, and what to change before the tradeshow. Dwij and Sradha wrote the test plan and ran the sessions together. Participant numbers are separate from earlier tests.

<!-- Add one or two consented playtest photos here -->

### Setup

- **Arena:** a 3 m × 3 m taped square with one obstacle in the centre.
- **Rounds:** each pair played two 2-minute rounds and swapped gun-and-vest sets at half-time, so each player wore the shock collar (level 13, upper arm) for one round.
- **Photo review:** after the game, each pair went through the photos on the laptop and chose which to keep.
- **Consent:** every participant signed a consent form before playing.

### What we collected

| Method | What it captured |
| --- | --- |
| Observation | Two testers took notes on each player: social interaction, use of the obstacle and the space, reactions to the shock, and any gear problems. |
| Photo review | How many photos were taken of each player, how many they kept, and how they reacted. |
| Exit questionnaire | 28 questions on the game, people and space, the gear, the shock and the photos, mostly on a 1–5 scale. |
| Out loud questions | Six open questions the game master asked after the questionnaire. |

With 6 people, we report counts ("5 of 6") and medians rather than significance tests. The results show direction, not proof. Quotes come from our notes of what participants said and are lightly edited for spelling.

### At a glance

| | |
| --- | --- |
| **6 of 6** | found playing against the other person fun |
| **6 of 6** | said what the other player did affected what they did |
| **6 of 6** | said the shock made the game more exciting |
| **6 of 6** | said the photos captured real moments |
| **5 of 6** | would play again and recommend it to a friend |
| **5 of 6** | asked for more obstacles without being prompted |

---

### 1. How social was it?

*Quick, Duck!* is **synchronous** and **co-located**: both players share the same space at the same time, and every hit is felt, seen and photographed in the moment. We looked for social interaction in three places: between the two players, with the people watching, and afterwards around the photos (section 2).

![How social it felt](images/playtest-social.png)

#### Between the players

- **6 of 6** said what the other player did affected what they did, and **5 of 6** felt connected to them.
- **6 of 6** enjoyed it when the other player got zapped, and 5 of them strongly agreed.

After the sessions we coded the testers' notes. The counts below are the players whose notes show each behaviour.

| Behaviour | Players | What testers saw |
| --- | --- | --- |
| Laughed or smiled during play | 6 of 6 | "laughing out loud, smiling, giggling"; "kept on smiling throughout the game" |
| Reacted visibly or out loud to the shock | 6 of 6 | small jumps, voice pitch rising, "aah", head jerking back |
| Talked to or teased their partner | 3 of 6 | "kept on shouting random things to their partner"; "funny banter while getting shocked" |
| Tried to work out how the system behaved | 3 of 6 | asking the partner whether they were being shocked; "trying to figure out the delay time between shooting and feedback" |
| Reacted to their partner's shock | 2 of 6 | "laughed at their partner while aiming at their vest"; one player, not wearing the collar, copied their partner's shock reaction |

#### What this tells us

- **The shock is an awareness cue.** An infrared hit is invisible, but the jump, the yelp and the laugh make it visible to both players, and to everyone watching.
- **Reactions turned into communication.** The shock started conversations: banter, teasing, players shouting at each other, and players asking their partner what was happening.
- **Players coordinated around each other.** All 6 said their partner's actions changed what they did. Testers saw players peek, duck and switch direction in response to each other, and pairs worked out how the system behaved together.
- **The audience helps, within limits.** 5 of 6 said having people watch made the game more fun, but 3 of 6 also felt self-conscious. Watching adds energy, but the game shouldn't put players on a stage.
- **It works with strangers.** 5 of 6 said they would be comfortable playing with complete strangers at a UQ freshers event, which supports the game as an icebreaker.

---

### 2. How people reacted to the photos

![Photos taken and kept](images/playtest-photos.png)

- **6 of 6** agreed the photos captured real moments from the game.
- **215 photos** were taken across the six players, and **62 were kept (29%)**. Two players kept everything (36 of 36 and 17 of 17). The other four kept between 1 and 4 each.

**Blur divided people.** For most, it was part of the charm:

> "They feel a lot like memories, very dreamlike because of their blur and unique angles." (P6)

> "As it is grainy, it will show that they are running around. Blurry photos are good for storytelling." (P1)

Others wanted clear photos. P2 would show family "only clear photos". In pair 2, one player found her photos so blurry that she "chose the photo where she faintly looks like her".

**The photos felt like memories.** All 5 participants who answered the out loud question said the photos felt like a memory of the game, or something they'd use to tell the story of it:

> "Every photo is valuable because of how it brings back memory of that time." (P3)

**People wanted to share them.**

| | |
| --- | --- |
| Would share their photos | 4 yes, 2 maybe, 0 no |
| Where | Instagram 5, group chat 3, Snapchat 0 |
| Who they'd show | friends 5, social media 4, family 3, classmates 1, the person they played with 1 |

One participant posted their photos to their own story straight after the session.

#### What this tells us

- **The photos carry the game past the arena.** Play is synchronous and co-located, but sharing happens later, with people who weren't there.
- **Review is private before anything is public.** Each player chooses what to keep before anything goes further. This matches what our interviews found: people accept candid photos when they control who sees them.
- **There were too many photos.** One player had 78 to go through, most were blurry, and players kept fewer than a third overall. Reviewing everything took time and diluted the best moments.

**Decision:** each player reviews **only their own photos from the round they were shocked in**. Those are the reaction shots the game is designed to capture, and it roughly halves the number to review.

---

### 3. The game and the space

![All other questionnaire ratings](images/playtest-ratings.png)

#### Round length: down to 60 seconds

Testers saw energy drop between 60 and 90 seconds in every pair:

- P6 stopped moving after 1:15 and said "I am tired guys". In the second round, they were tired after a minute and "just standing and shooting".
- P4 got tired after 1:30. Their second round was "much slower".
- Pair 1 looked dizzy from circling the obstacle "after a minute in each round".

The questionnaire was split: 3 said the length was about right, 2 too long, 1 too short. The observations were clearer. The most active, most reactive play, and the reactions the photos are meant to capture, happen in the first minute.

**Decision:** two rounds of **60 seconds**.

#### Obstacles: more of them, placed unevenly

With one obstacle in the centre, players circled it, and testers noted circling in all three pairs. **5 of 6** asked for more obstacles in the out loud questions, without being prompted:

> "Felt like they kept on hugging the only obstacle." (P3)

> "More obstacles, not just in the centre. Make it more asymmetrical." (P4)

> "Add another obstacle, because people might get dizzy circling around." (P5)

All 6 used the obstacle to hide or sneak up, so cover matters. The play area itself was fine: 2 said too small, 2 about right and 2 too big.

**Decision:** keep the 3 m × 3 m arena, and use **2–3 obstacles placed unevenly**.

---

### 4. The shock

- **6 of 6** said the shock made the game more exciting.
- Shock level: **4 about right, 2 too weak, 0 too strong.** This backs up the bench test that set level 13 (see Bench Tests above).
- The first shock split people: 3 rated it 1–2 out of 5 for unpleasantness and 3 rated it 4.

> "Felt like they were in a video game. First-time reaction was a jolt." (P2)

> "At first it was shocking, then from the second one it felt fine." (P1)

**Decision:** keep **level 13**.

---

### 5. The gear

- Gun comfortable to hold and aim: **6 of 6**. Vest comfortable: 5 of 6. Waist pouch comfortable: 5 of 6.
- Wires in the way: **0 of 6**. Needed to keep adjusting the vest: 1 of 6; the collar: 1 of 6.
- Felt safe wearing the gear: 3 agreed, 3 were neutral and none disagreed.

Some things came loose:

- The shock remote dropped out of the waist pouch (pair 1).
- A power bank fell out because the zip wasn't fully closed (pair 2).
- An ESP32-CAM came off its gun, because it was held on only with double-sided tape (pair 2).

**Decision:** one **bigger pouch with proper zips**, so everything fits and stays in, and the **ESP32-CAMs zip-tied to the guns**.

---

### Summary of changes

| Area | Before | After | Why |
| --- | --- | --- | --- |
| Round length | Two 2-minute rounds | Two 60-second rounds | Energy dropped after 60–90 s in every pair |
| Obstacles | One in the centre | 2–3 placed unevenly | Circling in every pair; 5 of 6 asked for more |
| Shock | Level 13 | Level 13 (no change) | 4 of 6 said about right, none too strong |
| Pouch | Small waist pouch | One bigger pouch with proper zips | The remote and a power bank fell out |
| Cameras | Double-sided tape | Zip-tied to the gun | A camera fell off |
| Photo review | Every photo | Each player sees only their own photos from their shock round | Up to 78 photos per player; 29% kept |

The core loop stayed the same: shoot, shock, photo, and the social interaction around it.

### Future work

- **More receivers per vest.** With one target on the front and one on the back, circling in one direction was a winning strategy (P3), and one participant rated the targets' fairness 2 out of 5.
- **The photo app on Safari.** The review page didn't load on Safari during pair 1's session.

### Limitations

- 6 participants in 3 pairs, mostly classmates. Strangers at a freshers event may behave differently.
- Observation notes were free text. The behaviour counts come from coding them afterwards.
- We tested 2-minute rounds and one obstacle. The 60-second rounds and the new layout come from these observations, and were first used at the tradeshow.
