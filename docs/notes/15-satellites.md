---
title: "15. Satellite communication"
---

# Module 15: Satellite communication (General Grade)

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep15-satellites.mp3"></audio>

Podcast: [listen to episode 15](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep15-satellites.mp3) · [read the script](../podcast/scripts/ep15-satellites.md)

A communication satellite is a radio repeater placed so high that it can see a huge part of the Earth at once. Hams have their own satellites, and with a handheld radio and a small hand-held antenna you can talk through one. Manual pages 107–114.

## The big idea: a repeater on an impossibly tall tower

VHF and UHF signals travel in straight lines, so their range depends on height (Module 12). A repeater on a hilltop covers a district. Now imagine a repeater on a tower hundreds or thousands of kilometres tall: it would cover a continent. That is a satellite.

The ground station sends up on one frequency (the **uplink**); the satellite receives, changes the frequency, amplifies, and sends back down on another frequency (the **downlink**).

![Satellite link: uplink, transponder, downlink](images/15-1-satellite-link-uplink-transponder.png)

*A satellite is a repeater in the sky.*

The uplink and downlink use different frequencies so the satellite's strong transmitter does not deafen its own receiver, exactly as with a ground repeater.

## Concepts, step by step

### Types of orbit

| Orbit | Height | Time for one orbit | Key facts |
| --- | --- | --- | --- |
| Low Earth orbit (LEO) | Around 400 km (typically a few hundred to 2000 km) | About 90 minutes | Cheap to launch, needs less power, but each satellite is in view for only minutes; many are needed (a **constellation**) for continuous service |
| Geostationary (GEO) | About 35,800 km above the equator | 24 hours, matching the Earth's spin | Appears fixed in the sky, so dishes need no tracking; long delay; cannot be seen from near the poles |
| Elliptical (e.g. Molniya) | Very low at one end, very high at the other | About 12 hours | Lingers high over high-latitude regions such as Russia |

A geostationary satellite circles at the same angular speed as the Earth turns (360° in 24 hours) and in the plane of the equator, so from the ground it seems to hang still. Your DTH television dish points at one.

A LEO satellite is visible only within roughly 1000 km of the point directly beneath it (the **sub-satellite point**), and crosses the sky in about 10–15 minutes.

![LEO and geostationary orbits compared](images/15-2-leo-and-geostationary-orbits-compared.png)

*LEO satellites skim the Earth; geostationary ones sit far out.*

The closer a satellite orbits, the faster it must go. That is why a LEO satellite races across the sky in minutes while a GEO satellite keeps pace with the Earth's turning.

### Kepler's laws

Satellites obey the same laws as planets going round the Sun, found by Johannes Kepler in the early 1600s.

1. **First law**: the orbit is an **ellipse**, with the Earth at one focus. (A circle is a special ellipse.)
2. **Second law**: a line from Earth to the satellite sweeps out **equal areas in equal times**. So the satellite moves **faster** when close to Earth and **slower** when far away.
3. **Third law**: the **square of the orbital period** is proportional to the **cube of the mean distance**. Higher orbits take much longer.

Analogy for the second law: a skater pulling in their arms spins faster.

### Orbit vocabulary

| Term | Meaning |
| --- | --- |
| Apogee | The point farthest from Earth |
| Perigee | The point closest to Earth |
| Line of apsides | The line through Earth's centre joining apogee and perigee |
| Ascending node | Where the orbit crosses the equator going south to north |
| Descending node | Where it crosses going north to south |
| Line of nodes | The line joining the two nodes through Earth's centre |
| Inclination | The angle between the orbit and the equator |
| Prograde orbit | Satellite moves in the **same** direction as Earth's rotation |
| Retrograde orbit | Satellite moves in the **opposite** direction (the manual misprints this as "same") |
| Argument of perigee | Angle from the ascending node to perigee, measured in the orbital plane |
| Mean anomaly | An average measure of the satellite's angular position from perigee |
| True anomaly | The actual angle from perigee to the satellite, measured at Earth's centre |
| Sub-satellite point | The point on Earth directly beneath the satellite |

> [!TIP]
> Memory trick: **A**pogee = **A**way; **P**erigee = **P**roximity.

### What a satellite is made of

- **Power**: solar cells charge **batteries**, which keep it running during eclipses when Earth blocks the Sun. Spinning satellites use cylindrical arrays (only part in sunlight at once); others use flat panels ("solar sails") that unfold after launch and turn to face the Sun.
- **Attitude control**: keeps the satellite pointing the right way, so its antennas aim at Earth. (The manual writes "altitude" but means attitude, its orientation.) Disturbances include the pull of the Moon and Sun, solar radiation pressure and meteorite hits.
- **Station keeping**: small thruster jets nudge it back into its correct orbit, since the Sun and Moon slowly pull it off position.
- **Thermal control**: one side bakes in sunlight while the other faces freezing space. Thermal blankets, mirrors and heaters keep the electronics at a steady temperature.
- **TT&C (telemetry, tracking and command)**: telemetry reports the satellite's health (temperatures, voltages, fuel) to the ground; tracking uses beacon signals and timing to find exactly where it is; command receives instructions from ground control.
- **Transponders**: the communication payload. Each is a chain of **low-noise amplifier → mixer with local oscillator (frequency changer) → high-power amplifier**, with filters before and after. It works much like a superhet, receiving on one band and transmitting on another so the transmitter does not deafen the receiver. The more transponders, the more **bandwidth** the satellite offers.
- **Antennas**: from simple dipoles for omnidirectional links to large dishes for narrow, high-gain beams.

### Doppler shift

When an ambulance races towards you, its siren sounds higher; as it passes and moves away, the pitch drops. Radio does the same. A fast LEO satellite's downlink appears a few kilohertz high as it approaches and a few kilohertz low as it leaves. Satellite operators retune during a pass to follow it. Doppler shift can also be used to work out a satellite's orbit, or a ground station's position.

### Delay

Radio travels at 300,000 km per second. Up and down to a geostationary satellite is about 72,000 km, which takes about **a quarter of a second**. That is why international calls over satellites used to have an awkward pause.

### Amateur satellites

Amateur satellites are called **OSCAR**: **O**rbiting **S**atellite **C**arrying **A**mateur **R**adio. The first, OSCAR 1, was launched in 1961, only four years after Sputnik.

- Most are in **low Earth orbit**, to keep launch costs down.
- They act as space-borne **repeaters**, usually with an uplink and downlink on VHF and UHF.
- Hams use small **Yagi** antennas (often hand-held and pointed by hand during the pass) or dishes.
- Some provide store-and-forward data services using **AX.25** packet radio.
- They are open to licensed amateurs in **all countries**.

### Other uses of satellites

- **Telecom links** between countries and continents (largely replaced by undersea fibre cables, which have more capacity and less delay).
- **Mobile satellite services** for ships, aircraft and remote land users. Most ships now carry satellite communications as standard.
- **Direct broadcast (DTH TV)**, needing high-power satellites so home dishes can stay small.
- **Satellite phones**, using either LEO constellations (Iridium uses 66 satellites for true global coverage) or geostationary satellites (which need a more directional antenna and have longer delay).

## Worked examples

**1. GEO delay.** Up and down is about 2 × 36,000 km = 72,000 km. Time = 72,000 ÷ 300,000 ≈ **0.24 s**.

**2. Kepler's second law.** Where in an elliptical orbit does a satellite move fastest? At **perigee**, closest to Earth.

**3. Why not GEO for the poles?** GEO satellites sit over the equator, so from near the poles they are below the horizon. Use **LEO or elliptical** orbits instead.

## Real world and fun facts

- India's ISRO launched **HAMSAT** (VUSat-OSCAR 52) in 2005, an amateur radio satellite built with Indian and Dutch amateur help.
- The **International Space Station** carries amateur radio equipment. Through the ARISS programme, students talk directly to astronauts, and the ISS sometimes sends SSTV pictures (Module 14).
- GPS satellites orbit at about 20,200 km, between LEO and GEO.
- The idea of geostationary communication satellites was popularised in 1945 by science-fiction writer Arthur C. Clarke, so the GEO belt is sometimes called the "Clarke orbit".

## Exam traps and memory tricks

> [!WARNING]
> - GEO: period **24 hours**, over the **equator**, appears fixed.
> - LEO: around **400 km**, about **90 minutes** per orbit.
> - Kepler 1: ellipse. Kepler 2: equal areas in equal times. Kepler 3: T² ∝ a³.
> - Apogee farthest, perigee nearest.
> - Satellite **transponder**: receives uplink, changes frequency, transmits downlink.
> - **Doppler shift** is the frequency change from the satellite's motion.
> - Amateur satellites are called **OSCAR**.
> - Solar cells plus **batteries** for eclipses.

## Quick check

1. Why does a geostationary satellite appear to stay still?
2. Roughly how long does a LEO satellite take for one orbit?
3. State Kepler's second law in plain words.
4. What is the difference between apogee and perigee?
5. What three main parts make up a transponder?
6. Why does a satellite carry batteries as well as solar cells?
7. What is Doppler shift and why does it matter for satellite operators?
8. What does OSCAR stand for?

<details markdown>
<summary>Answers</summary>

1. It orbits over the equator once every 24 hours, matching Earth's rotation. 2. About 90 minutes. 3. It sweeps equal areas in equal times, so it speeds up near Earth and slows down far away. 4. Apogee is the farthest point; perigee the nearest. 5. Low-noise amplifier, frequency changer (mixer and LO), high-power amplifier. 6. To keep working during eclipses. 7. A change in received frequency caused by the satellite's motion; operators must retune during a pass. 8. Orbiting Satellite Carrying Amateur Radio.

</details>
