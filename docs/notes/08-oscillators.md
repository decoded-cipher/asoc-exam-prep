---
title: "8. Oscillators"
---

# Module 8: Oscillators

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep08-oscillators.mp3"></audio>

Podcast: [listen to episode 8](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep08-oscillators.mp3) · [read the script](../podcast/scripts/ep08-oscillators.md)

An oscillator makes a steady AC signal at a chosen frequency from a plain DC supply. Every transmitter starts with one, and every superhet receiver has at least one inside. Manual pages 59–61.

## The big idea: the howl of a microphone

You have heard a public-address system squeal when someone walks a microphone too close to a speaker. The mic picks up the speaker, the amplifier makes it louder, the speaker plays it back into the mic, and around it goes, building into a loud howl at one particular pitch.

That howl is an oscillator. An oscillator is simply **an amplifier whose output is fed back to its input, in step (in phase), strongly enough to keep itself going**. This is called **positive feedback**. In a PA system it is a nuisance; in a radio we do it on purpose, and we use a tuned circuit or crystal to choose the exact frequency.

## Concepts, step by step

### The two conditions for oscillation

For an oscillator to keep running:

1. **The feedback must be in phase** with the input. The total phase shift around the loop must be 360° (or 0°), so each trip round adds to the signal instead of cancelling it.
2. **The loop gain must be at least 1.** The amplifier must make up for all the energy lost on each trip round the loop.

These are called the **Barkhausen conditions**. With **negative** feedback (out of phase), the signal cancels itself and there is no oscillation. Negative feedback is used in amplifiers to make them stable.

Where does the first signal come from? Every component produces tiny random electrical noise. The oscillator amplifies the bit of noise at its tuned frequency, and within a fraction of a second it has grown into a steady signal.

![Oscillator as an amplifier with positive feedback](images/08-1-oscillator-as-an-amplifier-with-positive.png)

*An oscillator is an amplifier that feeds itself.*

Follow the loop: the amplifier's output splits, most goes out, and a little travels back round to its input in step with what is already there, so the signal keeps itself going.

### The LC tank circuit

Charge a capacitor and connect it across an inductor. The capacitor discharges through the coil, building a magnetic field. When the capacitor is empty, the field collapses and its induced current charges the capacitor again, but the other way round. Then the whole thing repeats in reverse. Energy sloshes between the capacitor's electric field and the coil's magnetic field at the circuit's resonant frequency (Module 4).

Analogy: a pendulum. Energy swaps between height (potential) and speed (kinetic) on every swing.

On its own, the tank's oscillations die away (they are **damped**) because some energy is lost as heat in resistance and some is radiated away. An amplifier with positive feedback gives the tank a small push at the right moment on each cycle, producing **undamped**, continuous oscillations. Like a clock's mechanism giving a pendulum a nudge on each swing.

### Hartley and Colpitts oscillators

Both are LC oscillators. They differ in how they tap off the feedback.

|  | Hartley | Colpitts |
| --- | --- | --- |
| Feedback taken from | A tap on the **coil** | The junction of **two capacitors** |
| Type of coupling | Electromagnetic (inductive) | Electrostatic (capacitive) |
| How to remember | **H**artley has a tapped **H**enry (coil) | **C**olpitts has split **C**apacitors |
| Frequency set by | L and C of the tank | L and the two capacitors |

In the Colpitts, the two capacitors act as an AC voltage divider. The manual notes that the smaller C1 is, the more feedback you get.

An **RF choke (RFC)** in these circuits lets the DC supply in but stops the RF energy from leaking out into the power supply.

**RC oscillators** use resistors and capacitors instead of a coil, and are common at audio frequencies.

### Crystal oscillators

Some crystals, notably **quartz**, **Rochelle salt** and **tourmaline**, show the **piezoelectric effect**:

- squeeze them and they produce a voltage,
- apply a voltage and they flex.

A thin slice of quartz vibrates mechanically at one precise frequency set by its thickness and the way it is cut, just as a tuning fork rings at one note. Put it in an oscillator circuit and it locks the frequency to its own natural vibration.

Why crystals are prized:

- **Very high frequency stability**, the best of any oscillator.
- **Very high Q**, around 10,000 against about 100 for an ordinary LC tank.

Their drawbacks:

- The frequency is **fixed**, set by the crystal; you need a different crystal for each frequency.
- They suit **low-power** circuits only; too much current can crack the crystal.

Quartz is used because it is cheap, plentiful and very stable.

### Keeping an oscillator stable

An oscillator that drifts makes your signal wander off frequency, which is unpleasant for listeners and can take you out of the amateur band. Oscillators drift because of:

- **Temperature** changes, which alter component values. Use stable parts and keep them away from heat.
- **Supply voltage** changes. Feed the oscillator from a **regulated** supply.
- **Load** changes from later stages. Put a **buffer amplifier** after the oscillator (Module 11).
- **Mechanical vibration**. Build it solidly.

A stable oscillator gives your transmitter a clean, steady note. A poor one causes **chirp**, a slight change in frequency each time you key.

## Worked examples

**1. Which oscillator?** A circuit with a tapped inductor providing the feedback is a **Hartley**. One with a capacitive voltage divider is a **Colpitts**.

**2. Most stable.** Among RC, Hartley, Colpitts and crystal oscillators, the **crystal** is the most stable.

**3. Tank frequency.** An oscillator tank uses L = 2.5 µH and C = 100 pF. LC = 250; f² = 25330/250 = 101.3; f ≈ **10.07 MHz**, which is in the 30 m amateur band area.

## Real world and fun facts

- Most quartz watches use a crystal at 32,768 Hz. That number is 2¹⁵, so the watch's chip halves it 15 times to get exactly one pulse per second.
- Every computer and phone has a crystal "clock" setting the pace at which the processor works.
- Old hams kept boxes of crystals, one for each frequency they wanted. Modern transceivers use a single crystal reference and a **frequency synthesiser** that digitally generates any frequency from it.
- The most accurate clocks in the world, atomic clocks, are oscillators locked to the vibration of atoms. India's official time is kept by the National Physical Laboratory in New Delhi using such clocks.

## Exam traps and memory tricks

> [!WARNING]
> - An oscillator is an amplifier with **positive** feedback.
> - Oscillators make **constant-amplitude** waves (the manual's answer to "radio waves of constant amplitude can be generated with").
> - Hartley = **tapped coil**; Colpitts = **tapped capacitors**.
> - Crystal: **highest stability**, Q about 10,000, but **fixed frequency** and **low power**.
> - Piezoelectric materials: quartz, Rochelle salt, tourmaline.
> - An LC tank's oscillations are **damped** by losses; feedback makes them **undamped**.
> - Use a **regulated** supply and a **buffer** to stop drift and chirp.

## Quick check

1. What kind of feedback does an oscillator need?
2. State the two conditions for oscillation.
3. Why do oscillations in a plain LC tank die away?
4. In which oscillator is the feedback taken from a tapped coil?
5. What is the piezoelectric effect?
6. Give one advantage and one disadvantage of a crystal oscillator.
7. What is the purpose of an RF choke in an oscillator circuit?
8. Name two things that make an oscillator drift.

<details markdown>
<summary>Answers</summary>

1. Positive feedback. 2. Feedback in phase (360° loop) and loop gain at least 1. 3. Energy is lost as heat in resistance and by radiation. 4. Hartley. 5. Some crystals produce a voltage when squeezed and flex when a voltage is applied. 6. Very stable, but fixed frequency (or low power only). 7. To pass DC from the supply while blocking RF from escaping into it. 8. Any two of temperature, supply voltage, load changes and vibration.

</details>
