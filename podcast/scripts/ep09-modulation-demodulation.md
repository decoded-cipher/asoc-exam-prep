---
title: "Episode 9: Modulation and demodulation"
parent: Podcast
nav_order: 9
---

# Ham Radio Study Hour, Episode 9: Modulation and demodulation

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 65 to 67 (modulation, AM, FM, PM, angle modulation, pulse modulation, demodulation) and General Grade pages 90 to 93 (analog and digital communication, need for modulation, pulse modulation and PCM, elementary idea of demodulation, AM and FM demodulation).
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. We've built amplifiers and oscillators. Now I want to actually put my voice on the air.

ASHA: That's exactly today's topic. Modulation is how you put your voice, or Morse, or data, onto a radio wave. Demodulation is how the receiver takes it off again.

And the General Grade syllabus has a whole section called Principles of Communications. It asks for an elementary idea of analog and digital communication, the need for modulation, amplitude, frequency and pulse modulation, and an elementary idea of demodulation. We'll cover all of it.

---

ASHA: Let's start with analog and digital, since the General Grade section opens with it.

Analog signals have continuous values. Think of a dimmer switch that can be set anywhere. Your voice coming out of a microphone is analog.

Digital signals are represented by binary numbers, ones and zeros. Like an ordinary light switch: on or off. Any value that doesn't quite fit gets rounded off.

DEV: Which is better?

ASHA: The manual lists the trade-offs. Analog signals make good use of bandwidth and are easy to handle mathematically. But they're less tolerant of noise. And the hardware has to be designed exactly for that particular signal. Change the signal, and you need new transmitters and receivers.

Digital signals are more tolerant of noise. But too much noise can completely corrupt them, flipping a one into a zero. The manual gives a dramatic example: imagine a single wrong bit in a position sent to a missile, and it misses by miles. Luckily, there are checks called checksums and C R Cs, which tell the receiver a bit is wrong and ask for it to be sent again.

The big advantage of digital: simple, standard hardware, and the signal can be handled in software, which is cheap to change. The manual concludes that digital communication has much higher flexibility, performance and efficiency.

DEV: So my phone, digital. My grandfather's radio, analog.

ASHA: Exactly.

---

ASHA: Now, the main idea. Imagine your voice is cargo, and it needs to travel a long distance. Your voice is low-frequency audio, roughly three hundred to three thousand hertz for speech. It can't travel far as a radio wave by itself.

So we generate a high-frequency radio wave that travels well. That's called the carrier, because it carries the audio through space. And we load the audio onto it by changing something about it.

The carrier is the truck. The audio is the cargo. Modulation is loading the truck. And demodulation, also called detection, is unloading it at the other end.

DEV: Why can't we just send the audio directly? Why the truck?

ASHA: Two reasons, and this is the "need for modulation" the syllabus asks about.

First, antenna size. An efficient antenna is about a quarter or half a wavelength long. At one kilohertz, the wavelength is three hundred kilometres. A quarter-wave antenna would be seventy-five kilometres long!

DEV: Seventy-five kilometres. That won't fit on my roof.

ASHA: At seven megahertz, it's about ten to twenty metres. At a hundred and forty-five megahertz, about half a metre.

Second, sharing. Every station's audio covers the same three hundred to three thousand hertz. If they all transmitted audio directly, they'd all interfere. Putting each on its own carrier frequency lets thousands of stations share the spectrum, and lets your receiver tune to one at a time.

The manual says it simply: transmission at audio frequencies is not practical. So oscillators produce constant-amplitude, high-frequency carrier waves, and the audio is superimposed on them.

---

ASHA: Now, a sine wave has three things you can change. Its amplitude, which is its height. Its frequency, how fast it repeats. And its phase, its timing. Each one gives a family of modulation.

The manual lists three types: amplitude modulation, frequency modulation and phase modulation. It also groups them into major systems: amplitude modulation, angle modulation, and pulse modulation.

---

ASHA: First, amplitude modulation, A M. The manual's definition: the amplitude of the carrier wave is made to vary in accordance with the audio frequency wave. The frequency stays fixed.

DEV: Like making a torch brighter and dimmer?

ASHA: Exactly that. And here's something important. When a carrier at frequency f c is modulated by an audio tone f m, two new frequencies appear. They're called sidebands.

The upper sideband is at f c plus f m. The lower sideband is at f c minus f m.

DEV: Example?

ASHA: A seven thousand one hundred kilohertz carrier, modulated by a one kilohertz tone. The sidebands are at seven thousand ninety-nine and seven thousand one hundred and one kilohertz. Total bandwidth, two kilohertz.

Speech has many tones at once, so you get a whole band of frequencies above and below the carrier. The rule: A M bandwidth equals twice the highest audio frequency. For speech up to three kilohertz, about six kilohertz.

DEV: Is there a limit to how hard you can modulate?

ASHA: Yes. That's modulation depth, as a percentage. At a hundred percent, the amplitude just touches zero at the troughs. Above a hundred percent, called over-modulation, the wave gets chopped. That causes distortion, and splatter that spreads onto neighbouring frequencies. Amateur rules forbid over-modulation.

DEV: Any weakness in A M?

ASHA: Two big ones. First, the carrier takes about two-thirds of the transmitted power, and carries no information at all. And both sidebands carry the same information. So a lot of power is wasted.

Second, most noise, like lightning crashes and car ignition, is amplitude noise. So A M picks it up easily.

---

DEV: Can't we just throw away the useless parts?

ASHA: Exactly what single sideband does. If the carrier carries nothing, and the two sidebands are copies, why send all three? S S B removes the carrier and one sideband, and transmits only the other sideband.

Its advantages: half the bandwidth of A M, about two point four to three kilohertz, so twice as many stations fit in a band, and less noise gets into the receiver. And all the power goes into useful signal, so it reaches much further than A M with the same transmitter.

DEV: How does the receiver make sense of it without a carrier?

ASHA: The receiver re-inserts a carrier, using its own local oscillator and a product detector.

S S B is the main voice mode on the H F amateur bands. Its emission code is J three E. And by convention, hams use lower sideband below ten megahertz, on a hundred and sixty, eighty and forty metres. And upper sideband above, on twenty metres and up. That's a convention, not a rule.

---

ASHA: Next, frequency modulation, F M. The manual's definition: the carrier is modulated by changing its frequency in relation to the audio signal, without changing its amplitude.

Louder audio gives a bigger frequency shift. That shift is called deviation. Higher-pitched audio makes it shift faster.

DEV: Like a singer gliding up and down in pitch, but keeping the same volume.

ASHA: Perfect. And because the information is in the frequency, the receiver can clip off all amplitude changes, using a limiter. And with them goes most of the noise. That's why F M sounds so clean.

DEV: Any downside?

ASHA: F M produces many sidebands, spaced at the audio frequency. So it needs more bandwidth than A M.

There's a number called the modulation index. It equals the deviation divided by the audio frequency. So it's inversely proportional to the modulating frequency. For example, a deviation of five kilohertz with an audio tone of two point five kilohertz gives a modulation index of two.

And in F M, increasing the deviation widens the bandwidth, but the transmitted power stays the same. The amplitude is always constant.

Hams use narrowband F M, emission F three E, on V H F and U H F. Typically plus or minus five kilohertz deviation. It's the mode for local chat and repeaters.

DEV: Any fun fact about F M?

ASHA: F M has a capture effect. If two stations are on the same channel, the receiver locks onto the stronger one and largely ignores the weaker. A M, by contrast, mixes both together.

---

ASHA: Then phase modulation. The manual defines it as conveying information by shifting the instantaneous phase of the carrier in accordance with the audio. And it says phase modulation is very similar to F M.

In fact, the manual explains, frequency and phase can't change independently. You can't vary the frequency without also varying the phase, and vice versa. So F M and P M are together called angle modulation. And when amateurs say "F M" about their V H F and U H F radios, those radios may actually use either F M or P M.

DEV: And the noise advantage?

ASHA: The manual says the effectiveness of F M and P M depends almost entirely on the receiver. If the receiver responds to frequency and phase changes but ignores amplitude changes, it discriminates against most noise, especially impulse noise from ignition systems.

---

DEV: Let me compare A M and F M.

ASHA: Go on, I'll check you.

DEV: In A M, the amplitude changes. In F M, the frequency changes and the amplitude stays constant. A M has two sidebands, F M has many. A M has narrower bandwidth, F M wider. In A M, power rises with modulation depth. In F M, power is constant. A M is noisier, F M has higher fidelity. And the modulation index in F M is inversely proportional to the audio frequency, while in A M it's independent of it.

ASHA: Perfect.

---

ASHA: Now C W and pulse modulation.

C W, continuous wave, is Morse code. The carrier is simply switched on and off by a key. It's the simplest mode, and the narrowest, a few hundred hertz at most. That's why it gets through when nothing else will. Its emission code is A one A.

Then pulse modulation. The manual describes it as sending a series of short pulses, separated by relatively long gaps with no signal. A typical pulse transmission might use one-microsecond pulses, repeated a thousand times a second.

DEV: So it's on for a tiny fraction of the time.

ASHA: Exactly. And here's the exam point. The peak power of a pulse transmission is usually much greater than its average power. Radar is the classic example.

The General Grade section adds P C M, pulse code modulation. The analog signal is sampled, rounded off to standard values, which is called quantizing, and each value is sent as a coded series of pulses and spaces, usually binary. When decoded, the pulses give back the original values. Pulse modulation is how we convert analog waveforms into digital ones. It's the basis of digital audio and telephony.

---

ASHA: Now demodulation. The manual defines it as deriving the original signal from the modulated carrier wave. The received signal usually contains noise and distortion picked up along the way. And the circuit that does it is called a demodulator.

DEV: And it's also called a detector?

ASHA: Yes, and the General Grade section explains why. In the early days of radio, when everything was Morse code, a detector only had to detect the presence or absence of a radio wave. An early device for this was called a coherer. It didn't even make the signal audible.

And there's that familiar word: modem. It's a contraction of modulator-demodulator. A modem turns the signal from a wire or radio into binary data for a computer.

DEV: So how do we demodulate each mode?

ASHA: For A M, an envelope detector. That's just a diode rectifier. The diode keeps only one half of the wave, and a capacitor smooths away the R F. What's left follows the outline, the envelope, of the original audio.

But the manual notes, some forms of A M have the carrier reduced or suppressed, like S S B. Those need coherent demodulation, which is the product detector with a local oscillator.

For C W, a beat frequency oscillator, B F O, together with a detector. The B F O turns the on-off carrier into an audible tone. More on that in the receiver episode.

For F M, the most common is a discriminator. The manual describes it as a filter whose response changes linearly with frequency, followed by an A M demodulator. So frequency changes become amplitude changes, and then voltage changes. A ratio detector is another F M demodulator.

DEV: A M: diode envelope detector. S S B: product detector. C W: B F O. F M: discriminator.

ASHA: That's the table to remember.

---

DEV: Fun facts?

ASHA: A M broadcasting began in the nineteen twenties. F M was invented by Edwin Armstrong in the nineteen thirties, specifically to beat static.

All India Radio's medium-wave stations are A M. The F M stations in your city sit between eighty-eight and a hundred and eight megahertz.

Morse at five watts can often cross continents when a hundred watts of S S B voice can't be heard, because all its energy is squeezed into a tiny bandwidth.

And Wi-Fi and mobile phones use clever combinations of amplitude and phase modulation, packing many bits into each change of the wave.

---

ASHA: Exam traps, quick fire.

DEV: Ready.

ASHA: In modulation, which frequency is higher, the signal or the carrier?

DEV: The carrier. Audio rides on the high-frequency carrier.

ASHA: A M sidebands.

DEV: f c plus f m, and f c minus f m.

ASHA: A M bandwidth.

DEV: Twice the highest audio frequency.

ASHA: S S B removes...

DEV: The carrier and one sideband. Emission J three E.

ASHA: F M amplitude.

DEV: Constant. Power constant too.

ASHA: F M modulation index.

DEV: Deviation over audio frequency. Inversely proportional to the modulating frequency.

ASHA: Pulse transmissions.

DEV: Peak power much greater than average power.

ASHA: Narrowest mode.

DEV: C W, Morse.

ASHA: F M demodulator.

DEV: Discriminator, or ratio detector.

ASHA: Over-modulation.

DEV: Distortion and splatter. Not allowed.

---

ASHA: Quiz time. Pause and answer out loud.

Question one. Give two reasons we put audio onto a high-frequency carrier.

[PAUSE 6]

DEV: Practical antenna size, and so many stations can share the spectrum.

ASHA: Question two. In A M, what changes, and what stays constant?

[PAUSE 4]

DEV: The amplitude changes. The frequency stays constant.

ASHA: Question three. A fourteen thousand two hundred kilohertz carrier is modulated by a two kilohertz tone. Where are the sidebands?

[PAUSE 6]

DEV: Fourteen thousand one hundred ninety-eight and fourteen thousand two hundred two kilohertz.

ASHA: Question four. Why is S S B more efficient than A M?

[PAUSE 6]

DEV: No power is wasted on the carrier or a duplicate sideband, and it uses half the bandwidth.

ASHA: Question five. Why is F M less affected by noise?

[PAUSE 5]

DEV: The information is in the frequency, so a limiter can strip off amplitude noise.

ASHA: Question six. What's the main advantage of digital signals over analog, according to the manual?

[PAUSE 5]

DEV: They're more tolerant of noise, and handled by simple standard hardware, with the processing done in software.

ASHA: Question seven. Which detector is used for F M?

[PAUSE 4]

DEV: A discriminator, or a ratio detector.

ASHA: Question eight. What happens if an A M transmitter is over-modulated?

[PAUSE 4]

DEV: Distortion, and splatter onto neighbouring frequencies.

ASHA: Eight for eight!

---

DEV: Any modern news about modes?

ASHA: A fun one. A digital mode called F T eight has taken over a huge part of the H F amateur bands in the last few years. It sends tiny, fifteen-second messages using very narrow tones, and it can decode signals far below the noise, that your ears could never hear. It's a beautiful example of everything we talked about: digital signals, narrow bandwidth, and clever demodulation in software. Many Indian hams make their first contacts with faraway countries using F T eight and a modest antenna.

DEV: So digital isn't replacing ham radio, it's become part of it.

ASHA: Exactly.

---

ASHA: Recap. Analog signals are continuous. Digital signals are ones and zeros, more tolerant of noise, and easy to process in software.

We need modulation because audio can't be radiated efficiently: antennas would be enormous, and stations couldn't share the spectrum. The carrier carries the audio.

A M varies amplitude, makes two sidebands at f c plus and minus f m, and needs twice the audio bandwidth. S S B removes the carrier and one sideband, J three E. F M varies frequency with constant amplitude, has less noise but more bandwidth, and its modulation index is deviation over audio frequency. F M and P M together are angle modulation. C W is on-off keying, the narrowest mode. Pulse modulation has peak power far above average, and P C M turns analog into coded pulses.

Demodulation, or detection, recovers the audio: diode envelope detector for A M, product detector for S S B, B F O for C W, and discriminator for F M.

DEV: Next time?

ASHA: Episode ten: receivers. The T R F and the superheterodyne, sensitivity, selectivity, fidelity, image interference, A V C and squelch. It's a big one, and very popular in the exam.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
