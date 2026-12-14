---
title: "12. Radio wave propagation"
---

# Module 12: Radio wave propagation

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep12-propagation.mp3"></audio>

Podcast: [listen to episode 12](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep12-propagation.mp3) · [read the script](../podcast/scripts/ep12-propagation.md)

Propagation is how a radio wave gets from your antenna to someone else's. It is why your 5 W handheld reaches a few kilometres while a 100 W HF station can talk to Brazil one evening and hear nothing the next morning. Manual pages 77–78, plus General Grade pages 103–104.

## The big idea: three roads for a radio wave

| Route | Picture | Best frequencies | Typical reach |
| --- | --- | --- | --- |
| **Ground wave** | Hugs the Earth's surface, following its curve | Low and medium frequencies (VLF, LF, MF) | Tens to hundreds of km, more at lower frequencies |
| **Space wave** (line of sight) | Travels in a straight line, like a torch beam | VHF, UHF and above | To the horizon, so antenna height is everything |
| **Sky wave** | Bent back to Earth by the ionosphere, like a stone skipping on a pond | HF (3–30 MHz) | Thousands of km, even round the world |

![Ground, space and sky waves, with the skip zone (not to scale)](images/12-1-ground-space-and-sky-waves-with-the-skip.png)

*Three roads: ground wave, space wave and sky wave.*

The skip zone is the gap between where the ground wave fades out and where the first sky wave comes down. A station inside it hears nothing, even though stations much further away hear you well.

## Concepts, step by step

### The radio spectrum

Radio waves are electromagnetic waves, the same family as light, travelling at 300,000 km per second. They are grouped by frequency:

| Band | Frequency | Wavelength | Metric name |
| --- | --- | --- | --- |
| VLF | 3–30 kHz | 100–10 km | Myriametric |
| LF | 30–300 kHz | 10–1 km | Kilometric |
| MF | 300–3000 kHz | 1000–100 m | Hectometric |
| HF | 3–30 MHz | 100–10 m | Decametric |
| VHF | 30–300 MHz | 10–1 m | Metric |
| UHF | 300–3000 MHz | 1 m–10 cm | Decimetric |
| SHF | 3–30 GHz | 10–1 cm | Centimetric |
| EHF | 30–300 GHz | 10–1 mm | Millimetric |

> [!TIP]
> Memory trick: each band is ten times the one before, and the pattern "3 to 30" repeats. Higher frequency means shorter wavelength.

### Ground wave

The ground wave is really three parts: the **direct wave** (straight from antenna to antenna), the **ground-reflected wave**, and the **surface wave** that clings to the Earth. The surface wave loses energy into the ground, and loses it faster at higher frequencies. That is why medium-wave AM stations (MF) give steady coverage over a region by day, while HF ground wave dies out within tens of kilometres. Ground wave travels further over sea water, which conducts well, than over dry land.

### Space wave (line of sight)

At VHF and above, the ionosphere usually lets waves straight through into space, and the ground wave is tiny. Communication is line of sight: if the two antennas can "see" each other over the curve of the Earth, it works. Radio waves bend slightly in the lower atmosphere, so the radio horizon is a bit further than the visible horizon:

$$
d\ (\text{km}) \approx 4.12 \times \sqrt{h\ (\text{m})}
$$

This is why **repeaters** sit on hilltops and tall buildings (Module 18), and why getting your 2 m antenna up high helps far more than adding power.

### The ionosphere

High in the atmosphere, ultraviolet and X-rays from the sun knock electrons off gas molecules, making layers of charged particles (ions). These layers bend (refract) HF radio waves back towards Earth, acting like a mirror in the sky.

![Ionosphere layers by day and at night](images/12-2-ionosphere-layers-by-day-and-at-night.png)

*At night the D and E layers vanish and the F layers merge.*

Sunlight builds the layers; darkness lets the low ones fade. Losing the absorbing D layer at night is why the lower HF bands come alive after sunset.

| Layer | Height | By day | At night | Effect on HF |
| --- | --- | --- | --- | --- |
| D | About 70 km | Present | Disappears | Absorbs MF and lower HF. The reason 80 m and 160 m are poor by day |
| E | About 100 km | Present | Mostly disappears | Reflects some HF in daytime |
| F1 | About 180 km | Present | Merges with F2 | Some reflection, mainly extra absorption |
| F2 | 250–400 km | Present | Merges with F1 into one F layer, around 300 km | **The main layer for long-distance HF** |

The D and E layers fade at night because, without sunlight, their ions recombine into neutral molecules. The F layer survives the night because it is so high and thin that its ions rarely meet to recombine.

The ionosphere changes with:

- **Time of day** (sunlight builds it up),
- **Season**,
- **The 11-year sunspot cycle**: more sunspots mean a more strongly ionised F2 layer, so the higher HF bands (15 m, 10 m) come alive with worldwide contacts.

### Critical frequency, MUF and day/night bands

The **critical frequency** is the highest frequency the ionosphere will return when a wave is sent straight up. Above it, the wave punches through into space. It exists because there are only so many free electrons to bend the wave back. It changes with time of day and conditions.

Waves sent at a slanting angle can be returned at higher frequencies than straight-up ones. The highest frequency that works on a given path is the **maximum usable frequency (MUF)**.

Practical rule:

- **By day**, the ionosphere is strong: use **higher** HF frequencies (14, 21, 28 MHz), which pass through the absorbing D layer easily.
- **At night**, the ionosphere weakens and the D layer vanishes: use **lower** frequencies (7, 3.5, 1.8 MHz).

### Skip distance and skip zone

A sky wave comes back down a long way from the transmitter. Meanwhile, the ground wave has already died out close to the transmitter. Between the end of the ground wave and the point where the sky wave first lands is a **skip zone** (dead zone) where the signal cannot be heard at all. The **skip distance** is the distance from the transmitter to where the sky wave first returns.

Analogy: skipping a flat stone across a pond. It touches down far from your hand, and the water between your hand and the first splash is untouched.

A skip zone is never seen at very low and medium frequencies, is often present on HF, and is always present on the upper HF bands. Signals can also hop several times between ionosphere and ground to go round the world.

### Fading

A signal often arrives by more than one path (ground wave plus sky wave, or two sky-wave hops). The paths change length as the ionosphere moves, so the waves sometimes add and sometimes cancel, and the signal swells and fades.

**Selective fading** affects different frequencies within one signal differently, so the sidebands of an AM signal fade at different times and the audio is distorted.

Remedies: **AGC/AVC** in the receiver smooths slow fading. **Diversity reception** uses two antennas spaced apart (**space diversity**) or two frequencies (**frequency diversity**) and picks the stronger at each moment.

### The troposphere (General Grade)

The troposphere is the lowest layer of the atmosphere, where all weather happens. It reaches about 16–18 km over the equator and 6–8 km over the poles, taller in summer than in winter. Temperature falls by about 6.5°C for every kilometre of height (the **normal lapse rate**). Its upper boundary is the **tropopause**, where temperatures can drop below −55°C.

Why it matters for radio: sometimes a layer of warm air sits on top of cooler air (a **temperature inversion**). VHF and UHF signals can get trapped in this layer, a **tropospheric duct**, and travel hundreds of kilometres beyond the normal horizon. Along India's coasts, hams sometimes work stations several hundred kilometres away on 2 m when this happens.

## Worked examples

**1. Radio horizon.** An antenna 16 m high: d ≈ 4.12 × √16 = 4.12 × 4 ≈ **16.5 km** to the radio horizon over flat ground.

**2. Which propagation?** 7100 kHz signal heard 1500 km away: **ionospheric (sky wave)** propagation.

**3. Day or night band?** To talk 2000 km at noon, choose **14 MHz** rather than 3.5 MHz, which the D layer absorbs by day.

**4. Which band is a 15 mm wave in?** f = 300 ÷ 0.015 MHz = 20,000 MHz = 20 GHz. That is in **SHF** (3–30 GHz), not EHF. Millimetre waves (EHF) start below 10 mm.

## Real world and fun facts

- In 1901, Guglielmo Marconi received a radio signal across the Atlantic. Nobody yet knew about the ionosphere, which is what made it possible.
- In the 1920s, experts thought short waves (below 200 m) were useless for long distance and handed them to amateurs. Hams then proved short waves could span the globe, and the professionals moved in.
- Medium-wave AM stations reach much further at night because the absorbing D layer vanishes. That is why distant AM stations appear on your radio after dark.
- Huge solar flares can cause sudden HF blackouts within minutes as extra X-rays strengthen the D layer and swallow signals.
- The 6 m band is nicknamed the "magic band" because patchy, intense E-layer clouds (sporadic E) can suddenly open it up for contacts over 1000–2000 km.

## Exam traps and memory tricks

> [!WARNING]
> - The ionosphere has **D, E, F1, F2** layers. D is the lowest (\~70 km) and absorbs. **F2** is the most important for HF.
> - At night D and E disappear; F1 and F2 **merge** into one F layer.
> - Skip zone: the gap between where ground wave ends and sky wave returns. Skip distance: transmitter to first sky-wave return. It is **not** about the receiver.
> - 7100 kHz (HF) travels long distances by **ionospheric** propagation.
> - VHF/UHF: line of sight. Height matters more than power.
> - 30–300 MHz is **VHF**; 300–3000 MHz is **UHF**.
> - Fading remedies: AVC and diversity reception.
> - Troposphere: weather layer, temperature falls with height, tropopause at the top.

## Quick check

1. Which propagation mode does medium-wave broadcasting rely on by day?
2. Why is a high antenna important on 2 m?
3. Name the ionospheric layers in order of height.
4. Which layer absorbs low HF by day?
5. What happens to the D and F layers at night?
6. Define the skip zone.
7. Should you use a higher or lower HF frequency at night?
8. What is the troposphere, and what is its upper boundary called?

<details markdown>
<summary>Answers</summary>

1. Ground wave. 2. VHF is line of sight, so range depends on the horizon, which depends on height. 3. D, E, F1, F2. 4. D layer. 5. D disappears; F1 and F2 merge into one F layer. 6. The area between where the ground wave fades out and the sky wave first returns, where no signal is heard. 7. Lower. 8. The lowest atmospheric layer, where weather happens; the tropopause.

</details>
