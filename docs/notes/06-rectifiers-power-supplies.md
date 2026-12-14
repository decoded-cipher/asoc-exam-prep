---
title: "6. Rectifiers and power supplies"
---

# Module 6: Rectifiers and power supplies

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep06-rectifiers-power-supplies.mp3"></audio>

Podcast: [listen to episode 6](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep06-rectifiers-power-supplies.mp3) · [read the script](../podcast/scripts/ep06-rectifiers-power-supplies.md)

Your wall socket gives 230 V AC, but radios need low-voltage, rock-steady DC. A power supply does the conversion in four stages: transformer, rectifier, filter and regulator. Manual pages 43–49, plus General Grade page 102.

## The big idea: from a hand pump to a steady tap

Imagine filling a bucket with a hand pump. Water comes out in spurts. Put a tank between pump and tap and the tank smooths the spurts into a steady flow. Add an overflow pipe to keep the tank level exactly constant, and the tap flows perfectly evenly whatever you do with the pump.

| Stage | What it does | Water version |
| --- | --- | --- |
| Transformer | Steps 230 V AC down to the level needed, and isolates you from the mains | Choosing the right size pump |
| Rectifier (diodes) | Turns AC into one-directional, pulsing DC | One-way valves so water only flows forward |
| Filter (capacitor, choke) | Smooths the pulses into nearly steady DC | The storage tank |
| Regulator | Holds the output voltage constant despite changes | The overflow that keeps the level fixed |

Without the regulator, the supply is called **unregulated**. With it, **regulated**.

## Concepts, step by step

![Regulated power supply block diagram with the waveform after each stage](images/06-1-regulated-power-supply-block-diagram.png)

*A power supply turns 230 V AC into steady DC in four steps.*

Read it left to right: each block fixes one problem with the waveform it receives. An unregulated supply simply stops after the filter.

### Half-wave rectifier

One diode in series with the load. On each positive half-cycle the diode is forward biased and conducts. On each negative half-cycle it is reverse biased and blocks. The output is a series of positive humps with gaps between them: **pulsating DC**.

- Uses only half of each cycle, so output is low and wasteful. Efficiency is at most **40.6%**.
- The ripple repeats at the **mains frequency, 50 Hz**, which is hard to filter.
- Advantage: simple, one diode, no centre-tapped transformer.

### Full-wave (centre-tap) rectifier

Two diodes and a transformer whose secondary has a **centre tap**. On one half-cycle the top diode conducts, on the next the bottom one does. Current flows through the load in the same direction on both halves.

- Uses the whole cycle. Efficiency up to **81.2%**, double the half-wave.
- Ripple is at **twice the mains frequency (100 Hz)**, which is easier to smooth.
- Needs a centre-tapped transformer, and each half of the secondary only works half the time.

### Bridge rectifier

Four diodes arranged in a diamond. On one half-cycle, two opposite diodes conduct (say D1 and D3); on the other half, the other pair (D2 and D4). Either way, current goes through the load in the same direction.

- Full-wave output without a centre tap.
- For the same transformer, roughly twice the output voltage of a centre-tap circuit.
- Drawback: current passes through **two** diodes at a time, so you lose about 1.4 V instead of 0.7 V, which matters at low voltages. You also need four diodes.

Bridge rectifiers come as a single four-legged package and are in almost every mains-powered gadget.

### Filters: smoothing the ripple

- **Capacitor input filter**: a large capacitor (usually electrolytic, hundreds or thousands of µF) across the output. It charges up to the peak on each hump and feeds the load in between, filling in the gaps. The remaining small wobble is called **ripple**.
- **Choke input filter**: an inductor (choke) in series first. It resists changes in current and smooths the flow.
- **Pi filter (C-L-C)**: capacitor, choke, capacitor, shaped like the Greek letter π. Very smooth output.

A **bleeder resistor** across the output drains the capacitors when the supply is switched off, for safety, and can double as a voltage divider to give several output voltages.

With a capacitor filter and little or no load, the output rises towards the **peak** of the AC, not the RMS. So a 12 V RMS winding can give about 17 V DC off-load. Filter capacitors must be rated for that peak.

### Why we need regulation

An unregulated supply's output changes when:

- the **load** changes (more current means more voltage dropped inside the supply),
- the **mains voltage** goes up or down,
- the **temperature** changes.

For a receiver or the oscillator in a transmitter, a drifting supply means drifting frequency ("chirp") and distortion.

**Percent regulation** measures how much the output sags under load. Lower is better:

$$
\%\ \text{regulation} = 100 \times \frac{E_{no\ load} - E_{full\ load}}{E_{full\ load}}
$$

### Types of regulator

- **Zener diode regulator**: a Zener diode connected **reverse biased** (cathode to positive) across the output with a series resistor. It holds a fixed voltage, like a pressure-relief valve. Simple, but only for small currents.
- **Linear series regulator**: a transistor in series with the load acts like a self-adjusting resistor, controlled by a feedback amplifier that compares the output with a reference. Very clean, low noise, but wastes the extra voltage as heat.
- **Three-terminal IC regulator**: a whole linear regulator in one chip with input, output and ground pins. Many include thermal shutdown and current limiting, making them nearly foolproof. Positive and negative versions exist. The 7805 (5 V) and 7812 (12 V) are classic examples.
- **Switching regulator (SMPS)**: switches a transistor on and off very fast and varies the on-time to control the output. Much more efficient, smaller and lighter, but can produce radio noise if poorly designed, which hams notice as hash on the bands.

## Worked examples

**1. Ripple frequency.** A full-wave rectifier on 50 Hz mains: ripple is **100 Hz**. A half-wave: **50 Hz**.

**2. Off-load DC.** A 12 V RMS secondary feeds a bridge and capacitor. Peak = 12 × 1.414 ≈ 17 V. Minus two diode drops (about 1.4 V) gives roughly **15.6 V DC** with no load.

**3. Regulation.** A supply gives 15 V with no load and 13.8 V at full load. Regulation = 100 × (15 − 13.8)/13.8 ≈ **8.7%**.

**4. Zener current.** A 12 V Zener with a 100 Ω series resistor fed from 18 V and no load. The resistor drops 18 − 12 = 6 V, so current = 6/100 = **60 mA** flows through the Zener.

## Real world and fun facts

- Most amateur transceivers run from **13.8 V DC**, the voltage a car's charging system puts on a 12 V battery. So the same radio works at home on a mains supply and in a car.
- A typical 100 W HF rig draws around 20 A on transmit, so ham power supplies are often rated 25–30 A.
- The faint hum you hear on cheap audio equipment is often 100 Hz ripple getting through a poor filter.
- Your laptop charger is a switching supply. It is light because it runs its transformer at tens of kilohertz instead of 50 Hz.
- If you hear a buzzing noise every few kHz across the HF bands, a nearby cheap switching charger or LED bulb is a usual suspect.

## Exam traps and memory tricks

> [!WARNING]
> - Half-wave: **1 diode, 40.6%, ripple 50 Hz**. Full-wave: **2 diodes + centre tap, 81.2%, ripple 100 Hz**. Bridge: **4 diodes, no centre tap**.
> - In a bridge, **two** diodes conduct on each half-cycle.
> - A diode alone gives **pulsating DC**, not smooth DC.
> - Filters remove ripple; regulators hold voltage constant.
> - A Zener is used **reverse biased** for regulation.
> - Switching regulators are **more efficient** and **lighter** than linear ones.

## Quick check

1. Put the four stages of a regulated power supply in order.
2. Why is a full-wave rectifier's output easier to smooth than a half-wave's?
3. How many diodes conduct at once in a bridge rectifier?
4. What is the job of a bleeder resistor?
5. With a capacitor filter and no load, does the output approach the RMS or the peak voltage?
6. Name one advantage and one disadvantage of a switching regulator.
7. A supply drops from 14 V off-load to 12 V on full load. What is its percent regulation?
8. Which way round is a Zener diode connected in a regulator?

<details markdown>
<summary>Answers</summary>

1. Transformer, rectifier, filter, regulator. 2. Its ripple is at 100 Hz with no gaps, so the capacitor has less time to discharge. 3. Two. 4. To discharge the filter capacitors safely, and act as a voltage divider. 5. The peak. 6. More efficient and lighter; can create radio noise. 7. 100 × 2/12 ≈ 16.7%. 8. Reverse biased, cathode to positive.

</details>
