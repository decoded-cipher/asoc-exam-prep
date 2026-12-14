---
title: "5. Semiconductors and diodes"
---

# Module 5: Semiconductors and diodes

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep05-semiconductors-diodes.mp3"></audio>

Podcast: [listen to episode 5](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep05-semiconductors-diodes.mp3) · [read the script](../podcast/scripts/ep05-semiconductors-diodes.md)

Semiconductors are the reason a full HF transceiver fits in a lunchbox instead of a cupboard. This module explains what a semiconductor is, how adding impurities makes N-type and P-type material, and how joining the two creates the **diode**, a one-way valve for current. Manual pages 38–42, plus General Grade pages 97–98.

## The big idea: a one-way valve

A bicycle tyre valve lets air in but not out. A **diode** does the same for electric current: it conducts easily in one direction and almost not at all in the other. That one simple behaviour lets us turn AC into DC (Module 6), pull audio out of a radio signal (Module 10) and protect circuits from wrong battery connections.

## Concepts, step by step

### Conductors, insulators and semiconductors

Think of electrons needing to jump over a wall to become free and carry current.

- In a **conductor** (copper), there is effectively no wall. Plenty of electrons are already free.
- In an **insulator** (glass), the wall is very high. Almost no electron can get over it.
- In a **semiconductor** (silicon, germanium), the wall is low. At room temperature a few electrons get enough heat energy to hop over, so it conducts a little.

This leads to a surprising fact: heating a semiconductor **lowers** its resistance, because heat frees more electrons. Heating a metal **raises** its resistance. At absolute zero (0 K, −273°C), a pure semiconductor behaves as a perfect insulator.

Silicon and germanium are **elemental** semiconductors (one element). **Compound** semiconductors, such as gallium arsenide (GaAs), combine two or more elements and are used in LEDs and microwave devices.

### Electrons and holes

Silicon has four outer electrons, and in a crystal each atom shares them with four neighbours in tight **covalent bonds**. When heat knocks an electron loose, it leaves a gap called a **hole**. A neighbouring electron can hop into the hole, which moves the hole backwards. Holes behave like positive charges moving the opposite way to electrons.

Analogy: a row of cinema seats with one empty seat. Each person shifts one seat left to fill the gap, and the empty seat appears to travel right. Nobody walked right, but the gap did.

In a pure (**intrinsic**) semiconductor, every freed electron leaves exactly one hole, so the numbers of electrons and holes are equal.

### Doping: making N-type and P-type

Pure silicon conducts too poorly to be useful. Adding a tiny trace of another element, less than one atom in a million, changes everything. This is called **doping**, and the result is an **extrinsic** semiconductor.

|  | N-type | P-type |
| --- | --- | --- |
| Impurity added | Group V elements with 5 outer electrons: phosphorus, arsenic, antimony, bismuth | Group III elements with 3 outer electrons: boron, aluminium, gallium, indium |
| Name of impurity | Donor (donates an extra electron) | Acceptor (accepts an electron, creating a hole) |
| Majority carriers | Electrons (negative) | Holes (positive) |
| Minority carriers | Holes | Electrons |

> [!TIP]
> Memory trick: **N** for **N**egative carriers (electrons) and fiv**e** has an extra; **P** for **P**ositive carriers (holes) and three is short of four.

Note that both types are electrically neutral overall. "N" and "P" describe which carrier does most of the work, not a net charge.

### The PN junction

Make one crystal with P-type at one end and N-type at the other. Near the boundary, free electrons from the N side wander across and fill holes on the P side. This leaves a thin zone with no free carriers at all, called the **depletion region**. It contains only fixed (immobile) charged atoms: negative ions on the P side and positive ions on the N side.

Those fixed charges create a small built-in voltage across the junction, the **barrier potential**:

- about **0.6–0.7 V** for silicon
- about **0.2–0.3 V** for germanium

Analogy: a speed bump. Current cannot flow until it is pushed hard enough to get over the bump.

### Forward and reverse bias

**Forward bias**: connect the battery's positive terminal to the P side and negative to the N side. The battery pushes carriers toward the junction, the depletion region **narrows**, and once the voltage passes the barrier (about 0.7 V for silicon) current flows freely.

**Reverse bias**: connect positive to the N side. The battery pulls carriers away from the junction, the depletion region **widens**, and almost no current flows. Only a tiny **leakage current** (well under a microamp for small silicon diodes) trickles through, carried by the few minority carriers. Leakage rises with temperature and is much higher in germanium.

Push the reverse voltage too far and the junction **breaks down**, letting a large current through that can destroy the diode. The maximum safe reverse voltage is the **Peak Inverse Voltage (PIV)** rating. Silicon rectifier diodes come in ratings such as 50, 100, 200, 400 and 800 V.

![PN junction under forward and reverse bias, with the diode symbol](images/05-1-pn-junction-under-forward-and-reverse.png)

*Forward bias narrows the barrier; reverse bias widens it.*

The battery's long plate is its positive side. Positive to P opens the gate; positive to N slams it shut. The symbol's arrow points the way current flows when the gate is open.

### The diode symbol

The symbol is an arrow pointing at a bar.

- The **arrow** side is the **anode**, the P-type material.
- The **bar** side is the **cathode**, the N-type material. On a real diode it is marked by a painted band.
- Conventional current flows in the direction the arrow points, when forward biased.

> [!TIP]
> Memory trick: the bar is "**N**ot pointing", so it is **N**-type.

### Other diodes worth knowing

- **Zener diode**: designed to break down at a precise reverse voltage and survive it. Used reverse biased to hold a voltage steady (Module 6).
- **LED (light-emitting diode)**: gives off light when forward biased. Forward voltage is a few volts, depending on colour.
- **Point-contact diode**: a tiny contact area means very low junction capacitance, so it works at high radio frequencies. A PN junction acts like a small capacitor (two conducting regions with a thin insulating gap), which limits how fast ordinary diodes can switch.
- **Varactor (varicap)**: uses that junction capacitance on purpose. Changing the reverse voltage changes the capacitance, so it can tune a radio electronically.

## Worked examples

**1. Current through a diode circuit.** A 5 V battery, a silicon diode (forward biased) and a 1 kΩ resistor in series. The diode takes about 0.7 V, leaving 4.3 V across the resistor. I = 4.3/1000 = **4.3 mA**.

**2. Reverse the battery.** Same circuit, battery reversed. The diode is reverse biased and only leakage flows, so current is essentially **zero**. The full 5 V appears across the diode.

**3. Identify the type.** Silicon is doped with arsenic. Arsenic is group V, so it donates electrons: **N-type**, majority carriers electrons.

## Real world and fun facts

- In the 1890s, the Indian scientist **Jagadish Chandra Bose** used a galena (lead sulphide) crystal to detect microwaves, one of the first uses of a semiconductor junction. He was granted a US patent for this detector in 1904.
- Early "crystal sets" were radios with no battery at all: a crystal and a fine wire called a "cat's whisker" acted as the diode detector, powered only by the radio signal itself.
- The chips in your phone contain billions of tiny silicon junctions.
- LEDs are far more efficient than filament bulbs because they turn energy straight into light instead of heating a wire until it glows.
- Solar panels are large PN junctions working in reverse: light knocks electrons free and the junction sweeps them out as current.

## Exam traps and memory tricks

> [!WARNING]
> - Semiconductor resistance **falls** with temperature; metal resistance **rises**.
> - A pure semiconductor at **0 K** is an **insulator**.
> - N-type dopants: **P, As, Sb** (group V). P-type dopants: **B, Al, Ga, In** (group III). "Phosphorus makes N-type" catches many people, because P sounds like P-type.
> - Holes are **missing electrons**, not protons.
> - The depletion layer contains **immobile ions**, created by **diffusion** of carriers.
> - Forward bias **reduces** the barrier width; reverse bias **increases** it.
> - Reverse current is due to **minority carriers** (drift).
> - Silicon barrier about **0.7 V**, germanium about **0.3 V**.
> - A device that passes current one way but almost none when the battery is reversed is a **PN junction (diode)**.

## Quick check

1. Why does a semiconductor's resistance fall when it gets hotter?
2. Which type of semiconductor do you get by adding boron to silicon?
3. What are the majority carriers in N-type material?
4. What is in the depletion region?
5. Roughly what voltage must you apply to make a silicon diode conduct?
6. For forward bias, which side of the diode goes to the battery's positive terminal?
7. What does PIV stand for and why does it matter?
8. Which special diode is used to hold a voltage steady?

<details markdown>
<summary>Answers</summary>

1. Heat gives more electrons enough energy to break free and carry current. 2. P-type. 3. Electrons. 4. Fixed (immobile) ions and no free carriers. 5. About 0.6–0.7 V. 6. The P side (anode). 7. Peak Inverse Voltage, the highest reverse voltage the diode survives; exceed it and the diode breaks down. 8. Zener diode.

</details>
