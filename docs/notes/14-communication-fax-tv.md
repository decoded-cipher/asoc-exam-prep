---
title: "14. Communication principles, fax and TV"
---

# Module 14: Communication principles, fax and TV (General Grade)

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep14-communication-fax-tv.mp3"></audio>

Podcast: [listen to episode 14](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep14-communication-fax-tv.mp3) · [read the script](../podcast/scripts/ep14-communication-fax-tv.md)

This General Grade module zooms out: the difference between analog and digital signals, how pulses can carry information, and how pictures (fax and television) travel by radio. Manual pages 90–93 and 103. Modulation and demodulation themselves are in Module 9.

## The big idea: a dimmer switch versus a light switch

An **analog** signal is like a dimmer: it can take any value along a smooth range. A **digital** signal is like an ordinary switch: on or off, 1 or 0, nothing in between.

Your voice is naturally analog. A computer file is digital. Radio can carry either, and modern radio increasingly turns analog into digital before sending it.

## Concepts, step by step

### Analog signals

Analog signals vary continuously, copying the original exactly: the voltage from a microphone rises and falls just as the air pressure does.

- **Strengths**: simple, uses bandwidth efficiently, a natural fit for sound and images.
- **Weaknesses**: every bit of noise picked up along the way stays in the signal and adds up, and it cannot be cleaned off. Changing the system often means changing the hardware.

### Digital signals

Digital signals carry information as numbers in binary: 1s and 0s, represented by two distinct voltage levels (or tones, or phases).

![Turning an analog wave into digital numbers (PCM)](images/14-1-turning-an-analog-wave-into-digital.png)

*PCM: sample, round to a level, send the number as pulses.*

The smooth line is the analog signal. Each dot is a measurement rounded to one of eight levels, and each level is sent as a 3-bit binary number. Noise can blur a 1 or a 0 a little without changing which one it is, which is why digital copies stay clean.

- **Strengths**: the receiver only has to decide "1 or 0?", so moderate noise is simply ignored. Copies are perfect. Errors can be detected and corrected using **checksums** and **CRCs**, which can ask the sender to repeat damaged data. Much of the processing can be done in software, which is cheap to change.
- **Weaknesses**: if noise becomes too strong, a 1 may be read as a 0, and the signal can fail completely rather than gently getting worse (the "cliff effect" you see when digital TV freezes).

The manual concludes that digital communication has higher **flexibility, performance and efficiency** than analog.

Analogy: passing a whispered message down a line of people (analog) slowly distorts it. Passing a written note (digital) arrives perfectly, unless someone drops it in a puddle.

### Pulse modulation and PCM

Pulse modulation sends information as a series of short pulses. Its best-known use is **radar**, which sends a strong short pulse and listens for the echo. Because the transmitter is off most of the time, peak power is much higher than average power.

**Pulse code modulation (PCM)** is how analog is turned into digital:

1. **Sample**: measure the analog signal many times a second (at least twice its highest frequency).
2. **Quantise**: round each measurement to the nearest of a fixed set of levels.
3. **Code**: write each level as a binary number and send it as on/off pulses.

At the receiver, the numbers are decoded back into voltage levels and smoothed into the analog wave. Telephone networks, CDs and digital radio all use this idea.

### Radio teletype and data

- **RTTY (radio teletype)** sends text by shifting between two frequencies for 1 and 0. Done directly on the carrier it is **FSK** (emission **F1B**); done with audio tones fed into an SSB or FM transmitter it is **AFSK** (emission **F2B**).
- **Packet radio** sends data in small packets (protocol AX.25), and was used for early computer-to-computer links over amateur radio and on some amateur satellites.

### Facsimile (fax)

Fax was the first practical way to send images, dating back to the 1920s–30s. It sends a still picture line by line.

How a classic fax transmitter works:

- The picture is wrapped round a **drum** turned at a precise speed by a synchronous motor (horizontal scanning).
- A small spot of light shines on the picture, and a **photocell** measures how much light is reflected from each point.
- The scanning head moves slowly along the drum (vertical scanning), so the whole picture is covered.
- The brightness readings modulate an **audio subcarrier**, which then modulates the radio transmitter.

Two ways to encode brightness:

- **AM subcarrier**: modulation level proportional to brightness (positive) or the reverse (negative). Used on VHF/microwave links and landlines.
- **FM subcarrier**: **black = 1500 Hz, white = 2300 Hz**, rising smoothly between. Used on **HF**, because FM copes far better with fading.

At the receiver, a **recorder** (drum-type or continuous roll, photographic or heat-sensitive paper) rebuilds the image. A fax system is defined by three standards: **drum speed**, **scanning density (paper feed rate)** and **modulation characteristics**. Sender and receiver must match.

Uses: weather charts, news photographs ("wire photos"), and cloud pictures from weather satellites. Emission codes: **A3C** and **F3C**.

### Television

A TV picture is a series of still images (frames) shown fast enough for the eye to see motion. Each frame is scanned as hundreds of horizontal lines. The signal carries:

- **Luminance**: brightness of each point,
- **Chrominance**: colour information,
- **Sync pulses**: telling the receiver when each line and frame starts, so the picture stays locked,
- plus a separate **sound** carrier.

Because it sends so much information so quickly, ordinary (**fast-scan**) TV needs several megahertz of bandwidth, about 6 MHz for a commercial channel. That is why it is only possible on UHF and higher amateur bands. Amateur fast-scan TV is emission **A3F**.

### Slow-scan TV (SSTV)

In 1958, a group of hams set out to send pictures over HF. The answer was to send a **still** picture slowly, over many seconds, as audio tones that fit in an ordinary **3 kHz** voice channel.

- **Transmitting**: a camera image is captured, stored as numbers in memory, and converted into a series of audio tones that represent brightness plus sync pulses. These tones go into the transceiver's microphone input. Because SSTV is a continuous full-power tone, the transmitter's power should be turned down so it does not overheat.
- **Receiving**: tune the SSB signal so it sounds natural, and feed the audio to a converter (today, usually a computer program), which turns the tones back into a picture on screen.

## Worked examples

**1. Bandwidth comparison.** SSTV fits in about **3 kHz**; a commercial TV channel needs about **6 MHz**, two thousand times more.

**2. Fax tones.** On HF fax, a mid-grey point sits about halfway between 1500 and 2300 Hz, around **1900 Hz**.

**3. Which emission?** Narrowband FM facsimile is **F3C**; AFSK RTTY is **F2B**.

## Real world and fun facts

- The International Space Station sometimes transmits SSTV pictures on 145.800 MHz FM. With a simple handheld and a phone app, students around the world have received images from space.
- The Indian Meteorological Department and navies worldwide have long used radio fax for weather maps at sea.
- Hams today use digital modes such as **FT8**, which can be decoded even when the signal is too weak to hear, letting low-power stations make contacts across the world.
- A CD samples music 44,100 times per second, because human hearing reaches about 20 kHz and you must sample at more than twice the highest frequency.

## Exam traps and memory tricks

> [!WARNING]
> - Digital: more tolerant of noise, error-checked, flexible. Analog: noise accumulates.
> - Pulse modulation is typically used in **radar**; PCM converts analog to digital.
> - HF fax uses an **FM subcarrier**: black 1500 Hz, white 2300 Hz, to fight fading.
> - Fax standards: drum speed, scanning density, modulation.
> - SSTV fits in a **3 kHz** channel; fast-scan TV needs about **6 MHz**, so UHF and above.
> - Emissions: A3C / F3C fax, A3F fast-scan TV, F1B / F2B RTTY.

## Quick check

1. Give one advantage and one disadvantage of digital signals.
2. What are the three steps of PCM?
3. What is the difference between F1B and F2B?
4. In HF fax, what tone represents white?
5. Why does HF fax use FM rather than AM for its subcarrier?
6. What three parameters define a fax standard?
7. Why can SSTV be sent on HF but fast-scan TV cannot?
8. What part of a TV signal keeps the picture locked in place?

<details markdown>
<summary>Answers</summary>

1. Noise tolerant / error correction; but can fail abruptly under heavy noise. 2. Sample, quantise, code. 3. F1B shifts the carrier directly (FSK); F2B uses audio tones into the transmitter (AFSK). 4. 2300 Hz. 5. FM resists the fading common on HF. 6. Drum speed, scanning density (feed rate), modulation characteristics. 7. SSTV needs only about 3 kHz; fast-scan needs several MHz. 8. The sync pulses.

</details>
