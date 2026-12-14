---
title: "9. Modulation and demodulation"
---

# Module 9: Modulation and demodulation

<audio controls preload="none" src="https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep09-modulation-demodulation.mp3"></audio>

Podcast: [listen to episode 9](https://github.com/decoded-cipher/asoc-exam-prep/releases/download/podcast-v1/ep09-modulation-demodulation.mp3) · [read the script](../podcast/scripts/ep09-modulation-demodulation.md)

Modulation is how you put your voice (or Morse, or data) onto a radio wave. Demodulation is how the receiver takes it off again. The mode you choose, AM, FM, SSB or CW, decides how far you can talk, how clear you sound and how much of the band you use. Manual pages 65–67 and 76, plus General Grade pages 90–93.

## The big idea: a message riding a truck

Your voice is low-frequency audio, roughly 300 to 3000 Hz for speech. It cannot travel far as a radio wave by itself. So we generate a high-frequency radio wave, the **carrier**, that travels well, and we load the audio onto it by changing something about it. The carrier is the truck; the audio is the cargo; **modulation** is the loading; **demodulation** (also called **detection**) is the unloading at the other end.

### Why not just transmit the audio directly?

- **Antenna size**: an efficient antenna is about a quarter or half a wavelength long. At 1 kHz the wavelength is 300 km, so the antenna would be tens of kilometres long. At 7 MHz it is about 10–20 m.
- **Sharing**: every station's audio covers the same 300–3000 Hz, so they would all interfere. Putting each on its own carrier frequency lets thousands share the spectrum, and lets receivers tune one at a time.

## Concepts, step by step

A sine wave has three things you can change: its **amplitude** (height), its **frequency** (how fast it repeats), and its **phase** (its timing). Each gives a family of modulation.

### Amplitude modulation (AM)

The carrier's **amplitude** rises and falls in step with the audio. Its frequency stays fixed.

![The same voice signal carried by AM and by FM](images/09-1-the-same-voice-signal-carried-by-am-and.png)

*AM changes the wave's height; FM changes its spacing.*

In AM the outline of the wave (dashed) traces the voice. In FM the outline stays flat, and the waves bunch up and spread out instead. Noise mostly changes a signal's height, which is why FM sounds cleaner.

Analogy: signalling with a torch by making it brighter and dimmer.

When a carrier at frequency fc is modulated by a tone fm, two new frequencies appear, called **sidebands**:

- **Upper sideband (USB)** at fc + fm
- **Lower sideband (LSB)** at fc − fm

Speech is many tones at once, so you get a band of frequencies above and below the carrier. **AM bandwidth = 2 × the highest audio frequency.** For 3 kHz speech, about 6 kHz.

**Modulation depth** says how hard the audio drives the carrier, as a percentage. At 100% the amplitude just touches zero at the troughs. Above 100% (**over-modulation**) the wave is chopped, causing distortion and **splatter** that spreads onto neighbouring frequencies. Amateur rules forbid over-modulation.

AM's weakness: the carrier takes about two-thirds of the transmitted power and carries **no information**, and both sidebands carry the **same** information. Also, most noise (lightning crashes, car ignition) is amplitude noise, so AM picks it up readily.

### Single sideband (SSB)

If the carrier carries nothing and the two sidebands are copies, why send all three? SSB removes the carrier and one sideband and transmits only the other.

![Spectrum of an AM signal and what SSB keeps](images/09-2-spectrum-of-an-am-signal-and-what-ssb.png)

*AM sends a carrier and two mirror-image sidebands; SSB keeps just one.*

The sidebands slope because speech has its loudest parts at the lower audio frequencies, which sit closest to the carrier. The lower sideband is the upper one flipped like a mirror image.

- **Half the bandwidth** of AM (about 2.4–3 kHz), so twice as many stations fit in a band, and less noise gets into the receiver.
- **All the power goes into useful signal**, so it reaches much further than AM for the same transmitter.
- The receiver must re-insert a carrier to recover the voice, using a **product detector** and a local oscillator.

SSB is the main voice mode on the HF amateur bands. Its emission code is **J3E** (suppressed carrier). Hams normally use **LSB below 10 MHz** (160, 80, 40 m) and **USB above** (20 m and up), a convention rather than a rule.

### Frequency modulation (FM)

The carrier's **frequency** shifts up and down in step with the audio, while its **amplitude stays constant**. Louder audio gives a bigger shift (**deviation**); higher-pitched audio makes it shift faster.

Analogy: a singer gliding the pitch up and down while keeping the volume the same.

Because the information is in the frequency, the receiver can clip off all amplitude changes with a **limiter**, and with them most of the noise. That is why FM sounds so clean.

- FM produces many sidebands, spaced at the audio frequency, so it needs **more bandwidth** than AM.
- **Modulation index** = deviation ÷ audio frequency. It is inversely proportional to the modulating frequency.
- Increasing deviation widens the bandwidth but the **transmitted power stays the same**.
- Amateurs use **narrowband FM** (F3E) on VHF and UHF, typically ±5 kHz deviation, for local talk and repeaters.

Fun fact: FM has a **capture effect**. If two stations are on the same channel, the receiver locks onto the stronger one and largely ignores the weaker, instead of mixing both as AM does.

### Phase modulation (PM)

The carrier's **phase** is shifted in step with the audio. Changing phase also momentarily changes frequency, so PM and FM are close cousins, and together they are called **angle modulation**. Many "FM" radios actually generate PM.

### AM vs FM at a glance

|  | AM | FM |
| --- | --- | --- |
| What changes | Amplitude | Frequency |
| Amplitude | Varies | Constant |
| Sidebands | Two (fc ± fm) | Many (fc ± fm, ±2fm, ±3fm…) |
| Bandwidth | Narrower | Wider |
| Power | Rises with modulation depth | Constant |
| Noise | More noise, lower fidelity | Less noise, higher fidelity |
| Modulation index | Independent of audio frequency | Inversely proportional to audio frequency |

### CW and pulse modulation

- **CW (continuous wave, Morse)**: the carrier is simply switched on and off by a key. It is the simplest and **narrowest** mode, a few hundred hertz at most, which is why it gets through when nothing else will. Emission code **A1A**.
- **Pulse modulation**: the signal is sent as short bursts separated by long gaps. **Radar** uses it; a pulse might last 1 microsecond and repeat 1000 times a second, so the **peak power is far higher than the average power**. **PCM (pulse code modulation)** turns an analog signal into coded on/off pulses, the basis of digital audio and telephony.

### Demodulation

| Mode | Demodulator | How it works |
| --- | --- | --- |
| AM | Diode (envelope) detector | The diode keeps only one half of the wave; a capacitor smooths away the RF and leaves the audio outline (envelope) |
| SSB | Product detector | Mixes the signal with a locally generated carrier to recover the audio |
| CW | BFO with a detector | The beat frequency oscillator turns the on/off carrier into an audible tone |
| FM | Discriminator (or ratio detector) | Converts frequency changes into voltage changes |

The word **modem** is short for **mod**ulator-**dem**odulator, the same idea used for data over phone lines or radio.

## Worked examples

**1. AM sidebands.** A 7100 kHz carrier is modulated by a 1 kHz tone. Sidebands at **7099 kHz** and **7101 kHz**; bandwidth **2 kHz**.

**2. Bandwidth of voice modes.** Speech up to 3 kHz: AM needs about **6 kHz**, SSB about **3 kHz**.

**3. FM modulation index.** Deviation 5 kHz, audio 2.5 kHz. Index = 5/2.5 = **2**.

**4. Antenna size argument.** A quarter-wave antenna at 1 kHz would be 300 km ÷ 4 = **75 km** long. At 145 MHz it is about 0.5 m.

## Real world and fun facts

- AM broadcasting began in the 1920s; FM was invented by Edwin Armstrong in the 1930s to beat static.
- All India Radio's medium-wave stations are AM; the FM stations in your city sit between 88 and 108 MHz.
- Morse (CW) at 5 W can often cross continents when 100 W of SSB voice cannot be heard, because all its energy is squeezed into a tiny bandwidth.
- Wi-Fi and mobile phones use advanced combinations of amplitude and phase modulation to pack many bits into each change of the wave.

## Exam traps and memory tricks

> [!WARNING]
> - Modulation means the **audio (low) frequency rides on the carrier (high) frequency**; the signal frequency is less than the carrier frequency.
> - AM sidebands: **fc + fm** and **fc − fm**.
> - SSB: carrier **and** one sideband removed; bandwidth halved; emission J3E.
> - FM: amplitude constant, less noise, more bandwidth, power constant.
> - Modulation index in FM is **inversely** proportional to the modulating frequency; in AM it is independent of it.
> - Pulse transmissions: peak power **much greater** than average power.
> - Demodulation = detection. AM uses a diode detector, FM a discriminator, SSB a product detector.

## Quick check

1. Give two reasons we put audio on a high-frequency carrier.
2. What changes in AM, and what stays constant?
3. A 14,200 kHz carrier is modulated with a 2 kHz tone. Where are the sidebands?
4. Why is SSB more efficient than AM?
5. Why is FM less affected by noise?
6. What is the narrowest mode?
7. Which detector is used for FM?
8. What happens if an AM transmitter is over-modulated?

<details markdown>
<summary>Answers</summary>

1. Practical antenna size, and so many stations can share the spectrum. 2. Amplitude changes; frequency stays constant. 3. 14,198 kHz and 14,202 kHz. 4. No power is wasted on the carrier or a duplicate sideband, and it uses half the bandwidth. 5. The information is in frequency, so a limiter can strip away amplitude noise. 6. CW (Morse). 7. Discriminator (or ratio detector). 8. Distortion and splatter onto neighbouring frequencies.

</details>
