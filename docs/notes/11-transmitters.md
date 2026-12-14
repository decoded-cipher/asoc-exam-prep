---
title: "11. Transmitters"
---

# Module 11: Transmitters

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep11-transmitters.mp3"></audio>

Podcast: [listen to episode 11](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep11-transmitters.mp3) · [read the script](../podcast/scripts/ep11-transmitters.md)

A transmitter is the receiver's mirror image: it generates a carrier, loads your message onto it, amplifies it, and sends it to the antenna, cleanly and on the right frequency. This module covers CW, AM and SSB transmitters, keeping signals clean, and measuring frequency. Manual pages 74–76, with the frequency-measurement syllabus item covered here too.

## The big idea: a singer, a microphone and a stage

- The **oscillator** is the singer: it produces a pure note at one exact pitch (the carrier frequency).
- The **buffer and driver** are the stage crew: they keep the singer undisturbed and build the sound up.
- The **modulator** is the song: it shapes the note with your voice or Morse.
- The **power amplifier (PA)** is the big speaker system.
- The **antenna** is the open air where the sound spreads.

A good transmitter must do two things at once: be strong, and be **clean** (only on its own frequency, with nothing spilling elsewhere).

## Concepts, step by step

### The CW (Morse) transmitter

The simplest transmitter of all:

1. **Oscillator** generates the carrier and runs continuously.
2. **Buffer / driver** stages isolate the oscillator and raise the level.
3. **Power amplifier (PA)** brings the signal up to the output power.
4. **Antenna** radiates it.

The **Morse key** switches the signal on and off, usually in the PA (often in its emitter or cathode lead) and sometimes the driver too.

Why a buffer? Keying the PA suddenly changes the load on the stages before it. If the oscillator feels that change, its frequency wobbles slightly each time you press the key, which sounds like a chirping bird. That is **chirp**. The buffer stops it, and so does running the oscillator from a **regulated** supply.

Safety: a **keying relay** can keep high voltages away from the key, and the moving bar of the key is **always at earth potential** so the operator cannot get a shock.

Another keying problem is **key clicks**: switching the carrier on and off too abruptly splatters clicks across nearby frequencies. A little shaping of the on/off edges cures it.

### The AM transmitter

Two paths meet at the final amplifier:

- **RF path**: RF oscillator → RF buffer amplifier → final RF power amplifier.
- **Audio path**: microphone → speech amplifier (voltage amplifier) → **modulator** (an audio power amplifier).

The modulator varies the supply to the final RF amplifier (plate or collector modulation), so its RF output rises and falls with your voice. The final is usually a **class C** tuned amplifier for efficiency. The RF buffer typically runs in **class A** and isolates the oscillator.

![AM transmitter block diagram: RF path and audio path](images/11-1-am-transmitter-block-diagram-rf-path-and.png)

*In an AM transmitter the voice controls the final amplifier.*

The top row makes a clean, steady carrier. The bottom row turns your voice into a strong audio signal. They meet at the final amplifier, whose output then rises and falls with your voice.

The **microphone** converts the pressure changes of your voice into a matching electrical voltage.

### The SSB transmitter

1. **Microphone** and **audio amplifier**.
2. **RF (carrier) oscillator**, often crystal controlled, for stability.
3. **Balanced modulator**: mixes audio and carrier, and its balanced design cancels the carrier, leaving **both sidebands only**.
4. **Sideband filter**: a very sharp filter (often crystal) removes one sideband.
5. Usually a **mixer** to move the signal to the operating band.
6. **Linear RF amplifier** (class A or AB, never class C) to raise power without distorting the voice.
7. **Antenna matching** and the antenna.

Result: half the bandwidth of AM, and all the power in the sideband that carries the voice.

### FM transmitters (briefly)

The audio gently varies the oscillator's frequency, for example with a varactor diode across its tuned circuit. The signal is then often passed through **frequency multipliers** to reach VHF. Because the amplitude is constant, an efficient class C final is fine.

### Neutralisation

In an amplifier whose input and output are on the same frequency, a little of the output can leak back to the input through the device's own internal capacitance, making it oscillate on its own. **Neutralisation** feeds back an equal and opposite amount to cancel it. It was essential with triode valves.

### Keeping the signal clean

The licence requires your signal to be free of harmonics, key clicks, hum and other spurious emissions. Common problems:

| Problem | What it is | Cure |
| --- | --- | --- |
| Harmonics | Copies at 2×, 3×… the carrier frequency, caused by non-linear stages | Tuned output circuits, low-pass filter between transmitter and antenna |
| Over-modulation | Driving AM past 100%, causing splatter | Correct microphone gain, modulation limiting |
| Key clicks | Abrupt on/off keying | Shape the keying waveform |
| Chirp | Oscillator frequency shifting on keying | Buffer stage, regulated supply |
| Parasitic oscillations | Unwanted oscillation at some random frequency | Good layout, suppressors, neutralisation |
| Hum | Mains ripple getting onto the signal | Better power-supply filtering |

Always use the **minimum power** needed for the contact. Harmonics are what cause **TVI** and **BCI** (interference to TV and broadcast reception) in neighbours' homes.

### Frequency measurement

You must know you are inside an amateur band. The rules require a reliable frequency-measuring device at the station. Tools, from simplest to best:

- **Absorption wavemeter**: a tuned circuit with a meter. Tune it until the meter peaks and read the frequency off its dial. Rough, but it shows whether you are on the right band and can reveal harmonics.
- **Crystal calibrator**: a crystal oscillator producing marker signals at exact intervals (for example every 100 kHz) to check a receiver's dial.
- **Heterodyne frequency meter**: an accurate variable oscillator you zero-beat against the signal.
- **Digital frequency counter**: counts the cycles per second directly and displays the frequency. Modern transceivers have this built into the display.
- **Standard frequency stations**: broadcast on exact frequencies such as 5, 10 and 15 MHz, so you can calibrate against them (Module 18).

## Worked examples

**1. Harmonics.** A transmitter on 7.1 MHz. Second harmonic **14.2 MHz** (inside the 20 m band), third **21.3 MHz** (inside 15 m). That is why a dirty 40 m signal can be heard on other bands.

**2. VHF harmonics.** 145 MHz × 3 = **435 MHz**, right in the 70 cm band.

**3. Efficiency and heat.** A final amplifier delivers 100 W at 60% efficiency. Input = 100/0.6 ≈ **167 W**, so about **67 W** turns into heat.

**4. Which class?** For SSB the final must be **linear (class AB)**; for FM or CW, **class C** is acceptable.

## Real world and fun facts

- Many hams build their first transmitter from a kit: a single-band CW rig putting out 1–5 W (called QRP). With a decent antenna it can reach other countries.
- In Morse, the code "QRP" means low power and "QRO" means high power (Module 17).
- Broadcast transmitters at All India Radio run hundreds of kilowatts; a ham handheld runs about 5 W.
- A **dummy load**, a large non-inductive resistor that soaks up the transmitter's power as heat, lets you test without radiating anything.

## Exam traps and memory tricks

> [!WARNING]
> - The buffer amplifier **isolates the oscillator** and improves stability. It is usually class A.
> - The final RF amplifier is the last stage before the antenna; for AM, CW and FM it is often **class C**.
> - SSB: **balanced modulator** removes the carrier; **sideband filter** removes one sideband.
> - Keep the key bar at **earth potential**.
> - Chirp: cured by a buffer and a regulated supply. Key clicks: cured by shaping. Harmonics: cured by a low-pass filter.
> - Neutralisation stops self-oscillation through inter-electrode capacitance.

## Quick check

1. List the stages of a simple CW transmitter.
2. What is chirp, and what two things prevent it?
3. In an AM transmitter, what does the modulator do?
4. In an SSB transmitter, what removes the carrier?
5. Why must an SSB final amplifier be linear?
6. A transmitter on 3.6 MHz produces a second harmonic. On what frequency?
7. Name two ways to measure your transmitting frequency.
8. Why is the Morse key's moving bar kept at earth potential?

<details markdown>
<summary>Answers</summary>

1. Oscillator, buffer/driver, power amplifier, antenna. 2. Slight frequency change on keying; a buffer stage and a regulated supply. 3. Provides the audio power that varies the final amplifier's output with the voice. 4. The balanced modulator. 5. A non-linear amplifier distorts the voice and splatters. 6. 7.2 MHz. 7. Any two of: absorption wavemeter, crystal calibrator, heterodyne frequency meter, digital frequency counter. 8. For operator safety.

</details>
