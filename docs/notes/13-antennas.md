---
title: "13. Antennas"
---

# Module 13: Antennas

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep13-antennas.mp3"></audio>

Podcast: [listen to episode 13](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep13-antennas.mp3) · [read the script](../podcast/scripts/ep13-antennas.md)

Ask any experienced ham where to spend money and they will say the antenna. A good antenna on a modest radio beats a great radio on a poor antenna. This module explains how antennas work, the main types, and the words used to describe them. Manual pages 79–84, plus General Grade pages 105–106. The manual calls them "aerials"; the two words mean the same thing.

## The big idea: a guitar string for radio waves

A guitar string of a given length rings strongly at one note. An antenna is similar: a wire of the right length for a frequency is **resonant** there, and takes power from the transmitter and launches it into space very efficiently.

An antenna is a converter:

- **Transmitting**: it turns RF current from the transmitter into radio waves.
- **Receiving**: passing radio waves induce a small current in it, which goes to the receiver.

The same antenna does both equally well. This is called **reciprocity**, and it is why one antenna serves a whole transceiver.

## Concepts, step by step

### How an antenna radiates (General Grade)

The General syllabus asks for the **principles of radiation**. Here is the idea in four steps:

1. The transmitter pushes RF current back and forth along the antenna wire millions of times a second.
2. Moving charge creates a **magnetic field** around the wire, and the voltage between its ends creates an **electric field**.
3. Because the current reverses so fast, the fields cannot collapse back into the wire before the next cycle starts. They break away and travel outwards as an **electromagnetic wave**, at the speed of light, with the electric and magnetic fields at right angles to each other and to the direction of travel.
4. When that wave reaches a distant wire, it induces a tiny matching current in it. That is reception.

Analogy: dip your finger slowly in a pond and the water just moves aside. Wiggle it fast and ripples run away across the surface. Radio needs high frequency for the same reason; at 50 Hz mains frequency almost nothing radiates.

**Radiation resistance** is the part of the antenna's impedance that stands for power actually sent into space (about 73 Ω for a half-wave dipole). Real wire resistance only wastes power as heat. An efficient antenna has high radiation resistance compared with its loss resistance.

**Power gain** compares an antenna with a reference, usually a simple dipole, fed the same way at the same place. A single dipole has a gain of 1. An array of several dipoles fed together has a gain of more than 1, because it squeezes the same power into fewer directions.

At microwave frequencies the same principles apply, but the parts get small enough to shape the wave like light. That is why microwave antennas are **horns**, **dishes** (parabolic reflectors) and waveguides, covered below.

### Wavelength and antenna length

$$
\lambda\ (\text{m}) = \frac{300}{f\ (\text{MHz})}
$$

Most practical antennas are a **half wavelength** or **quarter wavelength** long. In real wire, waves travel slightly slower than in free space and the ends add a little capacitance, so a practical half-wave dipole is about 5% shorter:

$$
\text{Half-wave dipole length (m)} \approx \frac{143}{f\ (\text{MHz})}
$$

### The half-wave dipole

The dipole is the basic antenna that all others are compared with. It is a wire or rod half a wavelength long, split in the middle and fed there.

![Current and voltage along a half-wave dipole](images/13-1-current-and-voltage-along-a-half-wave.png)

*A half-wave dipole: current peaks at the centre, voltage at the ends.*

The solid curve is current, highest in the middle where the feed line connects. The dashed curve is voltage, highest at the tips, which is why the ends need good insulators.

- Along the dipole, **current is maximum at the centre** and zero at the ends; **voltage is maximum at the ends** and minimum at the centre. Current along it varies like a sine wave.
- At resonance, its feed-point impedance is about **72 Ω** and purely resistive, which suits 50 or 75 Ω coaxial cable.
- It radiates best **broadside** (at right angles to the wire) and least off the ends, a figure-of-eight pattern seen from above.
- It is called the **0 dB gain** antenna, the reference for measuring other antennas.
- Like a tuned circuit, it works over a range of frequencies around resonance. **Thicker elements** give lower Q and a **wider bandwidth**.

Centre-feeding is popular because the centre is a low-voltage, high-current point, which is easier for feed lines to handle.

### Words that describe antennas

| Term | Meaning |
| --- | --- |
| **Radiation pattern** (polar diagram) | A drawing of how strongly the antenna radiates in each direction |
| **Directivity** | How much the antenna favours some directions over others |
| **Gain** | How much stronger the signal is in the best direction compared with a reference dipole, in dB. 3 dB = 2× power, 6 dB = 4×, 10 dB = 10× |
| **Beamwidth** | Angle between the two half-power (−3 dB) points of the main lobe. Narrow beam = high gain |
| **Bandwidth** | Range of frequencies over which the antenna works well (SWR, gain, pattern, impedance), usually taken between half-power points |
| **Front-to-back ratio** | Power radiated forwards divided by power radiated backwards |
| **Polarisation** | Direction of the wave's **electric field**. A horizontal wire gives horizontal polarisation; a vertical one gives vertical |
| **Feed-point impedance** | The impedance the feed line sees at the antenna's terminals |

An antenna with gain does not create power; it concentrates it, like a torch reflector focusing a bulb's light into a beam. The more it concentrates, the more carefully it must be pointed.

Polarisation matters most on VHF and UHF: a vertical antenna talking to a horizontal one loses a lot of signal. Most VHF FM and repeater work uses vertical antennas. On HF, the ionosphere scrambles polarisation, so it matters less.

### Common antenna types

| Antenna | Description | Pattern | Notes |
| --- | --- | --- | --- |
| Half-wave dipole | Centre-fed λ/2 wire | Bidirectional, broadside | About 72 Ω, 0 dB reference |
| Inverted V | A dipole whose centre is on one high support and ends slope down | Nearly omnidirectional on one band | Fed with 52 Ω coax; apex angle should be 90° or more; slightly shorter than a flat dipole; mix of vertical and horizontal polarisation |
| Folded dipole | Two half-wave conductors joined at the ends, one split for the feed | Bidirectional like a dipole | Feed impedance about **288–300 Ω**, matches 300 Ω twin lead |
| Quarter-wave vertical (ground plane) | A λ/4 vertical rod working against the ground or radial wires | Omnidirectional, low angle | Half the length of a dipole; good for DX and mobiles |
| Yagi (Yagi-Uda) | A driven dipole with a longer **reflector** behind and one or more shorter **directors** in front | Unidirectional beam | Gain and front-to-back ratio; feed impedance well below 72 Ω; used for TV reception and ham beams |
| Rhombic | A large diamond of wires lying horizontally (a double V) | Highly directional when terminated | Very broadband and efficient but needs a lot of land |
| Log-periodic | A row of dipoles of graded lengths | Directional | Works over a very wide frequency range |
| Helical | A wire wound in a spiral | Directional | Produces **circular polarisation**, useful for satellites |
| Parabolic dish | A curved reflector focusing waves onto a feed | Very narrow beam | Microwaves, radar, satellite TV; very high gain |
| Horn | A flared metal waveguide mouth | Directional | Microwaves; often the feed for a dish |

Yagi memory trick: the **reflector** is the **longest** and sits at the **rear**; **directors** are **shorter** and point the way to go.

![Yagi antenna seen from above](images/13-2-yagi-antenna-seen-from-above.png)

*A Yagi beams its signal toward the directors.*

Only the driven element is connected to the radio. The others are parasitic: they pick up the signal and re-radiate it so that it adds up in front and cancels behind.

### Feed lines, matching and SWR

A **feed line** carries power from the radio to the antenna.

- **Coaxial cable** (coax): a centre wire inside a shielded tube, usually 50 Ω or 75 Ω. It is **unbalanced**.
- **Twin lead / ladder line**: two parallel wires, 300 or 450 Ω. It is **balanced**.
- A **balun** connects a balanced antenna to an unbalanced coax line.

When the antenna's impedance matches the feed line's, all the power goes into the antenna. When it doesn't, some of it bounces back down the line. The forward and reflected waves combine to form **standing waves**. The **standing wave ratio (SWR)** measures this: 1:1 is a perfect match.

With an SWR bridge (meter) in the line, adjust the antenna or the **antenna tuning unit (ATU)** for **minimum reflected power**, i.e. lowest SWR. For an inverted V, the manual suggests trimming an inch at a time off each end until SWR is lowest.

High SWR means power lost as heat in the line, possible damage to the transmitter, and unwanted radiation from the feed line.

### Making an antenna electrically longer or shorter

When there is no room for a full-size antenna:

- A **loading coil** (inductance) in series, or **capacitive top loading** (a "hat" of wires at the top), makes it behave as if it were **longer**.
- A **series capacitor** makes it behave as if it were **shorter**.

### Safety and rules

Your licence requires that aerials must not cross over or be able to fall onto power or telephone lines, must not be a hazard to aircraft, and must respect height limits set by civil aviation authorities. Beacon lights or painting can be required for tall towers.

## Worked examples

**1. A 40 m dipole.** For 7.1 MHz: theoretical λ/2 = 300 ÷ 7.1 ÷ 2 ≈ **21.1 m**; practical ≈ 143 ÷ 7.1 ≈ **20.1 m** total, about 10 m each side.

**2. A 2 m quarter-wave.** For 145 MHz: λ = 2.07 m, λ/4 ≈ **0.52 m**.

**3. Dipole at 300 MHz.** λ = 1 m, so a half-wave dipole is **0.5 m**. (A model paper asks for the length of a dipole at 300 MHz; it means the half-wave.)

**4. Gain.** A beam with 6 dB gain fed with 100 W gives the same signal in its best direction as a dipole fed with **400 W**.

## Real world and fun facts

- The Yagi-Uda antenna was invented in Japan in 1926 by Shintaro Uda and Hidetsugu Yagi. Those TV antennas on Indian rooftops in the Doordarshan era were Yagis.
- In 1895, **Jagadish Chandra Bose** demonstrated millimetre-wave radio in Kolkata and used horn antennas, decades before microwaves became practical.
- A car's FM antenna is often a simple quarter-wave vertical about 75 cm long, matching λ/4 at around 100 MHz.
- The International Space Station carries amateur radio antennas; schoolchildren regularly talk to astronauts through them.
- Hams have been known to load up bedsprings, rain gutters and kite-lifted wires as antennas when nothing else was available.

## Exam traps and memory tricks

> [!WARNING]
> - Half-wave dipole impedance: about **72 Ω** (some texts say 73). Folded dipole: about **288–300 Ω**.
> - Dipole: current maximum at the **centre**, voltage maximum at the **ends**; current distribution is **sinusoidal**.
> - Polarisation is defined by the **E field**.
> - Yagi director is **shorter** than the driven element; reflector is longer.
> - Radar uses **parabolic dishes**. TV reception usually uses a **Yagi**. **Helical** antennas give circular polarisation.
> - Decreasing Q **increases** bandwidth.
> - Capacitive top loading makes an antenna electrically **longer**.
> - Ratio of forward to backward radiation = **front-to-back ratio**.
> - Adjust an antenna matching unit for **minimum reflected power**.
> - Directional antennas minimise radiation and reception in unwanted directions.

## Quick check

1. What is antenna reciprocity?
2. Roughly how long is a practical half-wave dipole for 14.2 MHz?
3. Where is the current greatest on a half-wave dipole?
4. What is the approximate feed impedance of a folded dipole?
5. In a Yagi, which element is longest and where does it sit?
6. What does SWR measure, and what value is perfect?
7. Which antenna gives circular polarisation?
8. What does adding a loading coil to a short antenna do?

<details markdown>
<summary>Answers</summary>

1. The same antenna works equally well for transmitting and receiving. 2. 143 ÷ 14.2 ≈ 10.1 m. 3. At the centre. 4. About 288–300 Ω. 5. The reflector, at the back. 6. The mismatch between line and antenna (how much power reflects); 1:1. 7. Helical. 8. Makes it electrically longer so it resonates at a lower frequency.

</details>
