---
title: Exam study guide
nav_order: 3
---

# ASOC Exam Study Guide

## The exam and what the manual covers

This guide is built on the NIAR (Hyderabad) Study Manual for the ASOC Restricted and General Grade exams, 147 pages, edition dated January 2022. It covers the full syllabus: theory (Section A), regulations (Section B), Morse (General only), plus a model paper.

|  | Restricted Grade | General Grade |
| --- | --- | --- |
| Written test | 1 hour, 100 marks, multiple choice | 2 hours, 100 marks, multiple choice |
| Pass mark | 40% in each section, 50% overall | 50% in each section, 60% overall |
| Morse test | None | Receive and send at 8 wpm for 5 minutes |
| Callsign prefix | VU3 | VU2 |
| HF power (DC input) | 50 W | 400 W |

Engineering or science graduates (or diploma holders) who studied electronics or telecom are exempt from Section A. Minimum age is 12.

| Manual pages | Topic | Exam section |
| --- | --- | --- |
| 5–13 | FAQ, syllabus, exam rules | Background |
| 14–88 | Electricity, components, AC, semiconductors, rectifiers, amplifiers, oscillators, modulation, receivers, transmitters, propagation, aerials (with exercises) | Section A, both grades |
| 89–114 | Analog vs digital, fax and SSTV, pulse modulation, demodulation, transformer losses, transistor configurations, power supplies, troposphere, antenna radiation, satellites | Section A, General only |
| 115–133 | Licensing rules, phonetics, Q codes, abbreviations, callsigns, distress signals, RST, bands and emissions, logbook, QSL, time | Section B, both grades |
| 134–137 | Morse code timing, learning tips, code table | Part II, General only |
| 138–146 | Model question paper and 50 regulation Q&As | Practice |

## Section A: theory to know cold

Most theory questions test a formula, a definition, or which-is-bigger reasoning. Learn these and you can answer the bulk of them.

**Formulas**

| Quantity | Formula | Remember |
| --- | --- | --- |
| Ohm's law | V = I × R | 250 V across 10 Ω gives 25 A |
| Power | P = V × I = I²R = V²/R | Higher-wattage bulb at same voltage has lower R |
| Resistance of a wire | R = ρL/A | Stretch to double length: area halves, so R becomes 4× |
| Series resistors | R = R1 + R2 + … | Same current through each |
| Parallel resistors | 1/R = 1/R1 + 1/R2 + … | Same voltage across each; total is below the smallest |
| Capacitors | Series like parallel resistors; parallel just add | Opposite of resistors |
| Capacitance | C = KA/d | Bigger plates or thinner dielectric raise C |
| Inductive reactance | XL = 2πfL | Rises with frequency |
| Capacitive reactance | XC = 1/(2πfC) | Falls with frequency |
| Impedance (R and L) | Z = √(R² + X²) | Power factor = R/Z = cos φ |
| Resonance | f = 1/(2π√LC) | Radio shortcut: LC = 25330/f² (MHz, µH, pF) |
| Sine wave | RMS = 0.707 × peak; average = 0.637 × peak |  |
| Transformer | Vs/Vp = Ns/Np; Vp×Ip = Vs×Is | Turns ratio = √(impedance ratio) |
| Wavelength | λ (m) = 300 / f (MHz) | 30 MHz = 10 m; half-wave dipole for 7.1 MHz ≈ 20 m |
| Superhet IF | IF = LO − signal; image = signal + 2×IF | Standard IF is 455 kHz |
| Decibels | 3 dB = 2×, 6 dB = 4×, 10 dB = 10× power |  |

**Components and devices**

- Resistor colour code: Black 0, Brown 1, Red 2, Orange 3, Yellow 4, Green 5, Blue 6, Violet 7, Grey 8, White 9. Gold ±5%, silver ±10%, none ±20%. Yellow-violet-orange-silver = 47 kΩ ±10%.
- Conductance is 1/R, unit mho (siemens). Resistivity is in ohm-metre. Metal resistance rises with temperature; semiconductor resistance falls.
- Transformer losses: copper (I²R in windings), hysteresis and eddy current (in the core). Laminating the core cuts eddy currents.
- Doping: group V (phosphorus, arsenic, antimony) gives N-type; group III (boron, aluminium, gallium, indium) gives P-type.
- Diode forward voltage: about 0.6–0.7 V silicon, 0.2–0.3 V germanium. Forward bias narrows the depletion layer; reverse bias widens it.
- Transistor as amplifier: base-emitter forward biased, collector-base reverse biased. Emitter is heavily doped, base thin and lightly doped. β = Ic/Ib.
- Common emitter: highest power gain, output 180° out of phase. Common collector (emitter follower): high input, low output impedance. Common base: good at RF, current gain below 1.
- Amplifier classes: A conducts 360° (lowest distortion, least efficient); B 180°; AB between; C under 180° (85–90% efficient, RF only, too distorted for audio).
- Oscillator = amplifier with positive feedback. Hartley taps the coil, Colpitts taps the capacitors, crystal oscillators are the most stable (Q around 10,000).
- Rectifiers: half-wave uses 1 diode, 40.6% efficient; full-wave 81.2%, ripple at twice mains (100 Hz on 50 Hz). Bridge uses 4 diodes and needs no centre tap.

**Receivers and transmitters**

- Sensitivity = picks up weak signals. Selectivity = rejects nearby stations. Fidelity = faithful reproduction.
- AGC (also called AVC) evens out strong and weak signals. Squelch mutes the speaker when there is no carrier. A BFO makes CW (Morse) audible.
- Image interference is reduced by RF tuning ahead of the mixer. SSB uses a product detector; FM uses a discriminator; AM uses a diode envelope detector.
- SSB transmitter: balanced modulator removes the carrier, a filter removes one sideband, halving bandwidth. The buffer amplifier isolates the oscillator to prevent chirp.
- AM: two sidebands at carrier ± audio. FM: amplitude constant, many sidebands, less noise.

**Propagation and aerials**

- Bands: VLF 3–30 kHz, LF 30–300 kHz, MF 300–3000 kHz, HF 3–30 MHz, VHF 30–300 MHz, UHF 300–3000 MHz, SHF 3–30 GHz, EHF 30–300 GHz.
- Ionosphere layers: D (\~70 km, absorbs, gone at night), E (\~100 km, gone at night), F1 (\~180 km) and F2 (250–400 km), which merge into one F layer at night. F2 does most long-distance HF reflection.
- Ground wave, sky wave (via ionosphere), space wave (line of sight, VHF and up). Skip zone = the gap between where ground wave ends and sky wave returns.
- Half-wave dipole: \~72 Ω at centre, current maximum at centre, voltage maximum at the ends. Folded dipole: \~288 Ω, matches 300 Ω line.
- Yagi: driven element, longer reflector behind, shorter directors in front. Polarisation follows the electric field. Helical antennas give circular polarisation; radar uses parabolic dishes.
- Tune an antenna for minimum SWR (minimum reflected power).

**General Grade extras**

- Digital signals tolerate noise better than analog. Pulse modulation (PCM) turns analog into coded pulses.
- Fax and slow-scan TV (SSTV) fit into a 3 kHz voice channel; commercial TV needs about 6 MHz.
- Satellites: geostationary orbits the equator once per 24 hours; low earth orbit is \~400 km with a \~90 minute period. Apogee is farthest, perigee nearest. Uplink and downlink use different frequencies via a transponder. Doppler shift matters for fast-moving satellites. Amateur satellites are called OSCAR.

## Section B: regulations to memorise

Section B is pure recall, so it is the easiest place to bank marks. Nearly every question in the manual's model paper comes from the lists below.

**Licensing**

- Licences are issued by the WPC Wing (Wireless Planning & Coordination), Department of Telecommunications, Ministry of Communications. International rules come from the ITU (International Telecommunication Union).
- Two grades: Restricted (VU3 callsigns) and General (VU2). Minimum age 12; reciprocal licences for foreigners need age 18 and run for 1 year or the visa period, whichever is shorter.
- Amateur service = self-training, intercommunication and technical investigation, with no money involved.
- Forbidden: news, music, broadcasts, advertising, business, politics, religion, indecent language, coded messages. Messages must be plain language.
- Third-party messages only when normal telecom has failed in a calamity, and only from or to District Collectors or officials they authorise.
- India's callsign blocks: ATA–AWZ, VTA–VWZ, 8TA–8YZ. Mobile suffix MO, ship suffix MS.
- Give your callsign at the start and end of each contact and at least every 10 minutes.
- Logbook: bound book, times in IST 24-hour, keep for 1 year from the last entry. Station must hold the original licence, logbook, a copy of the rules, and the equipment register.
- Licence: Rs 1000 for 20 years or Rs 2000 for life (per this manual). Exam fee Rs 100 per grade.

**Signals and priority** (highest first)

| Signal | Morse | Voice | Use |
| --- | --- | --- | --- |
| Distress | SOS ×3 | MAYDAY ×3 | Grave and imminent danger |
| Urgency | XXX ×3 | PAN PAN | Urgent safety message |
| Safety | TTT ×3 | SÉCURITÉ | Weather and navigation warnings |
| Test | VVV ×3 | 1, 2, 3, 4, 5 + callsign | Max 30 seconds; Q code QSV |

Distress frequencies: 500 kHz (Morse), 2182 kHz (voice), 156.8 MHz (VHF marine). If you hear distress traffic and cannot help, keep listening until help is assured.

**Q codes** (with ? it is a question, without it is a statement)

| Code | Meaning | Code | Meaning |
| --- | --- | --- | --- |
| QRA | Name of station | QRZ | Who is calling me? |
| QRG | Exact frequency | QSA | Signal strength (1–5) |
| QRH | Does my frequency vary? | QSB | Signal fading |
| QRI | Tone of transmission | QSL | I confirm receipt |
| QRK | Readability (1–5) | QSO | I can contact … directly |
| QRL | Are you busy? / frequency in use | QSU | Reply on this frequency |
| QRM | Man-made interference | QSV | Send a series of VVV (test) |
| QRN | Atmospheric noise (static) | QSW | I will send on this frequency |
| QRO | Increase power | QSX | Listen on … |
| QRS | Send slower | QSY | Change frequency |
| QRT | Stop transmitting | QSZ | Send each word twice |
| QRU | Nothing for you | QTC | I have a message for you |
| QRV | Are you ready? | QTH | Location |
| QRW | Tell … I am calling | QTR | Exact time |
| QRX | Wait; I will call back at … | QUM | Distress traffic is over |

**Abbreviations**: AA all after, AB all before, AR end of message, AS wait, BK break, C yes, CFM confirm, CL closing down, CQ general call, DE this is, K go ahead, NIL nothing for you, OK all correct, R received, TU thank you, VA end of contact, WA word after, WB word before, 73 best regards, 55 good luck, OM male operator, YL female operator.

**Phonetics**: Alfa, Bravo, Charlie, Delta, Echo, Foxtrot, Golf, Hotel, India, Juliett, Kilo, Lima, Mike, November, Oscar, Papa, Quebec, Romeo, Sierra, Tango, Uniform, Victor, Whiskey, X-ray, Yankee, Zulu. Digits: Nadazero, Unaone, Bissotwo, Terrathree, Kartefour, Pantafive, Soxisix, Setteseven, Oktoeight, Novenine.

**RST reports**: Readability 1–5, Strength 1–9, Tone 1–9. Voice uses only RS (59 = perfectly readable, extremely strong); Morse adds T (599).

**Emission codes**: first symbol = modulation of the main carrier, second = nature of the modulating signal, third = type of information.

| Code | Mode |
| --- | --- |
| A1A | Morse (CW) |
| A2A | Tone-modulated Morse |
| A3E | AM voice |
| J3E | SSB, suppressed carrier (normal SSB) |
| H3E / R3E | SSB, full / reduced carrier |
| F3E | FM voice |
| F1B / F2B | RTTY (FSK / AFSK) |
| A3C / F3C | Facsimile |
| A3F | Fast-scan TV |

**Bands and power** (per this manual)

| Band | Frequencies |
| --- | --- |
| 160 m | 1800–1825 kHz |
| 80 m | 3500–3700 kHz |
| 75 m | 3890–3900 kHz |
| 40 m | 7000–7200 kHz |
| 30 m | 10100–10150 kHz |
| 20 m | 14000–14350 kHz |
| 17 m | 18068–18168 kHz |
| 15 m | 21000–21450 kHz |
| 12 m | 24890–24990 kHz |
| 10 m | 28000–29700 kHz |
| 6 m | 50–52 MHz |
| 2 m | 144–146 MHz |
| 70 cm | 434–438 MHz |
| 5 cm | 5725–5840 MHz |

Power (DC input): General 400 W on HF and 25 W on VHF/UHF. Restricted 50 W on HF (voice modes only) and 10 W on 2 m.

**Operating procedure**

- Listen first; only call when the frequency is clear.
- General call: CQ ×3, DE (Morse) or THIS IS (voice), your callsign ×3, then AR K. Repeat at most 3 times at 2-minute intervals, then wait 10 minutes.
- End a message with AR (Morse) or OVER (voice). End the contact with VA (Morse) or OUT (voice).
- Use minimum power needed. Avoid harmonics, key clicks, over-modulation; class B (damped wave) emission is forbidden.
- Repeaters on VHF use a 600 kHz shift. Simplex = transmit and receive on the same frequency.
- QSL card = written confirmation of a contact.
- IST = UTC + 5:30. 10:30 pm IST = 1700 UTC; 1000 IST = 0430 UTC.
- India's time and frequency station ATA (New Delhi) is run by the National Physical Laboratory. Amateur hours code is HX (no fixed hours); HJ = day, HN = night, H24 = all day.
- Aerials must not cross power or phone lines and must meet civil aviation height limits.

## Morse test (General Grade only)

You must pass receiving and sending at 8 words per minute in the same sitting. Each test is 5 minutes of plain text, about 200 characters, with letters, figures and the punctuation full stop, comma, semicolon, break sign, hyphen and question mark.

- Receiving: more than 5 errors fails you, but 1 continuous minute with zero errors anywhere in the passage is a pass. No overwriting; strike out and write the correction above.
- Timing: dash = 3 dots, gap inside a letter = 1 dot, gap between letters = 3 dots, gap between words = 7 dots (the standard; the manual also says 5 in one place).
- Figures and punctuation count as 2 characters each; a word is 5 characters.
- Learn letters by sound, not by counting dots and dashes. Practise about 30 minutes daily, write in lower case, and skip a missed letter rather than dwelling on it.
- Send from the wrist, not the fingers, with the key firmly mounted. For practice, a tone of 800–1000 Hz is comfortable.

## Practice questions

Twenty-five questions in exam style, built from the manual. Try them before reading the key at the end.

**Section A: theory**

1. Which combination of 2 Ω, 3 Ω and 6 Ω gives 4 Ω? (a) all in parallel (b) 2 Ω in series with 3 Ω ∥ 6 Ω (c) 3 Ω in series with 2 Ω ∥ 6 Ω (d) all in series
2. A wire of resistance R is stretched to twice its length. Its new resistance is: (a) R/2 (b) 2R (c) 4R (d) R/4
3. Four equal resistors in parallel, compared with the same four in series, have a resistance ratio of: (a) 1/4 (b) 1/16 (c) 4 (d) 16
4. A transformer has 1000 primary turns and 50 secondary turns. With 230 V in, the output is about: (a) 4.6 V (b) 11.5 V (c) 46 V (d) 4600 V
5. The reactance of a 6.8 µH coil at 7 MHz is about: (a) 30 Ω (b) 150 Ω (c) 300 Ω (d) 690 Ω
6. At series resonance, the impedance is: (a) maximum (b) minimum and resistive (c) purely inductive (d) zero only for capacitors
7. A full-wave rectifier on 50 Hz mains has a ripple frequency of: (a) 25 Hz (b) 50 Hz (c) 100 Hz (d) 200 Hz
8. Adding which element to silicon makes N-type material? (a) boron (b) indium (c) phosphorus (d) aluminium
9. Which amplifier class is most efficient but unsuitable for audio? (a) A (b) AB (c) B (d) C
10. The most frequency-stable oscillator is: (a) RC (b) Hartley (c) Colpitts (d) crystal
11. A superhet with a 455 kHz IF and the LO above the signal is tuned to 7000 kHz. The image frequency is: (a) 6545 kHz (b) 7455 kHz (c) 7910 kHz (d) 455 kHz
12. A half-wave dipole for 14.2 MHz is roughly: (a) 5 m (b) 10.5 m (c) 21 m (d) 42 m
13. The ionospheric layer that absorbs HF by day and vanishes at night is: (a) D (b) F1 (c) F2 (d) troposphere
14. 145 MHz falls in the: (a) HF band (b) VHF band (c) UHF band (d) SHF band
15. In a Yagi antenna, the director is: (a) longer than the driven element (b) shorter than the driven element (c) the same length (d) behind the driven element

**Section B: regulations**

16. The Q code for "Who is calling me?" is: (a) QRL (b) QRZ (c) QTH (d) QSL
17. The voice urgency signal is: (a) MAYDAY (b) SÉCURITÉ (c) PAN PAN (d) CQ
18. When it is 2100 IST, UTC is: (a) 0230 (b) 1530 (c) 1630 (d) 2630
19. Emission J3E is: (a) Morse (b) AM voice (c) SSB with suppressed carrier (d) FM voice
20. Restricted Grade callsigns in India start with: (a) VU2 (b) VU3 (c) AT (d) 8T
21. The logbook must be kept for: (a) 6 months (b) 1 year from the last entry (c) 2 years (d) for ever
22. A test transmission may last at most: (a) 10 s (b) 30 s (c) 1 min (d) 10 min
23. While in a contact, you must give your callsign at least every: (a) 2 min (b) 5 min (c) 10 min (d) 30 min
24. Third-party messages are allowed: (a) never (b) any time (c) when normal telecom fails in a calamity, for authorised officials (d) for friends abroad
25. A Morse report of 599 means: (a) unreadable, weak, rough (b) perfectly readable, extremely strong, perfect tone (c) readable, fair signal, good tone (d) the operator is closing down

**Answer key**

| Q | Answer | Why |
| --- | --- | --- |
| 1 | b | 3 ∥ 6 = 2 Ω, plus 2 Ω = 4 Ω |
| 2 | c | Length doubles and area halves |
| 3 | b | R/4 divided by 4R = 1/16 |
| 4 | b | 230 × 50/1000 = 11.5 V |
| 5 | c | 2π × 7×10⁶ × 6.8×10⁻⁶ ≈ 299 Ω |
| 6 | b | XL and XC cancel |
| 7 | c | Two pulses per cycle |
| 8 | c | Group V donor |
| 9 | d | Conducts under half a cycle |
| 10 | d | Crystal Q around 10,000 |
| 11 | c | 7000 + 2 × 455 |
| 12 | b | 300/14.2 = 21.1 m, halved |
| 13 | a | D layer, \~70 km |
| 14 | b | VHF is 30–300 MHz |
| 15 | b | Reflector longer, director shorter |
| 16 | b |  |
| 17 | c | MAYDAY is distress |
| 18 | b | Subtract 5:30 |
| 19 | c |  |
| 20 | b | General is VU2 |
| 21 | b |  |
| 22 | b |  |
| 23 | c |  |
| 24 | c |  |
| 25 | b |  |

## Mistakes in the manual to watch for

The manual has a few typos and contradictions. Learn the correct versions below.

| Where | Manual says | Correct |
| --- | --- | --- |
| Model Q&A 44 (p. 146) | VHF is 300–3000 MHz | VHF is 30–300 MHz; 300–3000 MHz is UHF (the manual's own table on p. 126 is right) |
| Morse timing (p. 137) | Word gap is 5 dots | Word gap is 7 dots, as p. 135 says |
| Exercise answer (p. 133) | Signal strength 9 = strong | S9 = extremely strong; S8 = strong |
| Magnetism (p. 23) | 1 weber = 10 maxwell | 1 weber = 10⁸ maxwell |
| Model paper (p. 88) | Dipole impedance options 650, 720, 800 Ω | A half-wave dipole is about 72 Ω, so pick "None" if it appears this way |
| Receivers (p. 69) | IF is always 455 kHz | 455 kHz is the standard broadcast IF; communication receivers often use others. For multiple choice, pick 455 kHz |

The manual is dated 2022, so check current fees, bands, power limits and how to apply on the WPC Wing (Department of Telecommunications) website before your exam. The FAQ (pp. 5–9) and the model theory paper (pp. 138–144) are scanned images; the model paper is worth doing as a timed mock.
