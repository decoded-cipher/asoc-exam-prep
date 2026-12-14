---
title: "Episode 11: Transmitters"
parent: Podcast
nav_order: 11
---

# Ham Radio Study Hour, Episode 11: Transmitters

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 74 to 76 (CW transmitter, keying, chirp, AM transmitter, microphone, RF buffer, modulator, RF power amplifier, SSB transmitter, neutralisation, comparison between AM and FM), plus the syllabus item on frequency measurement.
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Last time, receivers. Today, I'm guessing, the other end?

ASHA: Exactly. The transmitter. It's the receiver's mirror image. It generates a carrier, loads your message onto it, amplifies it, and sends it to the antenna. Cleanly, and on the right frequency.

Today we'll cover the C W transmitter and keying, the A M transmitter, the S S B transmitter, neutralisation, keeping your signal clean, and how to measure your frequency, which is a separate item in the syllabus.

---

ASHA: The manual's definition. A transmitter is an electronic device that generates and amplifies a carrier wave, modulates it with a signal from speech or other sources, and radiates the result from the antenna.

Let me give you a picture. Think of a concert.

The oscillator is the singer. It produces a pure note at one exact pitch, the carrier frequency.

The buffer and driver are the stage crew. They keep the singer undisturbed, and build the sound up.

The modulator is the song. It shapes the note with your voice or Morse.

The power amplifier, the P A, is the big speaker system.

And the antenna is the open air, where the sound spreads out.

DEV: And a good concert needs to be loud, but not out of tune.

ASHA: Exactly. A good transmitter must be strong, and clean. Only on its own frequency, with nothing spilling elsewhere.

---

ASHA: Let's start with the simplest transmitter of all. The C W transmitter, for sending Morse code.

The stages are: an oscillator that generates the signal, buffer and driver stages, a power amplifier, and the antenna. A Morse key chops the transmission into dots and dashes.

DEV: Where's the key connected?

ASHA: The manual says the keying may be in the final amplifier alone, usually in the cathode or emitter lead, or also applied to the driver stage.

And here's an important detail. The oscillator runs continuously. It's never keyed.

DEV: Why not?

ASHA: Because of chirp. When you key the amplifier, its load suddenly changes. If the oscillator feels that change, its frequency wobbles slightly each time you press the key. It sounds like a chirping bird. That's chirp.

The manual gives two cures. One, buffer and driver stages that isolate the oscillator from the sudden load changes. Two, feeding the oscillator from a voltage-regulated supply, so supply variations don't shift its frequency.

DEV: Buffer and regulated supply. Same as the oscillator episode.

ASHA: Exactly.

---

ASHA: Now a safety point the exam loves. The manual says a keying relay may be used to isolate the Morse key from the transmitter circuits, to keep high voltages away from the operator's key. And, in capital letters in the manual, the moving bar of the Morse key is ALWAYS kept at earth potential.

DEV: Why?

ASHA: For operator safety. Your hand touches that moving bar hundreds of times a minute. If it's at earth potential, you can't get a shock from it.

DEV: Moving bar, always at earth potential. Got it.

ASHA: And one more keying problem: key clicks. If you switch the carrier on and off too abruptly, it splatters clicks across nearby frequencies. A little shaping of the on and off edges cures it.

---

ASHA: Next, the A M transmitter. The manual says A M transmitters may use plate modulation or collector modulation. Think of it as two paths that meet at the final amplifier.

The R F path: an R F oscillator, then an R F buffer amplifier, then the final R F power amplifier.

The audio path: a microphone, then a speech amplifier, then the modulator.

DEV: What does each one do?

ASHA: The microphone converts the variations in air pressure from your voice, or a musical instrument, into an electrical voltage of the same frequency and matching amplitude.

The R F oscillator produces the R F carrier.

The R F buffer amplifier is placed between the oscillator and the following stages. The manual says its basic function is simply to amplify, making no frequency changes. It isolates the oscillator, reduces the load on it, and increases stability. It's generally biased in class A.

The modulator is essentially an audio amplifier. The speech amplifiers are voltage amplifiers, while the modulator is a power amplifier. It delivers the required amount of undistorted audio power to the modulated R F amplifier.

And the R F power amplifier, sometimes called the final, is the last stage in the chain between the oscillator and the antenna. For A M, it's a class C tuned amplifier. The modulator varies its supply, so its R F output rises and falls with your voice.

DEV: So buffer in class A, final in class C.

ASHA: Exactly. A common exam pairing.

---

ASHA: Now the S S B transmitter. The manual explains the reasoning first. Both sidebands of an A M signal contain all the intelligence. So one sideband can be removed with no harm. And the carrier carries nothing, so it can be suppressed too.

The most important advantage: the bandwidth is cut in half. A narrower bandwidth means less atmospheric noise and static enters the receiver with the signal. And more signals fit in a given range, with less interference between them.

The manual's definition: S S B is a method of radio transmission in which one sideband and the carrier are suppressed, and only one intelligence-bearing sideband is transmitted.

DEV: And the blocks?

ASHA: In order.

The microphone converts your voice into electrical signals.

The audio amplifier, or speech amplifier, raises them to the required level.

The R F oscillator generates the carrier, using either a crystal or an L C tank, designed for stability. It runs on a low voltage supply with little heat.

The balanced modulator. This is the clever part. It mixes the audio and the carrier, and its balanced design cancels the carrier. The output contains both sidebands, but no carrier.

The sideband filter. A very sharp filter, often a crystal filter, that removes one of the sidebands.

Usually a mixer, to move the signal to the operating band.

The R F amplifier. It raises the power and couples it to the antenna through an impedance matching circuit. The manual says care is taken here so that no harmonics are generated that could interfere with other bands. And this amplifier must be linear, class A or A B, never class C, so the voice isn't distorted.

And finally, the antenna.

DEV: Balanced modulator removes the carrier. Sideband filter removes one sideband.

ASHA: That's the exam line.

---

DEV: What about F M transmitters?

ASHA: The manual only touches on them, mainly in its comparison with A M. In an F M transmitter, the audio gently varies the oscillator's frequency. For example, with a varactor diode across its tuned circuit, the voltage-variable capacitor from episode five. The signal is then often passed through frequency multipliers to reach V H F. And since the amplitude is constant, an efficient class C final is fine.

DEV: And the manual's A M versus F M comparison?

ASHA: A few points beyond what we covered in episode nine. A M has only two sidebands, F M has, in theory, an infinite number, spaced at f m, two f m, three f m, and so on from the carrier. A M needs more modulation power. In A M, increasing the modulation index increases the total transmitted power. In F M, it increases the bandwidth, but the power stays constant. And the manual says A M is mainly used for mono, F M for stereo.

---

ASHA: Next, neutralisation. In buffers, drivers and power amplifiers, the input and output are on exactly the same frequency. With triode valves especially, a little of the output can leak back to the input through the grid-to-plate inter-electrode capacitance. That's positive feedback, and it can make the amplifier oscillate on its own and become unstable.

Neutralisation feeds back an equal and opposite amount, to cancel it.

DEV: So it stops an amplifier from accidentally becoming an oscillator.

ASHA: Exactly that.

---

DEV: You said a transmitter must be clean. What makes a signal dirty?

ASHA: The licence requires your signal to be free of harmonics, key clicks, hum and other spurious emissions. Let's go through the common problems and cures.

Harmonics. These are copies of your signal at two times, three times, and so on, the carrier frequency, caused by non-linear stages. The cure: tuned output circuits, and a low-pass filter between the transmitter and antenna.

DEV: Example?

ASHA: A transmitter on seven point one megahertz. Its second harmonic is at fourteen point two megahertz, right inside the twenty-metre band. Its third harmonic is at twenty-one point three, inside fifteen metres. That's why a dirty forty-metre signal can be heard on other bands.

And on V H F: a hundred forty-five megahertz times three is four hundred thirty-five megahertz, right in the seventy-centimetre band.

Next. Over-modulation: driving A M past a hundred percent, causing splatter. The cure: correct microphone gain and modulation limiting.

Key clicks: from abrupt keying. The cure: shaping the keying waveform.

Chirp: the oscillator shifting on keying. The cure: a buffer stage and a regulated supply.

Parasitic oscillations: unwanted oscillation at some random frequency. The cure: good layout, suppressors, and neutralisation.

And hum: mains ripple getting onto your signal. The cure: better power supply filtering.

DEV: And what happens if my signal is dirty?

ASHA: Harmonics are the usual cause of T V I and B C I. Television interference and broadcast interference, in your neighbours' homes. Not a good way to make friends.

And one golden rule: always use the minimum power needed for the contact.

---

ASHA: A word on efficiency and heat. Suppose a final amplifier delivers a hundred watts at sixty percent efficiency. The input power is a hundred divided by zero point six, about a hundred sixty-seven watts. So about sixty-seven watts turns into heat.

DEV: That's a lot of heat.

ASHA: That's why big transmitters have big heat sinks and fans. And that's why class C, at eighty-five to ninety percent efficiency, is so popular for C W and F M.

---

DEV: Now frequency measurement. Why is that its own topic?

ASHA: Because you must know that you're inside an amateur band. Transmitting outside your band is a serious violation. The rules require a reliable frequency-measuring device at the station. Here are the tools, from simplest to best.

The absorption wavemeter. It's just a tuned circuit with a meter. Hold it near the transmitter, tune it until the meter peaks, and read the frequency off its dial. It's rough, but it tells you whether you're on the right band, and it can reveal harmonics.

The crystal calibrator. A crystal oscillator that produces marker signals at exact intervals, for example every hundred kilohertz, to check a receiver's dial. Remember, the communication receiver's crystal oscillator can do this job.

The heterodyne frequency meter. An accurate variable oscillator that you zero-beat against the signal. When the two match, the beat note disappears, and you read the frequency from the meter.

The digital frequency counter. It simply counts the cycles per second and displays the frequency. Modern transceivers have this built right into their display.

And standard frequency stations, which broadcast on exact frequencies such as five, ten and fifteen megahertz, so you can calibrate against them. More in episode eighteen.

DEV: Wavemeter, calibrator, heterodyne meter, counter, standard stations.

ASHA: Perfect.

---

DEV: Fun facts?

ASHA: Many hams build their first transmitter from a kit: a single-band C W rig putting out one to five watts. That's called Q R P. With a decent antenna, it can reach other countries.

In Morse, Q R P means reduce power, and Q R O means increase power. You'll meet these in episode seventeen.

All India Radio's broadcast transmitters run at hundreds of kilowatts. A ham's handheld runs about five watts.

And a dummy load, a big non-inductive resistor that soaks up the transmitter's power as heat, lets you test without radiating anything at all.

---

ASHA: Exam traps, quick fire.

DEV: Ready.

ASHA: The buffer amplifier.

DEV: Isolates the oscillator, improves stability, class A.

ASHA: The final R F amplifier for A M, C W, F M.

DEV: Often class C. Last stage before the antenna.

ASHA: S S B final.

DEV: Linear. Class A or A B. Never C.

ASHA: Balanced modulator.

DEV: Removes the carrier.

ASHA: Sideband filter.

DEV: Removes one sideband.

ASHA: Moving bar of the Morse key.

DEV: Always at earth potential.

ASHA: Chirp cure.

DEV: Buffer and regulated supply.

ASHA: Key clicks cure.

DEV: Shaping the keying.

ASHA: Harmonics cure.

DEV: Low-pass filter.

ASHA: Neutralisation.

DEV: Stops self-oscillation through inter-electrode capacitance.

---

ASHA: Quiz time. Pause and answer out loud.

Question one. List the stages of a simple C W transmitter.

[PAUSE 5]

DEV: Oscillator, buffer or driver, power amplifier, antenna.

ASHA: Question two. What is chirp, and what two things prevent it?

[PAUSE 6]

DEV: A slight frequency change when keying. Prevented by a buffer stage and a regulated supply.

ASHA: Question three. In an A M transmitter, what does the modulator do?

[PAUSE 6]

DEV: It provides the audio power that varies the final amplifier's output with the voice.

ASHA: Question four. In an S S B transmitter, what removes the carrier?

[PAUSE 4]

DEV: The balanced modulator.

ASHA: Question five. Why must an S S B final amplifier be linear?

[PAUSE 5]

DEV: A non-linear amplifier distorts the voice and causes splatter.

ASHA: Question six. A transmitter on three point six megahertz produces a second harmonic. On what frequency?

[PAUSE 5]

DEV: Seven point two megahertz.

ASHA: Question seven. Name two ways to measure your transmitting frequency.

[PAUSE 5]

DEV: An absorption wavemeter and a digital frequency counter.

ASHA: Question eight. Why is the Morse key's moving bar kept at earth potential?

[PAUSE 4]

DEV: For operator safety.

ASHA: All correct!

---

DEV: Any ham news connected to transmitters?

ASHA: A connected one. Remember the V U four A X DXpedition to South Andaman Island in March twenty twenty-five? They ran six stations non-stop, in intense heat and humidity. Six transmitters running side by side means every one of them has to be really clean. Any harmonics or splatter, and they'd interfere with each other. DXpedition teams use band-pass filters on every station just for this reason.

DEV: So a clean signal isn't just about the rules. It's practical.

ASHA: Very practical.

---

ASHA: Recap. A transmitter generates a carrier, modulates it, amplifies it and radiates it.

C W transmitter: oscillator running continuously, buffer and driver, power amplifier, antenna. Keying in the final, often in the emitter or cathode lead. Chirp is cured by a buffer and a regulated supply. Key clicks by shaping. The key's moving bar is always at earth potential.

A M transmitter: R F oscillator, class A buffer, class C final, with the audio path of microphone, speech amplifier and modulator.

S S B transmitter: microphone, audio amplifier, R F oscillator, balanced modulator to remove the carrier, sideband filter to remove one sideband, and a linear R F amplifier.

Neutralisation stops self-oscillation. Clean signals need low-pass filters against harmonics, which cause T V I and B C I. Use minimum power. And measure your frequency with a wavemeter, crystal calibrator, heterodyne meter, frequency counter, or standard frequency stations.

DEV: Next time?

ASHA: Episode twelve: propagation. How radio waves travel: ground waves, sky waves, space waves, the ionosphere, skip distance, and why the forty-metre band behaves so differently by day and by night.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
