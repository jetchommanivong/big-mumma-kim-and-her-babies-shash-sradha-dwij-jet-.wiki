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


# Process

## Electronics

Electronically, the major components to design can be categorised into 3 systems:

1. The transmitter and emitter system
2. The haptic feedback system
3. The photographing system

### 1. Transmitter and Emitter System
- **Initial approach:** LDR-based light detection - a light-dependent resistor, when flashed by a light, will increase resistance, which reduces the current passing.
<img width="300" alt="ldr_setup" src="https://github.com/user-attachments/assets/4d0a351e-8563-4a91-b627-5d36e950979a" />

- **Limitations discovered:**
    - minimal analog signal difference (~100 units) between background and laser hit: low sensitivity
    - requires per-environment calibration, which can constrain the environment greatly, as this project has an undecided/variable deployment environment.

- **Pivot & research:** identified that consumer IR remote-control tech (TSOP demodulators) solves exactly this problem — frequency-modulated signal detection ignores ambient light entirely, removing the calibration dependency.

- **Current Implementation:** IR LED transmitter (38kHz carrier) + TSOP-style receiver(ZD1952) - these components were used because of availability; a stronger transmitter and receiver will be required for better range and sensitivity.

<img width="300" alt="ir_result" src="https://github.com/user-attachments/assets/8df5745e-14fd-4d84-b2f6-abc6ad532073" />


### 2. The Haptic Feedback System
Still in development and will be part of the next phase of development - but will be deployed such that the player being hit will feel a slight shock.


### 3. The photographing system
- **Initial approach:** AI-Thinker ESP32-CAM + RHYX M21-45 Camera Module + board - an affordable, accessible, programmable camera module that serves the photography purpose well.

<img width="300" alt="ir_cam_setup" src="https://github.com/user-attachments/assets/859af423-1ddf-4022-86d0-3ed2fb8c66c2" />

- **Limitations discovered:**
    - No JPEG hardware encoder: images cannot be compressed on the chip itself
    - PIXFORMT_JPEG fails or cause bootloops (experienced, first hand; multiple flashes and repeated flashes)
    - images are low-res and may be blurry as movement is crucial

- **Pivot & research:** identified alternative camera modules such as the OV260 which is a similar size to the RHYX but can compress to JPEG and take higher res images, and is used for facial recognition; potentially offloading the processing to a computer? or using a more advanced camera like the Raspberry Pi camera module.

- **Current Implementation:** Playing around with the AI-Thinker module and board paired with the Transmitter and Emmiter system. This eventually gives bootloops and fails.

E.g. (genuinely candid) photo:

<img width="300" alt="eg_img" src="https://github.com/user-attachments/assets/05968370-d141-4d0a-8696-e75340273a87" />


### 4. Making of the Guns and implementation of integration

**Starting point:** Shash's working IR setup (a 38 kHz IR LED and a TSOP-style receiver). I (Jet) built both guns on top of it and connected each gun to its own camera, so a hit on a vest makes the shooter's camera take a photo.

**Gun hardware**
- Each gun is a toy gun shell. I took out the AAA batteries and powered the original sound board from the ESP32's 3V3 pin.
- The trigger switch and the sound board's trigger wire share one ESP32 pin, so pulling the trigger plays the sound and fires the IR with no extra parts.
- The IR LED is driven through a BC337 transistor (1 kΩ on the base, 33 Ω on the LED) with no lens. This was a big improvement in range.
- A laser module stays on as an aiming dot.
- Gun 1 uses an ESP32 dev board. Gun 2 uses a spare ESP32-CAM as a plain ESP32 with the same circuit, and only the pin names change.
- I soldered to the legs on the underside of the ESP32-CAM's MB base, so the ESP32-CAM itself stays removable. 
<img width="300" height="450" alt="WhatsApp Image 2026-10-23 at 10 42 43 PM" src="https://github.com/user-attachments/assets/48e57b1a-80c9-4790-ba64-922e6c95da23" />
- **Testing:** Tested on breadboard initially to check if the gun triggers the IR transmitter and if it gets received by the receiver
- **Video:** [Prototype 1](https://drive.google.com/file/d/1PbqFslm_rMGS1VVZ6qgc0A4E58lAEMIm/view?usp=sharing)

**Problem 1: two guns**
With two guns, a hit needs to trigger only the shooter's camera.
- *Fix:* each gun sends 20 pulses at 38 kHz, with a different pulse length: 800 µs for gun 1 and 1600 µs for gun 2. The vest averages the pulse lengths to work out which gun fired, then broadcasts "HIT1" or "HIT2" over ESP-NOW. Each camera only reacts to its own gun's number.

**Problem 2: the camera**
- The earlier JPEG failures came from the camera chip (GC2145), which can't make JPEGs itself. The camera code now captures raw pixels and converts them to JPEG on the board.
- Two cameras recording into two buffers means a hit uses the newest frame, so the photo is taken about 0.1 s after the hit instead of about 1 s later.
- Blur from fast movement: the standard exposure settings do nothing on this chip, so the code writes the chip's own exposure registers to set a faster shutter. 
- Storage: the SD card has to be FAT32 and 32 GB or smaller. Mine started as exFAT and failed until I reformatted it.
- **Testing:** The camera was added with its own battery pack as it runs on its own esp-32, code was implemented which triggered the camera when the trigger of the gun was pressed
- **Video:** [Camera Implementation](https://drive.google.com/file/d/1N6CEqfNwehSnuj15f9utd4KyedE7tUqp/view?usp=sharing)


**Problem 3: gun 2's flickering IR (power)**
Gun 2's IR was unreliable and flickered. 
- *Cause:* the gun board and its camera shared one USB-C triple-split cable. The camera's current spikes sagged the shared line. It was still unreliable on a wall charger.
- *Fix:* separate power supplies. Each gun uses a power bank with two USB ports, one cable for the gun board and one for the camera, and no wires between the two boards.
- Small power banks can switch off at low draw and can't drive a split cable. A 66 W bank worked.

**Problem 4: unreliable hits (found when testing in class)**
When we tested the guns in class, hits were unreliable. The vest often missed shots or only registered them at short range. We worked through it in stages:
- *Stronger LED drive:* the IR LED was first driven straight from an ESP32 pin, which is only meant to supply a small current (around 20 mA). We moved it to a BC337 transistor with a 1 kΩ resistor on its base, and powered the LED from the 5V pin through a 33 Ω resistor. We tried different resistor values along the way [original value(s) → final 33 Ω]. Calculated, not measured, this lets the LED draw roughly 100 mA while it's on, so the beam is much brighter.
- *Capacitor:* we added a [value, e.g. 470 µF] capacitor [placement, e.g. across 5V and GND near the LED circuit]. The LED fires in rapid bursts of 38 kHz pulses, so it pulls current in sharp spikes. The capacitor supplies those spikes, so the 5V supply doesn't dip with each pulse and the beam stays strong through the whole burst.
- *Lens:* I tried a lens on the IR LED to focus the beam. It helped a little, but hits were still unreliable, so the final build has no lens.
- *Power:* the problem that remained turned out to be gun 2's shared power cable (Problem 5 below), which sagged whenever the camera drew current. Separate power supplies fixed it.
- **Video:** [Range Test](https://drive.google.com/file/d/1Nn2IsS6o-xIiicT5bHhR60OHUKfY2p4c/view?usp=sharing)

**Problem 5: noise and reliability**
- The sound board glitched the IR receiver when they shared power, which is why the receiver sits on the vest and not on the gun.
- On the ESP32-CAM, IO12 can't be used for an input that idles high, such as a trigger or receiver. If it's high at power-up, the board won't boot.
- A soldered joint on gun 1's trigger splice broke. On gun 2 I added hot glue where each wire leaves a joint, and tested after every step.
- All boards have to run matching code. The old vest code rejects gun 2's longer pulses.
<img width="300" height="450" alt="shock" src="https://github.com/user-attachments/assets/deaff59e-3d54-4893-bea1-f02fd02fcea5" />
<img width="300" height="450" alt="speaker" src="https://github.com/user-attachments/assets/b22e2f6e-1f4d-492f-8a3a-0d4a68a991a5" />


**Known limitation:** photos record which gun took them, but not which player was hit. The vest would have to add its ID to the message.



