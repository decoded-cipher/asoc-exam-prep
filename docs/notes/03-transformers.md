---
title: "3. Transformers"
---

# Module 3: Transformers

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep03-transformers.mp3"></audio>

Podcast: [listen to episode 3](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep03-transformers.mp3) · [read the script](../podcast/scripts/ep03-transformers.md)

A transformer changes AC voltage up or down, with no moving parts, by using mutual inductance from Module 2. It also matches one circuit to another so power flows efficiently, which matters a lot between a transmitter and its antenna. Manual pages 27–30, plus General Grade extras on pages 94–96.

## The big idea: a gearbox for electricity

On a bicycle, a low gear gives you lots of turning force but low speed; a high gear gives speed but less force. Your leg power is the same either way. A transformer does the same trade with voltage and current: step the voltage up and the current goes down, step it down and the current goes up. The power going in equals the power coming out (apart from small losses).

$$
V_p \times I_p = V_s \times I_s
$$

## Concepts, step by step

### How it is built and why it works

A transformer has two coils of insulated wire wound on a shared iron core.

![Step-down transformer: more primary turns than secondary](images/03-1-step-down-transformer-more-primary-turns.png)

*The turns ratio sets the voltage ratio.*

The two coils never touch. AC in the primary makes a changing magnetic field in the core, and that field induces a voltage in every turn of the secondary. Fewer turns on the secondary means a lower voltage but a higher current.

- The **primary** winding connects to the AC supply.
- The **secondary** winding connects to the load.
- The two windings are not electrically connected. Energy crosses only through the magnetic field in the core.

AC in the primary makes a constantly changing magnetic field in the core. That changing field passes through the secondary and induces a voltage in it. This is **mutual inductance**.

A transformer **does not work on steady DC**. A steady current makes a steady field, and a steady field induces nothing. That fact, more than any other, is why the world's power grids run on AC.

### Turns ratio: the key formula

The voltage ratio equals the turns ratio. The current ratio is the other way up.

$$
\frac{V_s}{V_p} = \frac{N_s}{N_p} \qquad \frac{I_s}{I_p} = \frac{N_p}{N_s}
$$

- More turns on the secondary: **step-up** transformer, more voltage, less current.
- Fewer turns on the secondary: **step-down** transformer, less voltage, more current.
- Equal turns (1:1): an **isolation** transformer. Same voltage out, but electrically separated from the mains for safety.

### Types you should know

| Type | Where it is used | Core |
| --- | --- | --- |
| Power transformer | Power supplies, converting 230 V mains to lower voltages | Laminated silicon steel |
| Auto-transformer | A single winding with a tap; compact, cheap, efficient; voltage stabilisers and variacs | Laminated iron |
| Audio (AF) transformer | Coupling audio stages, roughly 100–5000 Hz in the manual | Laminated iron |
| IF transformer | Coupling the intermediate-frequency stages in a receiver, around 455 kHz | Ferrite |
| RF transformer | Coupling radio-frequency stages | Air, or powdered iron, because iron cores lose too much at RF |
| Instrument transformer | Safely measuring large voltages and currents |  |
| Three-phase transformer | Industrial and grid power |  |

The higher the frequency, the less iron you want in the core, because core losses climb steeply with frequency.

### Losses: where the missing power goes

Transformers can be over 95% efficient, but never 100%. The losses come in two families.

**Copper losses (load losses).** The windings have resistance, so current heats them (I²R). These grow as the load grows. Reduce them with thicker wire.

**Core losses (no-load losses).** These happen whenever the transformer is switched on, even with nothing connected.

- **Hysteresis loss**: the core's tiny magnetic domains flip back and forth 50 times a second (100 reversals), and that flipping wastes energy as heat, a bit like friction. The Greek word hysteresis means "lagging behind". Reduce it with **soft silicon steel**.
- **Eddy current loss**: the iron core is itself a conductor, so the changing field induces small whirlpools of current inside it, which heat the core. Reduce it by building the core from thin, insulated sheets called **laminations**, which break up the whirlpools.

Analogy for eddy currents: a solid block of iron is like a wide swimming pool where whirlpools form easily. Slicing it into thin insulated sheets is like dividing the pool into narrow lanes where no whirlpool can grow.

### Impedance matching

Impedance is the total opposition to AC (Module 4 explains it fully). Here is the rule that makes matching important:

> **Maximum power is transferred when the load impedance equals the source impedance.**

A transformer changes impedance by the **square** of its turns ratio:

$$
\frac{Z_p}{Z_s} = \left(\frac{N_p}{N_s}\right)^2 \qquad \frac{N_p}{N_s} = \sqrt{\frac{Z_p}{Z_s}}
$$

The high-voltage side, with more turns, is the high-impedance side. The low-voltage side is the low-impedance side.

In ham radio you meet this constantly. A transmitter is designed for 50 Ω; an antenna might be 300 Ω or 25 Ω. A matching transformer, a **balun**, or an **antenna tuner** sits between them so the power actually reaches the antenna instead of bouncing back.

## Worked examples

**1. Step up.** Primary 50 turns, secondary 1000 turns, 100 V in. Vs = 100 × 1000/50 = **2000 V**.

**2. Step down.** Primary 50 turns, secondary 5 turns, 100 V in. Vs = 100 × 5/50 = **10 V**.

**3. Currents.** A 230 V to 12 V transformer supplies 2 A on the secondary. Power out = 12 × 2 = 24 W. If it is ideal, power in is also 24 W, so primary current = 24/230 ≈ **0.104 A**. Lower voltage side, higher current.

**4. Impedance matching.** Match a 10,000 Ω source to a 400 Ω load. Impedance ratio = 10,000/400 = 25. Turns ratio = √25 = **5:1**. With 100 V on the primary, the secondary gives 20 V. Secondary current 20/400 = 0.05 A, primary current 100/10,000 = 0.01 A. Power is 1 W on both sides, which proves the match.

**5. Turns from voltages.** You need 12 V from 240 V and the primary has 1200 turns. Ns = 1200 × 12/240 = **60 turns**.

## Real world and fun facts

- In the 1880s, Thomas Edison backed DC power and Nikola Tesla and George Westinghouse backed AC. AC won largely because transformers make it easy to step voltage up for long-distance lines and back down for homes. This rivalry is remembered as the "War of the Currents".
- High-voltage lines carry power at hundreds of thousands of volts because for the same power, a higher voltage means a lower current, and losses go with current squared.
- The steady hum from a transformer or a street-pole transformer is the core physically flexing as it magnetises, at twice the mains frequency: 100 Hz in India.
- Old phone chargers were heavy because they had an iron-core transformer inside. Modern ones are tiny because they first chop the mains up to tens of kilohertz, where a very small ferrite transformer is enough.
- Most coax-fed HF dipoles use a 1:1 **balun** (balanced-to-unbalanced transformer) at the feed point.

## Exam traps and memory tricks

> [!WARNING]
> - Turns ratio is defined as Ns/Np in one part of the manual and Np:Ns in another. Read each question carefully. What always holds: voltage follows turns, current goes the opposite way.
> - Step-up means **more** secondary turns and a ratio **greater than 1** (taking Ns/Np).
> - Transformers work on AC only, through **mutual** induction.
> - Core losses: **hysteresis** (reduce with silicon steel) and **eddy currents** (reduce with laminations). Copper losses: I²R in the windings.
> - Eddy loss rises with the square of frequency and falls with thinner laminations.
> - Impedance ratio = (turns ratio)². So turns ratio = √(impedance ratio).
> - RF transformers use **air** or **powdered iron** cores; IF transformers use **ferrite**; power and audio transformers use **laminated iron**.

## Quick check

1. Why will a transformer not work on a steady DC supply?
2. A transformer has a 10:1 turns ratio (primary:secondary) and 230 V input. What is the output?
3. In that transformer, if the secondary current is 5 A, what is the primary current (ideal transformer)?
4. What is the purpose of laminating a transformer core?
5. Which loss is reduced by using silicon steel?
6. To match 200 Ω to 50 Ω, what turns ratio is needed?
7. What is special about an auto-transformer?
8. Why do RF transformers often have air cores?

<details markdown>
<summary>Answers</summary>

1. A steady current gives a steady field, and only a changing field induces voltage. 2. 23 V. 3. 0.5 A. 4. To cut eddy-current loss. 5. Hysteresis loss. 6. √(200/50) = √4 = 2:1. 7. It uses a single tapped winding for both primary and secondary. 8. Iron core losses become too large at radio frequencies.

</details>
