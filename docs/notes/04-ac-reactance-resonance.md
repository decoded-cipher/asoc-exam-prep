---
title: "4. AC, reactance and resonance"
---

# Module 4: AC, reactance and resonance

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep04-ac-reactance-resonance.mp3"></audio>

Podcast: [listen to episode 4](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep04-ac-reactance-resonance.mp3) · [read the script](../podcast/scripts/ep04-ac-reactance-resonance.md)

Radio is AC: currents that swing back and forth millions of times a second. This module explains how AC is measured, how capacitors and inductors behave with it, and **resonance**, the single most important idea in radio. Resonance is how your receiver picks one station out of all the signals hitting its antenna. Manual pages 31–33.

## The big idea: pushing a swing

Push a child's swing at random moments and not much happens. Push it at exactly its natural rhythm and it swings higher and higher with very little effort. That natural rhythm is the swing's **resonant frequency**.

An inductor and a capacitor together behave like that swing. Energy sloshes back and forth between the capacitor's electric field and the inductor's magnetic field at one natural frequency. Feed in a signal at that frequency and the circuit responds strongly; feed in other frequencies and it barely reacts. Turning the tuning knob on a radio changes the capacitor (or inductor) and so changes which frequency the "swing" responds to.

## Concepts, step by step

### The sine wave

AC rises from zero to a positive peak, falls back through zero to a negative peak, and returns to zero. That is one **cycle**. Its shape is a smooth curve called a **sine wave**.

![Sine wave with its peak, RMS and period marked](images/04-1-sine-wave-with-its-peak-rms-and-period.png)

*Peak, RMS and one full cycle of a sine wave.*

The RMS line sits at 0.707 of the peak. That is the value meters show and the number we quote: India's 230 V mains actually peaks at about 325 V.

Picture a rider on a giant wheel. Plot their height above the axle against time and you draw a sine wave.

- **Frequency (f)**: cycles per second, in hertz (Hz). Indian mains is 50 Hz. The 40 m amateur band is about 7,000,000 Hz (7 MHz).
- **Period (T)**: time for one cycle. T = 1/f. At 50 Hz, T = 0.02 s.
- **Wavelength (λ)**: the distance a radio wave travels during one cycle. All radio waves travel at the speed of light, 300,000,000 m/s.

$$
\lambda\ (\text{metres}) = \frac{300}{f\ (\text{MHz})}
$$

This is why amateur bands are named in metres: 7 MHz is about 40 m, 14 MHz about 20 m, 144 MHz about 2 m.

### Peak, average and RMS

An AC voltage keeps changing, so which number do we quote?

| Value | Meaning | Relation to peak |
| --- | --- | --- |
| Peak | The highest point of the wave | 1 × peak |
| Peak-to-peak | From the top of the positive peak to the bottom of the negative peak | 2 × peak |
| Average (over half a cycle) | The arithmetic average of one half-cycle | 0.637 × peak |
| RMS (root mean square) | The DC voltage that would heat a resistor equally | 0.707 × peak |

RMS is the useful one, and it is what meters and labels show. The "230 V" of Indian mains is RMS. Its peak is about 230 ÷ 0.707 ≈ **325 V**, which is why mains shocks are worse than the number suggests.

### Phase

Phase describes where in its cycle a wave is at a given moment, measured in degrees (one cycle = 360°). Two waves that peak at the same moment are **in phase**. If one peaks a quarter cycle earlier, it **leads** by 90°.

Analogy: two runners on a circular track. If they run side by side they are in phase. If one is a quarter-lap ahead, it leads by 90°.

In each basic component, voltage and current have a fixed phase relationship:

- **Resistor**: voltage and current are **in phase**.
- **Inductor**: voltage **leads** current by 90° (the coil resists current changing, so current lags behind).
- **Capacitor**: current **leads** voltage by 90° (current must flow in first to build up the voltage).

> [!TIP]
> Memory trick: **CIVIL**. In a **C**apacitor, **I** comes before **V**; **V** comes before **I** in an inductor (**L**).

### Reactance

Capacitors and inductors oppose AC without turning energy into heat. They store it and give it back. This opposition is called **reactance (X)**, measured in ohms.

$$
X_L = 2\pi f L \qquad X_C = \frac{1}{2\pi f C}
$$

- **Inductive reactance** rises with frequency. A coil is a near short-circuit at DC and a big obstacle at high frequency. That is why an **RF choke** (a coil) lets DC through but blocks RF.
- **Capacitive reactance** falls with frequency. A capacitor is an open circuit at DC and a near short-circuit at high frequency. That is why capacitors are used to **bypass** RF to ground.

They behave as opposites, and that is the key to resonance.

### Impedance

Impedance (Z) is the total opposition to AC from resistance and reactance together, also in ohms. Because reactance is 90° out of step with resistance, you cannot just add them. They combine like the sides of a right-angled triangle:

$$
Z = \sqrt{R^2 + (X_L - X_C)^2}
$$

Ohm's law works for AC with Z in place of R: V = I × Z.

### Power factor

In AC circuits with reactance, current and voltage are not perfectly in step, so not all the current does useful work.

- **True power** (watts) is the power actually used.
- **Apparent power** is simply V × I.
- **Power factor** = true power ÷ apparent power = R/Z = cos φ, where φ is the phase angle. A pure resistor has power factor 1. A pure inductor or capacitor has power factor 0.

### Resonance

At one particular frequency, XL exactly equals XC. Since they act in opposite directions, they cancel out. This is the **resonant frequency**:

$$
f = \frac{1}{2\pi\sqrt{LC}}
$$

The manual's radio shortcut, worth memorising, uses MHz, microhenries and picofarads:

$$
L \times C = \frac{25330}{f^2}
$$

Bigger L or bigger C means a lower resonant frequency. Smaller values mean higher frequency.

**Series resonance** (L and C in series): the reactances cancel, impedance drops to a **minimum** (just the resistance), current is **maximum**. The circuit welcomes the resonant frequency. It is sometimes called an acceptor circuit.

**Parallel resonance** (L and C in parallel, often called a **tank circuit**): impedance rises to a **maximum** and current from the source is minimum. It blocks the resonant frequency while other frequencies leak past it to ground. It is sometimes called a rejector circuit.

|  | Series resonant | Parallel resonant (tank) |
| --- | --- | --- |
| Impedance at resonance | Minimum, purely resistive | Maximum, purely resistive |
| Current at resonance | Maximum | Minimum (from the supply) |
| Far from resonance | Impedance rises | Impedance falls |

The manual stresses this: away from resonance, a series circuit looks like an ever-higher impedance and a parallel circuit like an ever-lower one.

**Q factor** measures how sharp the resonance is. High Q gives a narrow, sharp peak: good **selectivity**, picking out one station. Low Q gives a broad response. A quartz crystal can have Q around 10,000; an ordinary coil-and-capacitor circuit might manage around 100.

### Coupled circuits

The syllabus lists **coupled circuits** next to resonance. Two tuned circuits are coupled when energy passes from one to the other, usually because their coils share magnetic flux (mutual inductance, Module 2). The IF transformers inside every superhet receiver are exactly this: two tuned circuits in one small metal can.

How closely they are coupled changes the shape of the response:

| Coupling | What happens | Response curve |
| --- | --- | --- |
| **Loose** (coils far apart) | Little energy transfers | One narrow, low peak: very selective but weak |
| **Critical** | The most energy transfers that is possible with a single peak | One peak, as tall as it can be |
| **Tight** (coils close) | Each circuit pulls the other off tune | Two humps with a dip between: wider bandwidth |

Analogy: two swings tied together by a rubber band. A slack band barely moves the second swing. A tight band makes the two swings fight, so they rock at two slightly different rhythms.

Designers pick a coupling just over critical to get a flat-topped response that is wide enough for speech but still rejects neighbouring stations. The coefficient of coupling (k) from Module 2 is the number that measures this.

![Response of two coupled tuned circuits at three coupling strengths](images/04-2-response-of-two-coupled-tuned-circuits.png)

*Tighter coupling widens the response into two humps.*

The curves are drawn to show the shape, not measured values. The point to remember is the order: loose is narrow and weak, critical gives the single tallest peak, and tight splits into two humps.

### Q factor and bandwidth

The sharpness of a resonant circuit is called its **Q** (quality factor). High Q means a tall, narrow peak, so the circuit picks one frequency and rejects its neighbours. Low Q means a broad, gentle peak.

$$
\text{Bandwidth} = \frac{f_r}{Q}
$$

Example: a circuit tuned to 7 MHz with a Q of 100 has a bandwidth of 7,000,000 / 100 = 70 kHz. Resistance in the circuit lowers Q, the way friction makes a swing stop sooner.

## Worked examples

**1. Inductive reactance.** 6.8 µH at 7 MHz: XL = 2 × 3.1416 × 7,000,000 × 0.0000068 ≈ **299 Ω**.

**2. Capacitive reactance.** 33 pF at 7 MHz: XC = 1 ÷ (2 × 3.1416 × 7,000,000 × 0.000000000033) ≈ **689 Ω**.

**3. Resonance.** L = 10 µH, C = 100 pF. LC = 1000, so f² = 25330/1000 = 25.33, and f ≈ **5.03 MHz**.

**4. RMS.** A 100 V peak sine wave has RMS 70.7 V and half-cycle average 63.7 V.

**5. Impedance and power factor.** R = 30 Ω in series with XL = 40 Ω. Z = √(30² + 40²) = √2500 = **50 Ω**. Power factor = 30/50 = **0.6**.

**6. Wavelength.** 7 MHz: λ = 300/7 ≈ **43 m**, which is the "40 m band". 145 MHz: 300/145 ≈ **2 m**.

## Real world and fun facts

- Soldiers break step when marching over a bridge so their rhythm cannot accidentally match the bridge's natural frequency.
- A trained singer can shatter a wine glass by holding a note at the glass's resonant frequency.
- Every station you tune on an FM or AM radio is a resonance. Turning the dial changes C (or L) so the circuit's natural frequency matches the station's.
- Your electricity meter measures true power (watts), but industries with lots of motors are penalised for poor power factor because the grid must still carry the extra current.
- Radio waves, light, X-rays and microwave-oven waves are all the same thing: electromagnetic waves, differing only in frequency and wavelength.

## Exam traps and memory tricks

> [!WARNING]
> - RMS = 0.707 × peak. Average = 0.637 × peak. Peak = 1.414 × RMS.
> - XL goes **up** with frequency; XC goes **down**.
> - At resonance, XL = XC, and the impedance is **purely resistive**.
> - Series resonance: **minimum** impedance, **maximum** current. Parallel resonance: **maximum** impedance.
> - Power factor = R/Z = cos φ.
> - Remember CIVIL for phase.
> - Wavelength in metres = 300 ÷ frequency in MHz.

## Quick check

1. What is the period of a 50 Hz wave?
2. A meter reads 10 V RMS. What is the peak voltage?
3. In which component does current lead voltage by 90°?
4. What happens to a capacitor's reactance if the frequency doubles?
5. At series resonance, is the impedance at its maximum or minimum?
6. If you increase the capacitance in a tuned circuit, does the resonant frequency go up or down?
7. What is the wavelength of a 21 MHz signal?
8. A circuit has R = 6 Ω and X = 8 Ω. Find Z and the power factor.

<details markdown>
<summary>Answers</summary>

1. 0.02 s (20 ms). 2. About 14.1 V. 3. Capacitor. 4. It halves. 5. Minimum. 6. Down. 7. About 14.3 m (the 15 m band). 8. Z = 10 Ω, power factor 0.6.

</details>
