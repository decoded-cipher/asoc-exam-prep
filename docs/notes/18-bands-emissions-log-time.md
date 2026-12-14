---
title: "18. Bands, emissions, logbook and time"
---

# Module 18: Bands, emissions, logbook and time (Section B)

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep18-bands-emissions-log-time.mp3"></audio>

Podcast: [listen to episode 18](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep18-bands-emissions-log-time.mp3) · [read the script](../podcast/scripts/ep18-bands-emissions-log-time.md)

This module covers the facts and figures of Section B: which frequencies you may use, how modes are labelled (emission codes), the logbook and equipment register, repeaters, satellites, beacons, and converting between Indian time and UTC. Manual pages 126–131.

## The big idea: your lane, your vehicle, your logbook

- **Bands** are the lanes you are allowed to drive in.
- **Emission codes** describe the vehicle: Morse, voice, data, pictures.
- **Power limits** are the speed limit.
- The **logbook** is your trip record, which an inspector can ask to see.

## Concepts, step by step

### Frequency bands (recap)

| Band | Range (lower limit exclusive, upper inclusive) | Metric name |
| --- | --- | --- |
| VLF | 3–30 kHz | Myriametric waves |
| LF | 30–300 kHz | Kilometric |
| MF | 300–3000 kHz | Hectometric |
| HF | 3–30 MHz | Decametric |
| VHF | 30–300 MHz | Metric |
| UHF | 300–3000 MHz | Decimetric |
| SHF | 3–30 GHz | Centimetric |
| EHF | 30–300 GHz | Millimetric |

### Emission codes: the three-character label

Every transmission is classified by a code of at least three characters (ITU Appendix 1). Emissions are designated by their **necessary bandwidth** and their **classification**.

![Decoding the emission code J3E](images/18-1-decoding-the-emission-code-j3e.png)

*An emission code answers how, with what, and what for.*

Read any code left to right with the same three questions, then check yourself against the tables below.

| Position | Describes | Common values |
| --- | --- | --- |
| **1st symbol** | **Type of modulation of the main carrier** | A = AM double sideband; H = SSB full carrier; R = SSB reduced carrier; J = SSB suppressed carrier; F = frequency modulation; G = phase modulation; P = pulse; N = unmodulated |
| **2nd symbol** | **Nature of the signal(s) modulating the carrier** | 0 = nothing; 1 = digital, no subcarrier; 2 = digital, with a modulating subcarrier; 3 = single analog channel |
| **3rd symbol** | **Type of information sent** | A = telegraphy for aural reception (Morse by ear); B = telegraphy for automatic reception (RTTY); C = facsimile; D = data; E = telephony (voice); F = television |

Now you can decode any code yourself:

| Code | Decoded | Everyday name |
| --- | --- | --- |
| A1A | AM, digital without subcarrier, Morse by ear | **CW / Morse** |
| A2A | AM, digital with a tone subcarrier, Morse by ear | Tone-modulated Morse (MCW) |
| A3E | AM, analog, voice | **AM voice** |
| H3E | SSB full carrier, analog, voice | SSB with full carrier |
| R3E | SSB reduced carrier, analog, voice | SSB with reduced carrier |
| J3E | SSB suppressed carrier, analog, voice | **Normal SSB** |
| F3E | FM, analog, voice | **FM voice** (narrowband) |
| F1B | FM, digital, automatic telegraphy | RTTY by FSK |
| F2B | FM, digital with subcarrier, automatic telegraphy | RTTY by AFSK |
| A3C / F3C | AM / FM, analog, facsimile | Fax |
| A3F | AM, analog, television | Fast-scan TV |

> [!TIP]
> Memory trick: the 1st symbol says **how** (modulation), the 2nd says **with what** (signal type), the 3rd says **what for** (information).

### Authorised bands (as given in the manual)

| Band | Frequencies | Notes |
| --- | --- | --- |
| 160 m | 1800–1825 kHz |  |
| 80 m | 3500–3700 kHz | Shared, primary basis |
| 75 m | 3890–3900 kHz | Shared, primary basis |
| 40 m | 7000–7200 kHz |  |
| 30 m | 10100–10150 kHz | Non-interference, non-protection basis |
| 20 m | 14000–14350 kHz |  |
| 17 m | 18068–18168 kHz | Non-interference, non-protection basis |
| 15 m | 21000–21450 kHz | Non-interference, non-protection basis |
| 12 m | 24890–24990 kHz |  |
| 10 m | 28000–29700 kHz |  |
| 6 m | 50–52 MHz |  |
| 2 m | 144–146 MHz |  |
| 70 cm | 434–438 MHz | Secondary basis |
| 5 cm | 5725–5840 MHz | Secondary basis |

**Primary** basis: amateurs share the band as a main user. **Secondary**: amateurs must not interfere with primary users and must accept interference from them. **Non-interference, non-protection**: you must not cause interference and get no protection from it.

**Power and modes**

|  | Restricted Grade | General Grade |
| --- | --- | --- |
| HF max DC input power | 50 W | 400 W |
| VHF/UHF max power | 10 W on 2 m | 25 W |
| HF modes | Voice: A3E, H3E, J3E, R3E | Morse, voice, RTTY, fax and TV: A1A, A2A, A3E, H3E, J3E, R3E, F1B, F2B, F3E, F3C, A3C, A3F |
| VHF modes | F1B, F2B, F3E, F3C | F1B, F2B, F3E, F3C |

Old Grade II licensees may also use Morse (A1A and A2A) on certain bands. Check current WPC rules for any changes since the manual was printed.

### Frequency control

Your transmitter must be accurately tuned so no energy goes outside the authorised bands, and the station must have a reliable frequency-measuring device (Module 11). Remember a signal has width: an SSB signal on 7.199 MHz upper sideband would spill above 7.200 MHz.

### Repeaters

A **repeater** is an amateur station that receives on one frequency and simultaneously retransmits on another. Placed on hilltops or tall buildings, it greatly extends the range of handhelds and mobiles, mostly on VHF.

The standard **shift** (offset) between a 2 m repeater's input and output is **600 kHz**. For example, a repeater that transmits on 145.600 MHz might listen on 145.000 MHz. Your radio switches automatically when set to the right offset.

### Amateur satellite service and beacons

- The **amateur satellite service** uses stations on satellites for the same purposes as the amateur service. An amateur satellite is a repeater in space, open to amateurs in all countries, known as **OSCAR** (Module 15).
- An **amateur radio beacon** transmits a carrier with identification at regular intervals, either directionally or in all directions. Hearing a distant beacon tells you a band is open to that region.

### The logbook

Every transmission must be recorded in a **bound book** (not loose sheets), in date order, showing:

1. Date and time of start and end of each contact, in **IST, 24-hour format** (as per the manual)
2. Callsigns of stations contacted
3. Frequency or band used
4. Mode and power used
5. Temporary location, for mobile or portable operation
6. A brief summary of the communication

No gaps between entries, and each entry is initialled. If another amateur operates your station, they sign the log with their name, callsign and licence number. Keep the log for **one year from the date of the last entry**.

### The equipment register

A register of all radio equipment you own or use: serial number, description, make, model and chassis number, where and when you got it (or "self made" if you built it), and if sold or transferred, to whom, when, and their licence number.

### Hours of operation codes

| Code | Meaning |
| --- | --- |
| **HX** | No specific working hours (used intermittently). **Amateur radio is HX** |
| HJ | Sunrise to sunset (day frequency) |
| HN | Sunset to sunrise (night frequency) |
| H24 | Continuous, 24 hours |

### Standard time and frequency stations

Some stations broadcast only precise time signals on precise frequencies, commonly **5, 10 and 15 MHz**. By listening you can check your clock, calibrate your receiver and judge propagation. India's station has the callsign **ATA**, in New Delhi, run by the **National Physical Laboratory (NPL)**. The best-known abroad is WWV in the USA.

### IST and UTC

**UTC** (Coordinated Universal Time, the same as GMT for our purposes) is the world's reference time. **IST is 5 hours 30 minutes ahead of UTC.**

- IST to UTC: **subtract** 5:30.
- UTC to IST: **add** 5:30.

| IST | UTC |
| --- | --- |
| 05:30 | 00:00 |
| 10:00 | 04:30 |
| 15:30 | 10:00 |
| 22:30 | 17:00 |
| 02:00 | 20:30 (previous day) |

Watch the date change: early morning IST is still the previous day in UTC.

## Real world and fun facts

- India has no daylight saving time, so the 5:30 difference is the same all year. Countries like the UK shift by an hour in summer, so their difference from India changes.
- India is one of the few countries with a half-hour time offset; Nepal is at UTC +5:45.
- International hams log in UTC so everyone's records match; for the ASOC exam, the answer is IST.
- A 10 m beacon heard from Australia in the afternoon is a quick sign that the band is worth trying.

## Exam traps and memory tricks

> [!WARNING]
> - 1st symbol = type of modulation of the main carrier; 3rd symbol = type of information.
> - A1A = Morse; J3E = SSB suppressed carrier; F3E = FM voice; A3E = AM voice; F1B = RTTY.
> - 40 m in India: **7.000–7.200 MHz**. 20 m: **14.000–14.350 MHz**. 70 cm: **434–438 MHz**.
> - Restricted Grade: **50 W** on HF, **10 W** on 144–146 MHz.
> - Repeater shift on VHF: **600 kHz**.
> - Log in **IST**, kept **one year from the last entry**, in a **bound** book.
> - HX = no fixed hours (amateurs); HJ = day; HN = night; H24 = all day.
> - Standard time station in India: **ATA**, run by **NPL**.
> - IST = UTC + 5:30.

## Quick check

1. What does each of the three emission symbols describe?
2. Decode J3E and F3E.
3. What is the 20 m band in India?
4. What is the maximum HF power for a Restricted Grade licensee?
5. What is the standard repeater shift on 2 m?
6. List four things a log entry must contain.
7. It is 21:00 IST. What is the UTC time?
8. Which organisation runs India's standard time station, and what is its callsign?

<details markdown>
<summary>Answers</summary>

1. Type of modulation of the main carrier; nature of the modulating signal; type of information. 2. J3E: SSB suppressed carrier voice. F3E: FM voice. 3. 14,000–14,350 kHz. 4. 50 W. 5. 600 kHz. 6. Any four of: date and times (IST), callsign worked, frequency or band, mode and power, temporary location, summary. 7. 15:30 UTC. 8. National Physical Laboratory; ATA.

</details>
