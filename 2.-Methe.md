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

- **Why:** in the paper prototype, every pair said a hit didn't register in their body and asked for feedback: "a vibration? Lights? Sounds?" We chose a **shock**: the feedback is a visible reaction, and the camera is there to catch it.

- **Initial approach:** a consumer shock collar with a wireless remote. Instead of modifying the collar's electronics, I (Dwij) automated the remote: a **servo** sits against the remote's button and presses it when the vest registers a hit. I first tested the remote by hand to confirm the collar responds reliably, then added the servo.

- **How it works:**
    - The vest's ESP32 (an ESP32-CAM board, camera unused) reads the IR receiver. A hit counts only if at least 8 of the gun's 20 pulses arrive, which filters out stray IR.
    - On a hit, the vest broadcasts "HIT1" or "HIT2" over ESP-NOW so the shooter's camera takes a photo. On the vest wearing the collar, it also swings the servo arm from 90° to 60° for 300 ms to click the remote's button, then returns it to rest.
    - Wiring: servo signal → IO14, servo power → 5V, ground → GND; IR receiver → IO13.
    - The press angle is tuned so the arm just clicks the button without jamming against it.

- **Limitations discovered:**
    - Hits can arrive faster than a servo can press a button, so the vest ignores repeat hits within 0.5 s. We turned this into a rule of the game: players are told the gun "reloads" after a hit.

- **Level and placement:** set by our bench test with 11 participants: **level 13**, worn on the **upper arm** (see Bench Tests in the Design Process Overview).

- **Current Implementation:** servo-pressed shock collar on the upper arm at level 13, triggered automatically by a registered hit, with the remote, servo and vest electronics in a zipped waist pouch.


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

**Testing:** Tested on breadboard initially to check if the gun triggers the IR transmitter and if it gets received by the receiver
**Video:** [Prototype 1](https://drive.google.com/file/d/1PbqFslm_rMGS1VVZ6qgc0A4E58lAEMIm/view?usp=sharing)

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