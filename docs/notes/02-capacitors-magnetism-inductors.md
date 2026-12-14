---
title: "2. Capacitors, magnetism and inductors"
---

# Module 2: Capacitors, magnetism and inductors

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep02-capacitors-magnetism-inductors.mp3"></audio>

Podcast: [listen to episode 2](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep02-capacitors-magnetism-inductors.mp3) · [read the script](../podcast/scripts/ep02-capacitors-magnetism-inductors.md)

Resistors only resist. Capacitors and inductors are more interesting: they **store energy**, one in an electric field and the other in a magnetic field. Every tuned circuit in a radio is built from these two parts. Manual pages 21–26.

## The big idea: a spring and a flywheel

|  | Capacitor | Inductor |
| --- | --- | --- |
| Stores energy in | An electric field between plates | A magnetic field around a coil |
| Mechanical cousin | A spring or a stretched rubber sheet | A heavy flywheel |
| Resists changes in | Voltage | Current |
| With DC (steady) | Blocks it once charged | Passes it freely (just wire) |
| With AC (changing) | Lets it through, more easily at high frequency | Opposes it, more strongly at high frequency |
| Unit | farad (F) | henry (H) |

Keep this table in mind. In Module 4, a capacitor and an inductor together become a resonant circuit, the thing that lets a radio pick one station out of thousands.

## Capacitors

### What a capacitor is

A capacitor is two conducting plates separated by an insulator called the **dielectric**. Connect it to a battery and electrons pile up on one plate and leave the other. One plate becomes negative, the other positive, and charging stops when the capacitor's voltage equals the battery's.

![Parallel-plate capacitor and what sets its capacitance](images/02-1-parallel-plate-capacitor-and-what-sets.png)

*A capacitor stores charge on two plates kept apart by an insulator.*

The battery pulls electrons off one plate and piles them on the other. The insulator between them stops the charge crossing, so it stays stored until you give it a path.

Analogy: picture a pipe with a stretchy rubber sheet across it. Water pushes the sheet and it bulges, so water moves for a moment, then stops when the sheet's push-back equals the pump pressure. No water actually crosses the sheet. That is why a capacitor **blocks DC**. But if the pump keeps reversing (AC), the sheet keeps flexing back and forth, and water sloshes to and fro. That is why a capacitor **passes AC**.

The old name for a capacitor is a **condenser**, and you will still see it in older books and exam papers.

### Capacitance

Capacitance is how much charge a capacitor stores per volt: Q = C × V. The unit is the farad, which is enormous, so in practice you see:

- microfarad (µF) = one millionth of a farad
- nanofarad (nF) = one thousand-millionth
- picofarad (pF) = one million-millionth, common in radio circuits

Capacitance grows with plate area, shrinks as the plates move apart, and depends on the dielectric:

$$
C = \frac{K \times A}{d}
$$

K is the dielectric constant, A is plate area and d is the gap. Bigger plates, a thinner gap, or a better dielectric all give more capacitance.

### Types of capacitor

**Fixed** capacitors are named after their dielectric: paper, mica (very stable, good for RF), ceramic (small, cheap, everywhere), glass, vacuum or gas (for high-power transmitters), oil, and **electrolytic**. Electrolytics give large values in a small package but are **polarised**: fit one backwards and it can fail violently.

**Variable** capacitors change either the overlap of the plates or the gap between them. The **gang capacitor** is several variables on one shaft, which is what an old radio's tuning knob turned. A **trimmer** is a tiny variable set once with a screwdriver. Other types in the manual are split-stator, differential, and midget variables.

The manual's full list of variable capacitor types, in case one appears as an option:

- **Air dielectric** variables: metal vanes with air between them.
- **Straight-line capacitance (SLC)**: capacitance changes evenly as you turn the knob.
- **Straight-line wavelength (SLW)**: the tuned wavelength changes evenly as you turn.
- **Straight-line frequency (SLF)**: the tuned frequency changes evenly as you turn, so stations are spread evenly across the dial.
- **Multiple or gang**, **midget and micro**, **differential** and **split-stator** capacitors.

The "straight-line" names just describe how the plates are shaped, so that turning the knob changes one particular quantity at a steady rate.

### Series and parallel: the opposite of resistors

- **Parallel** capacitors simply add: C = C1 + C2 + … It is like making the plates bigger.
- **Series** capacitors combine like parallel resistors, so the total is smaller than the smallest: 1/C = 1/C1 + 1/C2 + … It is like making the dielectric thicker.

> [!TIP]
> Memory trick: capacitors do everything "backwards" compared with resistors.

## Magnetism

### Magnets and fields

A magnet has a north pole and a south pole. **Like poles repel, unlike poles attract.** Invisible lines of force run out of the north pole and back into the south pole. A freely hanging magnet lines up roughly north-south because the Earth is itself a giant magnet.

Fun fact: the end of a compass needle marked N is attracted to the Earth's geographic north, which means the Earth's magnetic pole up there is actually a magnetic **south** pole.

### Measuring magnetism

| Quantity | Meaning | SI (MKS) unit | Old CGS unit |
| --- | --- | --- | --- |
| Magnetic flux (Φ) | Total amount of field lines | weber (Wb) | maxwell (Mx); 1 Wb = 10⁸ Mx |
| Flux density (B) | Field lines per unit area, Φ/A | tesla (T) | gauss (G); 1 T = 10,000 G |
| Magnetomotive force (MMF) | The "push" that creates flux, N × I | ampere-turn |  |
| Reluctance | Opposition to flux, like resistance |  |  |

MMF and reluctance are the magnetic versions of voltage and resistance. Iron has low reluctance, so flux happily flows through it. Air has high reluctance.

### Permanent magnets

Permanent magnets keep their magnetism once magnetised. Four families: neodymium-iron-boron (NdFeB, the strongest), samarium-cobalt, Alnico (aluminium-nickel-cobalt), and ceramic or ferrite (cheap, the black fridge-magnet kind).

In electronics they are used in loudspeakers, headphones, moving-coil meters and magnetrons (the tube in your microwave oven, originally developed for radar).

### Electromagnets

Wrap wire around an iron core and pass a current, and you have a magnet you can switch on and off. Its strength rises with more turns and more current; reversing the current swaps the poles. Relays, electric bells, scrapyard cranes and MRI scanners all use electromagnets.

## Inductors

### What an inductor is

An inductor is simply a coil of wire. When current flows, it builds a magnetic field. When the current tries to change, the changing field induces a voltage in the coil that **pushes back against the change**. This is called **back EMF**, and the rule that it always opposes the change is **Lenz's law**.

Analogy: a heavy flywheel. It is hard to get spinning, and once spinning it is hard to stop. An inductor makes current "sluggish" in exactly this way.

You have seen this effect: pull the plug on a running motor or vacuum cleaner and you may see a small spark. The collapsing magnetic field is trying to keep the current going.

### Inductance

Inductance (L) is measured in henries (H); radio coils are usually microhenries (µH). Inductance increases with:

- **More turns** (inductance goes up with the square of the number of turns)
- **A magnetic core** with high permeability (iron or ferrite instead of air)
- **Larger cross-section** of the coil
- **Turns wound closer together**

### Self and mutual inductance

- **Self-inductance**: a coil inducing a voltage in itself when its own current changes.
- **Mutual inductance**: one coil's changing field inducing a voltage in a **neighbouring** coil. This is how transformers work (Module 3).

**Coefficient of coupling (k)** says how much of one coil's flux reaches the other. k = 1 means every line of flux links both coils (tight coupling). k = 0 means none does (coils far apart). Bringing coils closer, or putting them on a shared iron core, raises k.

## Worked examples

**1. Parallel capacitors.** 10 pF, 22 pF and 47 pF in parallel: C = 10 + 22 + 47 = **79 pF**.

**2. Series capacitors.** Two 100 pF capacitors in series: 1/C = 1/100 + 1/100 = 2/100, so C = **50 pF**. Equal capacitors in series halve.

**3. Charge stored.** A 100 µF capacitor at 12 V holds Q = C × V = 100 × 10⁻⁶ × 12 = **0.0012 coulomb**.

**4. Changing the gap.** If the plate spacing is doubled, C = KA/d gives **half** the capacitance.

**5. MMF.** A coil of 500 turns carries 2 A: MMF = N × I = **1000 ampere-turns**.

## Real world and fun facts

- Your phone's touchscreen is a grid of tiny capacitors. Your finger changes their capacitance, and that is how the screen knows where you touched.
- A camera flash charges a capacitor for a second or two, then dumps the energy into the flash tube in about a thousandth of a second.
- Large capacitors in old TVs and transmitter power supplies can hold a lethal charge long after switch-off. Hams always discharge them before touching.
- Wireless phone chargers and induction cooktops both run on mutual inductance: a coil in the base induces current in a coil in the phone, or eddy currents in the iron pan.
- A car's ignition coil uses a collapsing magnetic field to turn 12 V into the roughly 20,000 V or more needed to fire a spark plug.

## Exam traps and memory tricks

> [!WARNING]
> - Capacitance is **directly** proportional to plate area and **inversely** proportional to plate spacing.
> - Capacitors in series give **less** than the smallest one. Capacitors in parallel **add**.
> - 1 weber = 10⁸ maxwell (the manual misprints this as 10). Flux density: tesla (MKS), gauss (CGS).
> - MMF = N × I, in ampere-turns. Reluctance is opposition to magnetic flux.
> - An inductor opposes a **change** in current; a capacitor opposes a **change** in voltage.
> - Transformers work on **mutual** inductance.
> - Coupling coefficient k runs from 0 to 1. k = 1 is maximum (unity) coupling.

## Quick check

1. Which component blocks DC but lets AC through?
2. Three 30 pF capacitors in series give what total?
3. Name the capacitor type that is polarised and must be fitted the right way round.
4. What is the SI unit of magnetic flux, and what is the SI unit of flux density?
5. What happens to a coil's inductance if you put an iron core inside it?
6. State Lenz's law in one sentence.
7. Two coils are wound on the same iron core so all the flux links both. What is k?
8. What are the four main types of permanent magnet material?

<details markdown>
<summary>Answers</summary>

1. Capacitor. 2. 10 pF. 3. Electrolytic. 4. Weber; tesla. 5. It increases, because iron has much higher permeability than air. 6. An induced voltage always acts to oppose the change that produced it. 7. k = 1. 8. Neodymium-iron-boron, samarium-cobalt, Alnico, ceramic/ferrite.

</details>
