# Bench Tests: Range and Shock Level

Before the tradeshow we had two questions that building alone couldn't answer. Can the guns and vests cover our 3 m × 3 m arena? And how strong should the shock be? In Week 11 we ran a short bench test for each. Dwij wrote both test plans, and Dwij and Sradha ran them with participants.

| Test | What we found | What we decided |
| --- | --- | --- |
| Range | Hits registered across the whole arena. At a normal firing pace, 98–100% of shots registered at every distance up to 4 m. | Keep the **3 m × 3 m** arena |
| Range | One receiver registered about as many shots as two (84% vs 86%). | **One receiver** per vest |
| Range | The faster people fired, the fewer shots registered (99% down to 78%). | Tell players about the **cooldown** in the brief: the gun "reloads" after a hit |
| Shock | 8 of 11 preferred the upper arm, and needed lower levels there. | Collar on the **upper arm** |
| Shock | The median "right for the game" level on the upper arm was 13. | **Level 13** for every player |

---

## 1. Range test

### What we wanted to know

The tradeshow runs in a classroom, so the arena had to fit in roughly 3 m × 3 m. We weren't looking for the system's maximum range. We wanted to know whether a hit registers reliably anywhere inside that square, whether a vest needs one receiver or two, and how the system copes when people fire as fast as they can.

### How we ran it

- **5 participants.** The receiver sat on a stand at chest height, facing the shooter. Hits were counted from the serial monitor.
- **Three distances:** 2 m, 3 m (the arena's width) and 4 m (just under its 4.2 m diagonal, the longest shot possible inside it).
- At each distance, participants fired **as many shots as they could in 15 seconds**, first at one receiver, then at two.
- That made 30 runs and 659 shots in total.

### Results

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

### What we changed

- **Kept the 3 m × 3 m arena.** Every distance a shot can travel inside it registered reliably.
- **One receiver per vest.** A second receiver added wiring and build time without adding hits.
- **Told players about the cooldown.** Instead of letting players think their shots were missing, the game master's brief says the gun "reloads for a moment" after a hit, so there's no point spamming the trigger. A technical limit became a rule of the game, and it stops the camera and the servo being triggered over and over.

### Limitations

- 5 participants.
- The receiver was still and unobstructed, so the test doesn't show how often a moving player's body blocks a shot.
- Firing speed wasn't controlled, so the one-vs-two receiver comparison mixes in different firing speeds.
- We didn't test beyond 4 m, because the arena doesn't need it.

---

## 2. Shock level test

### What we wanted to know

In the lo-fi playtest, every pair said a hit didn't register in their body and asked for feedback when they were shot. The shock collar is that feedback. During the build it sat at level 2. We needed to know where on the body it should go and how strong it should be.

### How we ran it

- **11 participants** (5 men, 6 women), **seated**.
- **Consent first.** We checked for pacemakers and heart conditions, and anyone could stop at any time without giving a reason. The collar never went on the neck or chest.
- We tested the collar on the **wrist** and the **upper arm**.
- Starting at level 1, we gave one pulse at a time and stepped up. After each pulse we asked: *"Not felt, felt, right for the game, or too much?"* We stopped at the first "too much".

### Results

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

### Why we chose 13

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

### What we changed

- **Collar on the upper arm**, not the wrist.
- **Level 13 for every player**, up from level 2.

### Limitations

- 11 participants, mostly classmates.
- Ratings were given seated, in one session per person, not mid-game.
- At level 13, 3 of 11 participants were at or above their "too much" level.
- The difference between men and women is a pattern we noticed, not a reliable result.
