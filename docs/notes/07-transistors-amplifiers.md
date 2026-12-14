---
title: "7. Transistors and amplifiers"
---

# Module 7: Transistors and amplifiers

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep07-transistors-amplifiers.mp3"></audio>

Podcast: [listen to episode 7](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep07-transistors-amplifiers.mp3) · [read the script](../podcast/scripts/ep07-transistors-amplifiers.md)

A radio signal arriving at your antenna can be a millionth of a volt. A transistor lets a tiny signal control a much bigger current, so it can be made strong enough to drive a speaker or, in a transmitter, an antenna. This module covers how transistors work, the three ways to connect them, and the amplifier classes. Manual pages 50–58, plus General Grade pages 98–101.

## The big idea: a small hand opening a big gate

Picture an irrigation canal with a sluice gate. A farmer turning a small wheel can control a huge flow of water. The farmer's effort is tiny; the water flow is large; but the flow follows exactly what the farmer does.

A transistor is that gate. A small current into the **base** controls a large current flowing from **collector** to **emitter**. Wiggle the base current with a weak signal and the big current wiggles the same way, only much larger. That is **amplification**.

The word "transistor" comes from **trans**fer res**istor**. It was invented in 1947 at Bell Labs by John Bardeen, Walter Brattain and William Shockley, who shared the 1956 Nobel Prize for it.

## Concepts, step by step

### What is inside

A bipolar transistor is a sandwich of three semiconductor layers, which means two PN junctions back to back.

- **NPN**: a thin P layer between two N layers.
- **PNP**: a thin N layer between two P layers.

| Part | Job | Doping | Size |
| --- | --- | --- | --- |
| Emitter | Sends (emits) carriers into the base | **Heavily** doped | Medium |
| Base | Thin control layer in the middle | **Lightly** doped, very thin | Thinnest |
| Collector | Collects the carriers | Moderately doped | Largest, to shed heat |

In the symbol, the arrow is always on the emitter and points the way conventional current flows, from P to N. For NPN it points **out**; for PNP it points **in**.

> [!TIP]
> Memory trick: NPN = "**N**ot **P**ointing i**N**". PNP = "**P**oints i**N** **P**roudly".

### How it amplifies

To work as an amplifier, the transistor must be **biased** correctly:

- the **base-emitter** junction is **forward biased** (switched on),
- the **collector-base** junction is **reverse biased**.

In an NPN transistor, electrons pour from the emitter into the base. Because the base is so thin and lightly doped, fewer than 5% of them meet a hole and recombine; these make up the small **base current**. The other 95% or more are swept straight through into the collector by its strong positive voltage, forming the large **collector current**. In a PNP transistor the same thing happens with holes and all the polarities reversed.

### Biasing methods (General Grade)

Biasing means setting a small steady DC current through the transistor before any signal arrives. This sets the **operating point** (also called the Q point), the resting position from which the signal swings up and down. Think of a seesaw set level before children climb on, so it can move both ways.

The General syllabus asks for the main methods:

| Method | How it is wired | Good and bad |
| --- | --- | --- |
| **Fixed bias** (base bias) | One resistor from the supply to the base | Simplest, but the operating point drifts badly with temperature and from one transistor to another |
| **Collector-to-base bias** (collector feedback) | The base resistor goes to the collector instead of the supply | Self-correcting: if collector current rises, collector voltage falls and reduces the base current |
| **Voltage-divider bias** (potential divider or self bias) | Two resistors form a divider that holds the base at a fixed voltage, plus a resistor in the emitter lead | The most stable and the most widely used |

Why stability matters: a transistor's current rises as it warms, which warms it further. Unchecked, this **thermal runaway** can destroy it. The emitter resistor in voltage-divider bias acts like a brake against this.

The currents always add up:

$$
I_E = I_B + I_C
$$

Two numbers describe the gain:

- **Alpha (α)** = Ic/Ie, the fraction of emitter current that reaches the collector. Always just under 1 (about 0.95–0.99).
- **Beta (β)** = Ic/Ib, the current gain from base to collector. Typically 20 to 500.

$$
\beta = \frac{\alpha}{1 - \alpha}
$$

As alpha gets closer to 1, beta shoots up towards infinity.

### Amplifier or switch

A transistor has three operating regions:

- **Cut-off**: no base current, so no collector current. The switch is off.
- **Active**: collector current follows base current. This is where it amplifies.
- **Saturation**: fully on, collector current as large as the circuit allows. The switch is on.

Computers use transistors as switches (digital, on or off). Radios use them mostly as amplifiers (analog, following the signal smoothly).

### Three ways to connect it

A transistor has three legs, so one leg must be shared between input and output. Which one is shared gives the circuit its name.

|  | Common emitter (CE) | Common base (CB) | Common collector (CC), emitter follower |
| --- | --- | --- | --- |
| Input applied to | Base | Emitter | Base |
| Output taken from | Collector | Collector | Emitter |
| Current gain | High (β) | Below 1 (α) | High |
| Voltage gain | High | High | About 1 |
| Power gain | **Highest** | Medium | Low |
| Input impedance | Medium | **Low** | **High** |
| Output impedance | Medium-high | High | **Low** |
| Phase of output | **Inverted (180°)** | In phase | In phase |
| Typical use | Most general amplifiers (90–95% of uses) | RF amplifiers, good at high frequencies | Buffers and impedance matching |
| Valve equivalent | Grounded cathode | Grounded grid | Cathode follower |

The emitter follower is like a power assistant: it copies the voltage at its input but can supply much more current, so a weak source can drive a heavy load without being dragged down.

### Amplifier classes

The class says how much of each input cycle the transistor (or valve) actually conducts. More conduction means a more faithful copy but more wasted heat.

| Class | Conducts for | Distortion | Efficiency | Typical use |
| --- | --- | --- | --- | --- |
| A | The whole cycle (360°) | Lowest | Lowest | Small-signal and hi-fi audio stages, buffers |
| AB | More than half, less than all | Low | Medium | SSB linear amplifiers, audio output stages |
| B | Exactly half (180°) | High on its own, fine in push-pull | About 50% in the manual (theory allows up to 78.5%) | Push-pull audio output |
| C | Less than half | Very high | **85–90%** | RF power amplifiers for CW and FM |

Class C is never used for audio, because chopping off most of the waveform destroys it. In an RF transmitter, though, a tuned circuit after the amplifier "rings" and restores a clean sine wave, a bit like a bell that keeps ringing smoothly after a sharp strike.

**Push-pull**: two transistors in class B, each handling one half of the wave. One pushes while the other pulls, and an output transformer stitches the halves back together. Efficiency around 80%. Public address amplifiers are a classic example.

For SSB voice, the final amplifier must be **linear** (class A or AB) so the speech is not distorted. For CW and FM, where only the frequency or on/off timing matters, class C is fine.

![Amplifier classes A, AB, B and C: the bold part of each wave is when the device conducts](images/07-1-amplifier-classes-a-ab-b-and-c-the-bold.png)

*Each amplifier class conducts for a different part of the wave.*

The dashed line is the bias point. Moving it up means the device rests switched off for more of each cycle: less wasted heat, but a less faithful copy.

### Types of distortion

- **Harmonic (non-linear) distortion**: the amplifier is not a perfect straight line, so it adds harmonics (multiples of the input frequency).
- **Frequency distortion**: some frequencies are amplified more than others, changing the tone.
- **Phase distortion**: different frequencies are delayed by different amounts. The ear barely notices this in audio.

### A word on valves

Before transistors, amplifiers used vacuum tubes (valves). In a triode the signal goes to the **grid**, which controls the electron flow from cathode to anode (plate). Valves are still used in some high-power amateur linear amplifiers because they tolerate abuse well.

## Worked examples

**1. Beta.** A transistor has β = 100 and a base current of 50 µA. Collector current = 100 × 50 µA = **5 mA**. Emitter current = 5 + 0.05 = **5.05 mA**.

**2. Alpha from beta.** β = 99. α = β/(β + 1) = 99/100 = **0.99**.

**3. Which configuration?** You need an amplifier with high input impedance and low output impedance to feed a long cable. Answer: **common collector (emitter follower)**.

**4. Which class?** You want maximum efficiency in a CW transmitter's final stage. Answer: **class C**.

## Real world and fun facts

- The first "transistor radios" in the 1950s were such a novelty that "transistor" became a nickname for a portable radio in India for decades.
- A modern smartphone processor contains over ten billion transistors, each far smaller than a virus.
- Many hams still run valve linear amplifiers on HF, which glow orange in the dark.
- The "80% efficiency" of a push-pull amplifier matters: a 100 W amplifier at 50% efficiency must get rid of 100 W of heat, while at 80% only 25 W.

## Exam traps and memory tricks

> [!WARNING]
> - For amplification: **base-emitter forward, collector-base reverse**.
> - The **emitter** is the most heavily doped; the **base** is thin and lightly doped.
> - Majority carriers in NPN are **electrons**; in an NPN, electrons flow from emitter to collector.
> - β = Ic/Ib (20–500); α = Ic/Ie (just under 1).
> - Common emitter output is **180° out of phase**; it gives the highest power gain.
> - Common collector = emitter follower: high input, low output impedance, voltage gain about 1.
> - Class C is **not** used for audio because of distortion; it is the most efficient.
> - In a triode, the signal goes to the **grid**.

## Quick check

1. Name the three terminals of a bipolar transistor.
2. In which direction does the emitter arrow point on an NPN symbol?
3. Which junction is forward biased when a transistor amplifies?
4. If Ib = 20 µA and β = 150, what is Ic?
5. Which configuration inverts the signal?
6. Which configuration is called the emitter follower, and what is it good for?
7. Rank classes A, B and C from most to least efficient.
8. Why must an SSB final amplifier be linear?

<details markdown>
<summary>Answers</summary>

1. Emitter, base, collector. 2. Outwards. 3. Base-emitter. 4. 3 mA. 5. Common emitter. 6. Common collector; buffering and impedance matching (high input, low output impedance). 7. C, B, A. 8. Otherwise the voice signal is distorted and spreads into neighbouring frequencies.

</details>
