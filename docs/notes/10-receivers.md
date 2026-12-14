---
title: "10. Receivers"
---

# Module 10: Receivers

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep10-receivers.mp3"></audio>

Podcast: [listen to episode 10](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep10-receivers.mp3) · [read the script](../podcast/scripts/ep10-receivers.md)

A receiver has three jobs: **pick out** one signal from thousands, **amplify** it from millionths of a volt to something useful, and **demodulate** it back into sound. This module covers how receivers are judged, the simple TRF design, the superheterodyne that almost every radio uses, and the extras a ham's communication receiver adds. Manual pages 68–73 and model questions on 138–144 lean heavily on this.

## The big idea: listening at a noisy party

At a crowded party you can focus on one friend's voice and ignore the rest. You can strain to hear someone speaking softly. And you can hear them clearly enough to catch every word. A good receiver does the same three things:

| Receiver quality | Party version | Definition |
| --- | --- | --- |
| **Selectivity** | Ignoring the other conversations | Ability to separate the wanted station from others on nearby frequencies |
| **Sensitivity** | Hearing someone who whispers | Ability to receive weak signals; the less input voltage needed for normal output, the more sensitive |
| **Fidelity** | Hearing every word accurately | How faithfully the output reproduces the original; low distortion means high fidelity |
| **Stability** | Not losing track of your friend | Ability to stay tuned and give steady output over time (mechanical and electrical stability) |

Sensitivity of modern receivers ranges from a few microvolts to millivolts. Selectivity depends on the **number and Q of tuned circuits**: more and sharper tuned circuits mean better selectivity.

## Concepts, step by step

### The TRF (tuned radio frequency) receiver

The simplest practical design, stage by stage:

1. **Tuned input circuit**, coupled to the aerial, picks out roughly the wanted frequency.
2. **RF amplifier** (usually no more than two stages) boosts it, each stage tuned to the same frequency.
3. **Detector** demodulates it into audio.
4. **AF (audio) amplifier** drives the speaker or headphones.

The problem: every tuned stage must be retuned together as you change station, and the selectivity gets worse at higher frequencies. That limitation led to the superhet.

### The superheterodyne receiver

Invented by Edwin Armstrong around 1918, the superhet is in almost every receiver made since. Its trick is to **convert every incoming signal to one fixed frequency**, the **intermediate frequency (IF)**, and do most of the amplifying and filtering there, where it can be done really well.

![Superheterodyne receiver block diagram with example frequencies](images/10-1-superheterodyne-receiver-block-diagram.png)

*A superhet converts every station to one fixed IF.*

The mixer is the heart of it: whatever station you tune, the LO moves with it so the output is always 455 kHz. Learn this chain in order; the exam often asks which stage comes after which.

Analogy: a factory receives parcels of every shape. First it repacks each one into a standard box, then a single, highly tuned machine handles all the standard boxes. Building one excellent machine for one box size is far easier than building one for every possible shape.

The stages in order:

1. **RF amplifier**: selects and boosts the wanted signal, and improves the signal-to-noise ratio.
2. **Mixer** (frequency changer): combines the signal with the local oscillator. Mixing two frequencies produces their sum and difference; the difference is kept.
3. **Local oscillator (LO)**: usually runs **above** the signal frequency by exactly the IF. It is tuned together with the RF stage.
4. **IF amplifier**: fixed-tuned to the IF (for broadcast receivers, **455 kHz**). Provides most of the gain and selectivity.
5. **Detector**: recovers the audio. For AM, a diode detector.
6. **AF amplifier**: boosts the audio to drive the speaker.

$$
IF = f_{LO} - f_{signal}
$$

**Advantages of the superhet over the TRF**:

- Better **sensitivity**, because the gain is achieved at one convenient fixed frequency.
- Better **selectivity**, because the IF stages can be carefully designed for the right bandwidth.
- Only three circuits need tuning together (RF, mixer and LO).
- Better **fidelity**, because the IF bandwidth is set correctly.

One downside the manual mentions: more stages and more gain mean more internal noise than a TRF.

### Image interference

The mixer keeps the **difference** between LO and signal. Unfortunately, two different input frequencies are each the IF away from the LO: one below it (the wanted signal) and one above it (the **image**).

Example: LO at 1005 kHz, IF 455 kHz. A signal at 550 kHz gives 1005 − 550 = 455 kHz. But a signal at 1460 kHz also gives 1460 − 1005 = 455 kHz. Both come out at the IF and you hear both.

$$
f_{image} = f_{signal} + 2 \times IF \quad (\text{LO above the signal})
$$

Cures:

- Good **RF tuning before the mixer** (pre-selection) so the image never reaches it.
- A **higher IF**, which puts the image further away and easier to filter out.

The ratio of wanted output to image output is the **image rejection ratio**. Image problems are worst on shortwave.

### Adjacent channel interference

This is a station right next to yours in frequency. A **lower IF** makes it easier to separate close stations, because a 10 kHz gap is a bigger percentage of a low IF than of a high one. But a lower IF makes images worse. This is the trade-off that led to the double-conversion receiver.

### The communication receiver

A ham-grade receiver is a superhet with extras:

- **Double conversion**: two mixers and two IFs. A high first IF (the manual's example is 2 MHz) for good image rejection, then a low second IF (200 kHz) for sharp adjacent-channel selectivity. The second LO is **crystal controlled** so it does not drift.
- **RF gain control** and a high-gain RF stage.
- **Selectable bandwidth**: narrow for CW, medium for SSB, wide for AM.
- **BFO (beat frequency oscillator)**: a simple LC oscillator at the detector that beats against the incoming carrier to make Morse (CW) audible as a tone. Without it, an on/off carrier produces no sound from a diode detector.
- **Product detector** for SSB.
- **AGC** (amplified and delayed), switchable.
- **S-meter** showing signal strength.
- **Noise limiter**: clips off any output above a set level, to tame crashes and clicks.
- **Squelch** (also called muting, quieting or CODAN): silences the speaker when no signal is present.
- **Tuning indicator**, sometimes automatic frequency control, and in modern sets a frequency synthesiser and microprocessor control.
- A fully **regulated power supply**.

### AGC, AVC and squelch

**AGC (automatic gain control)**, also called **AVC (automatic volume control)**, automatically turns the gain down on strong signals and up on weak ones. Without it, tuning from a weak station to a strong one would blast you out of the room. It also smooths out **fading**.

**Squelch** is different. When no carrier is present, AGC lets the gain rise to maximum and you hear loud hiss. Squelch cuts the audio off completely until a signal arrives. Police, ambulance and VHF ham radios all use it for long listening watches.

### Noise

All receivers generate some internal noise from the random movement of electrons in their parts. **Signal-to-noise ratio (S/N)** compares the wanted signal with the noise, and **noise figure** measures how much noise the receiver itself adds, in decibels. A good HF communication receiver has a noise figure of around 5–10 dB. On HF, the noise coming in from the antenna (atmospherics) is usually bigger than the receiver's own.

## Worked examples

**1. LO frequency.** Receive 2000 kHz with an IF of 465 kHz, LO above. LO = 2000 + 465 = **2465 kHz**.

**2. Image.** Tuned to 7050 kHz, IF 455 kHz, LO above. LO = 7505 kHz. Image = 7050 + 910 = **7960 kHz**.

**3. Which control?** You are tuning between a very strong and a very weak station and the volume jumps wildly. The circuit that prevents this is **AGC**.

**4. Which circuit makes Morse audible?** The **BFO**.

## Real world and fun facts

- Your FM radio, TV tuner, mobile phone and Wi-Fi all use variations of Armstrong's superhet idea, or its modern digital equivalent.
- FM broadcast receivers use a 10.7 MHz IF; AM broadcast receivers use about 455 kHz.
- Many modern ham radios are **SDRs (software-defined radios)**: the signal is digitised early and the filtering and demodulation happen in software. You can even listen to shared SDR receivers around the world in a web browser.
- The "S-meter" on a ham radio is calibrated in S-units from S1 to S9, the same scale as the S in an RST report (Module 17).

## Exam traps and memory tricks

> [!WARNING]
> - Superhet chain: **RF amp → mixer (+ LO) → IF amp → detector → AF amp**. Mnemonic: "**R**adio **M**akes **I**ndians **D**ance **A**ll night".
> - Typical IF: **455 kHz**. The detector output is in the **audio frequency** range.
> - Sensitivity is largely governed by the **RF** stage; selectivity by the tuned circuits, especially the **IF**.
> - Image frequency = signal + 2 × IF (LO above). Reduce it with RF pre-selection or a higher IF.
> - BFO makes **CW** audible; product detector for **SSB**.
> - AGC = AVC. Squelch = muting = quieting.
> - Noise in a receiver is expressed as **S/N ratio** (or noise figure).

## Quick check

1. Define sensitivity and selectivity in one line each.
2. What does the mixer produce, and which part is kept?
3. A receiver with a 455 kHz IF is tuned to 3600 kHz with the LO above. What is the LO frequency?
4. What is the image frequency in question 3?
5. Why do communication receivers often use two IFs?
6. What does AGC do?
7. Why would a ham turn on squelch?
8. Which circuit lets you hear a CW signal?

<details markdown>
<summary>Answers</summary>

1. Sensitivity: ability to receive weak signals. Selectivity: ability to reject signals on nearby frequencies. 2. Sum and difference frequencies; the difference (the IF) is kept. 3. 4055 kHz. 4. 4510 kHz. 5. A high first IF rejects images; a low second IF gives sharp selectivity. 6. Automatically lowers gain for strong signals and raises it for weak ones. 7. To silence hiss when nobody is transmitting. 8. The BFO.

</details>
