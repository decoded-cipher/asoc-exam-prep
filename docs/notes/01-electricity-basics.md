---
title: "1. Electricity basics"
---

# Module 1: Electricity basics

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep01-electricity-basics.mp3"></audio>

Podcast: [listen to episode 1](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep01-electricity-basics.mp3) · [read the script](../podcast/scripts/ep01-electricity-basics.md)

Everything in radio, from your handheld walkie-talkie to a satellite, runs on four ideas: charge, current, voltage and resistance. Get comfortable with these and every later module becomes easier. Manual pages 15–37.

## The big idea: electricity is like water in pipes

The single most useful picture for this whole course is a water tank feeding a pipe.

| Electricity | Water analogy | Unit | Symbol |
| --- | --- | --- | --- |
| Charge | The water itself | coulomb (C) | Q |
| Voltage (potential difference, EMF) | Water pressure, or how high the tank sits | volt (V) | V or E |
| Current | How much water flows past a point each second | ampere (A) | I |
| Resistance | How narrow or clogged the pipe is | ohm (Ω) | R |
| Conductance | How wide and clear the pipe is | mho (℧) or siemens (S) | G |
| Power | How much work the flowing water does each second | watt (W) | P |

More pressure pushes more water. A narrower pipe lets less through. That is Ohm's law, which you will meet below, in one sentence.

## Concepts, step by step

### Atoms and free electrons

All matter is made of atoms. Each atom has a heavy centre (the nucleus) holding positive protons and neutral neutrons, with light negative electrons orbiting around it. The electrons in the outermost orbit are called valence electrons, and they decide how a material behaves electrically.

- In a **conductor** (copper, silver, aluminium), the outer electrons are loosely held. They drift freely from atom to atom, so current flows easily.
- In an **insulator** (glass, plastic, ceramic, rubber), the outer electrons are locked in place. Almost no current flows.
- A **semiconductor** (silicon, germanium) sits in between. Module 5 is all about these.

Think of a conductor as a crowded train where people can easily step between carriages, and an insulator as a train with locked doors.

### Current: the flow

Current is the rate at which charge flows. One ampere means one coulomb of charge passes a point every second. A coulomb is about 6.24 × 10¹⁸ electrons, a number with 19 digits.

Quantity of charge is simply current × time: Q = I × t. So 2 A flowing for 5 seconds moves 10 coulombs.

Current can be **DC** (direct current, flowing one way, like from a battery) or **AC** (alternating current, reversing direction many times a second, like your wall socket at 50 times a second in India).

### Voltage: the push

Voltage is the electrical pressure difference between two points. A battery or generator creates this push, called electromotive force (EMF). No voltage difference means no push, so no current, just as water does not flow between two tanks at the same height.

A bird can sit safely on a single high-voltage wire because both its feet are at the same voltage. There is no difference across its body, so no current flows through it.

### Resistance: the opposition

Resistance is how much a material opposes current. A resistor is a component made on purpose to have a specific resistance, used to limit current or set voltages.

A wire's resistance depends on four things:

- **Material**, through a property called resistivity or specific resistance (ρ, measured in ohm-metre). Silver is the lowest, then copper. Nichrome is high, which is why heater elements use it.
- **Length**: double the length, double the resistance. A longer pipe is harder to push water through.
- **Cross-section area**: double the thickness, half the resistance. A fatter pipe is easier.
- **Temperature**: for metals, resistance rises as they heat up.

The formula is R = ρ × L / A.

Conductance is just the flip side: G = 1/R, measured in mho (ohm spelt backwards) or siemens.

### Types of resistor

The manual names four kinds you should recognise:

| Type | How it is made | Where you meet it |
| --- | --- | --- |
| **Carbon composition** | Carbon powder mixed with a binder and pressed into a rod | Older equipment; cheap, but noisy and drifts with heat |
| **Carbon film** | A thin layer of carbon on a ceramic rod | The everyday low-cost resistor with colour bands |
| **Metal film** | A thin metal layer instead of carbon | Precise (1% or 2%) and low noise, used in good receivers |
| **Wire-wound** | Resistance wire (often nichrome) wound on a former | High-power jobs, several watts and up, such as dummy loads and power supplies |

A **variable resistor** lets you change the value by turning a shaft. A **potentiometer** ("pot") is the volume knob on a radio. A **preset** or trimmer is a tiny one set once with a screwdriver. A **rheostat** is a heavy variable resistor for controlling larger currents.

Every resistor is rated by three things: its **ohmic value**, its **tolerance** and its **wattage** (how much heat it can safely shed).

### Ohm's law: the heart of it all

Georg Ohm found in 1827 that current is proportional to voltage and inversely proportional to resistance.

$$
V = I \times R \qquad I = \frac{V}{R} \qquad R = \frac{V}{I}
$$

> [!TIP]
> Memory trick: draw a triangle with V on top and I and R side by side underneath. Cover the one you want; what remains shows the formula. Cover V and you see I next to R, so V = I × R. Cover I and you see V over R, so I = V/R.

Ohm's law holds for ordinary metal resistors at steady temperature. It does not hold for semiconductors, arc lamps, electrolytes or vacuum valves, a favourite exam question.

### Resistor colour code

Small resistors are too tiny to print numbers on, so they wear coloured bands. Read from the end with the bands bunched together.

| Colour | Digit | Multiplier | Tolerance |
| --- | --- | --- | --- |
| Black | 0 | ×1 |  |
| Brown | 1 | ×10 | ±1% |
| Red | 2 | ×100 | ±2% |
| Orange | 3 | ×1,000 |  |
| Yellow | 4 | ×10,000 |  |
| Green | 5 | ×100,000 |  |
| Blue | 6 | ×1,000,000 |  |
| Violet | 7 |  |  |
| Grey | 8 |  |  |
| White | 9 |  |  |
| Gold |  | ×0.1 | ±5% |
| Silver |  | ×0.01 | ±10% |
| No band |  |  | ±20% |

Band 1 and band 2 are digits, band 3 is how many zeros to add, band 4 is tolerance (how far the real value may be from the marked value).

> [!TIP]
> Memory trick: "**B**B **ROY** of **G**reat **B**ritain had a **V**ery **G**ood **W**ife" gives Black, Brown, Red, Orange, Yellow, Green, Blue, Violet, Grey, White for 0 to 9.

### Series and parallel

Components can be connected in two basic ways.

**Series** means one after another, in a single path, like cars on a one-lane road. The same current passes through each, the voltage is shared out, and resistances simply add:

$$
R_{total} = R_1 + R_2 + R_3 + \dots
$$

Old-style festival light strings were wired in series, which is why one dead bulb made the whole string go dark.

**Parallel** means side by side, each with its own path, like lanes on a highway. The same voltage sits across each, the current is shared out, and the total resistance is always smaller than the smallest single resistor, because you are adding more lanes:

$$
\frac{1}{R_{total}} = \frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3} + \dots
$$

Shortcuts worth knowing:

- Two resistors in parallel: R = (R1 × R2) / (R1 + R2), "product over sum".
- N equal resistors R in parallel: R/N. In series: N × R.

The wiring in your house is parallel. Every socket gets the full 230 V and switching off the fan does not switch off the light.

![Series and parallel circuits side by side](images/01-1-series-and-parallel-circuits-side-by.png)

*Series shares the voltage; parallel shares the current.*

In series every resistor carries the same current, like cars on a one-lane road. In parallel every resistor gets the full battery voltage, like separate lanes on a highway.

### Kirchhoff's two laws

These are common sense written formally.

- **Current law (KCL)**: the current flowing into a junction equals the current flowing out. Water entering a pipe junction must leave it; it cannot pile up.
- **Voltage law (KVL)**: around any closed loop, the voltage drops add up to the supply voltage. Walk around a hill and come back to the start, and you end at the height you began.

### Power and energy

Power is how fast energy is used or delivered, measured in watts. One watt is one joule per second.

$$
P = V \times I = I^2 \times R = \frac{V^2}{R}
$$

Energy is power × time. Your electricity bill counts kilowatt-hours: a 1000 W heater running for one hour uses 1 kWh, one "unit".

**Joule's law**: a current through a resistance produces heat proportional to I² × R × t. Doubling the current makes four times the heat. That is why fuses, heaters, toasters and filament bulbs work, and why thin wires carrying big currents get dangerously hot.

The manual also writes Joule's law in heat units. A **calorie** is the heat that warms 1 gram of water by 1 °C, and 1000 calories make a kilocalorie. One calorie equals about **4.2 joules** (Joule's mechanical equivalent of heat, J), so:

$$
H\ (\text{calories}) = \frac{I^2 \times R \times t}{J} \approx \frac{I^2 \times R \times t}{4.2}
$$

Example: a 1000 W heater running for one minute makes 1000 × 60 = 60,000 joules, which is about 60,000 / 4.2 ≈ 14,300 calories. That is enough heat to bring a cup of water (about 140 g) from 0 °C to boiling.

The manual repeats one more unit here. A **coulomb** is the charge that passes a point in one second when 1 A flows, so Q = I × t.

**Fuses** are deliberately weak links. A fuse is always placed in series and is rated in amperes. Too much current melts it and breaks the circuit before anything else is damaged.

**Resistor wattage**: every resistor has a power rating (1/4 W, 1/2 W, 1 W) that says how much heat it can safely shed. Two identical resistors in series or parallel share the load, so the combination can handle twice the wattage of one.

## Worked examples

**1. Ohm's law.** A heater of 10 Ω is plugged into 250 V. What current flows?

I = V/R = 250/10 = **25 A**.

**2. Series.** Resistors of 5, 5 and 10 Ω are in series across 80 V. Find the current.

Total R = 5 + 5 + 10 = 20 Ω. I = 80/20 = **4 A**, the same through each resistor.

**3. Parallel.** Resistors of 5, 10 and 30 Ω are in parallel across 30 V.

1/R = 1/5 + 1/10 + 1/30 = 6/30 + 3/30 + 1/30 = 10/30, so R = **3 Ω**. Total current = 30/3 = **10 A**.

**4. Mixed.** Which arrangement of 2, 3 and 6 Ω gives 4 Ω?

3 and 6 in parallel = (3 × 6)/(3 + 6) = 18/9 = 2 Ω. Add the 2 Ω in series and you get **4 Ω**.

**5. Colour code.** Yellow, violet, orange, silver.

Yellow 4, violet 7, orange ×1000, silver ±10%. So **47,000 Ω = 47 kΩ ±10%**.

**6. Stretching a wire.** A wire of resistance R is stretched to twice its length.

The volume of metal stays the same, so doubling length halves the cross-section. Length doubles R, halving area doubles it again. New resistance = **4R**.

**7. Which bulb has the lowest resistance?** 220 V 60 W, 220 V 100 W, 115 V 60 W or 115 V 100 W?

Use R = V²/P. Lowest voltage and highest power wins: 115²/100 ≈ **132 Ω** for the 115 V 100 W bulb.

**8. Series vs parallel power.** Three equal resistors in series dissipate 10 W from a source. How much in parallel across the same source?

Series total = 3R. Parallel total = R/3, which is 9 times smaller. Since P = V²/R, power is 9 times larger: **90 W**.

## Real world and fun facts

- Your phone charger delivers about 5 V; the wall socket in India gives 230 V at 50 Hz; overhead transmission lines run at 400,000 V or more to cut losses over long distances.
- Current, not voltage, is what harms people. Around 0.1 A through the chest can be fatal. Dry skin has high resistance, wet skin far less, which is why water and electricity are such a dangerous mix.
- Copper is used for almost all wiring because it is nearly as good a conductor as silver and far cheaper.
- The word "ohm" honours Georg Ohm, "volt" Alessandro Volta (who built the first battery in 1800), "ampere" André-Marie Ampère, and "watt" James Watt of steam-engine fame.
- When you see a transceiver rated "13.8 V, 20 A", you now know it can draw up to 13.8 × 20 = 276 W from its power supply.

## Exam traps and memory tricks

> [!WARNING]
> - Resistivity depends only on the **material**, not on length or area. Resistance depends on all three.
> - "Ampere-second" is a unit of **charge** (coulomb), not power or energy.
> - Conductance is in **mho**; conductivity is in **mho per metre**; resistivity is in **ohm-metre**.
> - Parallel total is always **less than the smallest** resistor. If your parallel answer is bigger, you made a mistake.
> - Two 1 kΩ, 1/2 W resistors in series make **2 kΩ, 1 W**.
> - A 0 Ω resistor in parallel with anything gives 0 Ω: the short wins.
> - Ohm's law does **not** apply to semiconductors.
> - Heater elements use **nichrome**; fuses are not made of carbon.

## Quick check

1. What is the unit of electrical charge?
2. A 12 V battery drives 3 A through a lamp. What is the lamp's resistance?
3. Four 8 Ω resistors are connected in parallel. What is the total?
4. Brown, black, red, gold. What value is the resistor?
5. A 100 Ω resistor carries 0.5 A. How much power does it dissipate?
6. Why does the total resistance drop when you add more resistors in parallel?
7. Two equal-length aluminium wires: one has four times the cross-section of the other, which measures 100 Ω. What is the thicker wire's resistance?
8. True or false: a fuse is connected in parallel with the load.

<details markdown>
<summary>Answers</summary>

1. Coulomb. 2. 12/3 = 4 Ω. 3. 8/4 = 2 Ω. 4. 1, 0, two zeros = 1000 Ω = 1 kΩ ±5%. 5. P = I²R = 0.25 × 100 = 25 W. 6. Each new resistor adds another path for current, like opening another lane. 7. 100/4 = 25 Ω. 8. False, always in series.

</details>
