---
title: "Episode 14: Communication, fax and TV"
parent: Podcast
nav_order: 14
---

# Ham Radio Study Hour, Episode 14: Communication principles, fax and TV (General Grade)

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 90 to 93 (analog and digital communication, facsimile, image transmission and display, fax standards, slow-scan television, pulse modulation, elementary idea of demodulation, AM and FM demodulation) and page 103 (facsimile and television), plus the study notes for Module 14.
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Last time, antennas. Dipoles, Yagis, S W R. What's today?

ASHA: Today is a General Grade episode. If you're going for the General licence, this is in your syllabus. We zoom out and look at the principles of communication. The difference between analog and digital signals, how pulses can carry information, and how pictures travel by radio. Fax, television, and the hams' own invention, slow-scan television.

DEV: Pictures by radio. That sounds fun.

ASHA: It is. And at the end, we'll quickly revisit demodulation, because the manual repeats it here.

---

ASHA: Let's start with a picture. A dimmer switch and an ordinary light switch.

A dimmer can set the light to any brightness along a smooth range. Ten percent, forty-three percent, anything. That's analog.

An ordinary switch has just two positions. On or off. One or zero. Nothing in between. That's digital.

DEV: And my voice is analog.

ASHA: Yes. Your voice is naturally analog. A computer file is digital. Radio can carry either, and modern radio increasingly turns analog into digital before sending it.

---

ASHA: Analog signals first. The manual defines them as signals with continuous values. They copy the original exactly. The voltage from a microphone rises and falls just as the air pressure does.

The manual lists their features. They make good use of bandwidth, and they're easy to handle mathematically. But they're less tolerant of noise. Every bit of noise picked up along the way stays in the signal and adds up, and it can't be cleaned off.

And another weakness. Analog systems need hardware transmitters and receivers designed to fit that particular transmission exactly. If you change the signal, you have to change the transmitters and receivers completely.

DEV: So analog is efficient and simple, but noise builds up, and it's hard to change.

ASHA: That's the summary.

---

ASHA: Now digital signals. The manual says they're represented by binary numbers, one or zero. The ones and zeros correspond to two distinct voltage levels. Or two tones, or two phases. And anything that doesn't quite fit just gets rounded off.

DEV: Rounded off. So a slightly noisy one is still read as a one.

ASHA: Exactly. That's why digital signals are more tolerant of noise. The receiver only has to decide: is this a one or a zero? Moderate noise is simply ignored, and copies are perfect.

But there's a catch. The manual says digital signals can be completely corrupted if there's too much noise. Noise can make a one look like a zero, and the received data becomes different from the original.

The manual gives a dramatic example. Imagine the army sends a position coordinate to a missile digitally, and a single bit is received wrong. That one bit could make the missile miss its target by miles.

DEV: Scary. How do they prevent that?

ASHA: The manual names two tools: checksums and C R Cs. C R C stands for cyclic redundancy check. They tell the receiver when a bit has been corrupted, and the receiver can ask the transmitter to send the data again.

DEV: Like the last digit of a credit card number. If you mistype one digit, the website immediately knows it's wrong.

ASHA: That's a great example. That last digit is a check digit.

ASHA: And the main benefit of digital, the manual says, is that it can use simple, standardised transmitters and receivers, and the signal can then be handled in software, which is cheap to change. The manual's conclusion: compared with analog, digital communication has much higher flexibility, performance and efficiency.

DEV: And when digital fails, it fails all at once?

ASHA: Yes. Engineers call it the cliff effect. An analog T V picture slowly got snowier as the signal weakened. A digital T V picture is perfect, perfect, perfect, then suddenly it freezes into blocks or goes blank.

ASHA: Here's an analogy. Passing a whispered message down a line of people is analog. It slowly gets distorted. Passing a written note is digital. It arrives perfectly, unless someone drops it in a puddle.

---

ASHA: Next, pulse modulation. The manual says pulse modulation means changing the amplitude or some other property of a sequence of pulses to convey information. Or creating an intermittent carrier by sending a series of short, regular pulses. And it's normally used in radar.

DEV: Radar sends a pulse and listens for the echo.

ASHA: Exactly. A strong, short pulse goes out, and the radar listens for the echo. Because the transmitter is off most of the time, its peak power is much higher than its average power.

Then there's P C M, pulse code modulation. The manual says P C M is a system where the standard values of a quantised wave are indicated by a series of coded pulses. When these pulses are decoded, they give back the values of the original wave. Pulse modulation gives us methods of converting analog waveforms into digital ones.

DEV: That's a mouthful. Can you break it down?

ASHA: Three steps. Sample, quantise, code.

Sample. Measure the analog signal many times a second. At least twice its highest frequency.

Quantise. Round each measurement to the nearest of a fixed set of levels. Like rounding a person's height to the nearest centimetre.

Code. Write each level as a binary number, and send it as on and off pulses.

At the receiver, the numbers are turned back into voltage levels and smoothed into the analog wave again. Telephone networks, C Ds and digital radio all use this idea.

DEV: Sample, quantise, code.

ASHA: Here's a fun fact. A music C D samples the sound forty-four thousand one hundred times every second. Why? Human hearing goes up to about twenty kilohertz, and you must sample at more than twice the highest frequency. So a little over forty thousand.

---

ASHA: Before pictures, a quick word on sending text by radio, from the study notes.

R T T Y, radio teletype. It sends text by shifting between two frequencies, one for one and one for zero. If you shift the carrier itself directly, it's called F S K, frequency shift keying, and the emission is F one B. If you feed audio tones into an S S B or F M transmitter instead, it's A F S K, audio frequency shift keying, and the emission is F two B.

DEV: F one B is the carrier shifting directly. F two B is audio tones going in.

ASHA: Right. And packet radio sends data in small packets, using a protocol called A X dot twenty-five. It was used for early computer-to-computer links over ham radio, and on some amateur satellites.

---

ASHA: Now pictures. Facsimile, or fax. The manual says fax was the earliest working system for sending images, dating back to the late nineteen-twenties and early thirties. Western Union started a "Facsimile Telegraphy" service in nineteen thirty-five.

DEV: Fax is that old? I thought it was an office machine from the nineteen-nineties.

ASHA: Much older. And it's still used. The manual says weather chart distribution is the most common use, over H F radio and landlines, to weather centres around the world. News photographs, called "wire photos", were sent the same way. And many weather satellites send cloud-cover pictures back to earth using fax.

---

ASHA: How does a classic fax transmitter work? Picture this.

The picture or document is wrapped around a drum. The drum is turned by a synchronous motor, controlled by a crystal or tuning fork frequency standard, so it rotates at an exact constant speed.

A small spot of light is focused on the paper. The light reflected from it is picked up by a photocell, a photomultiplier, or a phototransistor. A dark spot reflects little light. A white spot reflects a lot.

The rotation of the drum gives the horizontal scanning, across the picture. Meanwhile, a carriage holding the light and the pickup moves slowly along the drum, driven by a threaded rod and another synchronous motor. That gives the vertical scanning, down the picture. By the time the carriage reaches the other end, the whole picture has been scanned.

DEV: Like reading a book line by line. Left to right, then down a line.

ASHA: Exactly. Or like an old lathe slowly cutting a spiral along a rod.

ASHA: The voltage from the light pickup is amplified, and it modulates an audio subcarrier. That's a tone, which then goes into the radio transmitter. There are two ways to do it.

One. An A M subcarrier. In positive A M, the modulation level is proportional to brightness. The manual says it ranges from about four percent for black to ninety to a hundred percent for white. Negative modulation is the reverse: minimum modulation for white, maximum for black. Weather satellites use positive modulation. Landline weather charts and photos typically use negative.

Two. An F M subcarrier. Here the brightness shifts the frequency of the tone. Black is fifteen hundred hertz. White is twenty-three hundred hertz. It rises evenly in between.

DEV: Black fifteen hundred, white twenty-three hundred.

ASHA: That's a must-remember. And here's the key exam point. All fax systems on H F use the F M method. Why? Because fading is inevitable on long-distance short wave circuits, and F M copes with fading much better. With A M, a fade would turn a white area grey. With F M, the brightness is in the frequency, not the strength, so a fade doesn't change it.

DEV: That ties back to propagation. Fading on H F.

ASHA: Exactly. Everything connects.

---

ASHA: At the receiving end, the device that rebuilds the picture is called the recorder. The manual describes several types.

Drum-type recorders hold a single sheet on a drum, just like the transmitter.

Continuous-feed recorders use paper fed from a roll, so you don't have to reload for each picture. But they're more complex.

And the recording medium varies too. Photographic systems use film or photo paper exposed by a modulated light. They need a darkroom and chemicals. The most advanced use dry silver paper with a modulated laser, and the paper is heat-processed before it comes out. Superb quality, and convenient.

DEV: And sender and receiver must agree on settings?

ASHA: Yes. The manual says the essential standards for a fax system are three parameters. The drum speed, or helix speed for continuous recorders. The carriage or paper feed rate, also called the scanning density. And the modulation characteristics. If those don't match, the picture comes out skewed or stretched.

DEV: Drum speed, feed rate, modulation.

ASHA: And the emission codes for fax are A three C and F three C.

ASHA: A modern office fax is a bit different. The manual says it scans the page electronically, compresses the data to save time, and sends it to another fax machine, or a computer pretending to be one. The receiving machine decodes it and prints a copy with its built-in printer.

---

ASHA: Now television. A T V picture is a series of still pictures, called frames, shown fast enough that your eye sees motion. Each frame is scanned as hundreds of horizontal lines.

The T V signal carries luminance, the brightness of each point. Chrominance, the colour information. Sync pulses, which tell the receiver when each line and each frame starts, so the picture stays locked in place. And there's a separate sound carrier.

DEV: Sync pulses. Is that why old T Vs had a picture that rolled up and down?

ASHA: Exactly! When the T V lost the vertical sync, the picture rolled. People adjusted a knob called "vertical hold" to fix it.

ASHA: Now, because T V sends so much information so fast, ordinary T V, called fast-scan T V, needs several megahertz of bandwidth. About six megahertz for a commercial channel. The manual says this confines it to the U H F range. For hams, it's only possible on the U H F and higher bands. Amateur fast-scan T V uses the emission A three F.

The manual also mentions advanced T V systems, like M A C, multiplexed analog components, where the luminance and chrominance signals are time-compressed and sent one after the other on each line. And T V transmission systems with a broadcasting centre, a transmission network and many reception terminals. You don't need the fine details. Just know the main parts: luminance, chrominance, sync, and sound.

---

ASHA: Now my favourite part. Slow-scan T V, or S S T V.

The manual says S S T V started in nineteen fifty-eight, as the effort of a small band of amateur radio operators. Their goal was to send television pictures on the H F amateur bands.

DEV: But we just said T V needs six megahertz, and H F bands are much narrower than that.

ASHA: Exactly the problem. Their clever answer was to send a still picture, slowly, over several seconds, as audio tones that fit in an ordinary three kilohertz voice channel. Much less than the six megahertz of a commercial T V channel.

DEV: So it's a photo, not a video.

ASHA: Yes. A still picture sent like a song.

ASHA: Transmitting. The manual describes it like this. The output of a T V camera is converted into horizontal and vertical sync pulses, along with digitised grey-scale values. The image is "snapped" in one-sixtieth of a second and stored in memory. The digital data from memory is then turned into an audio signal that follows the S S T V standards. That audio goes into the microphone input of the transceiver.

And here's a safety point that's often asked. Because the S S T V audio is continuous, the transmitter is working at full power all the time, a high duty cycle. Unlike speech, which has natural pauses. So you must reduce the R F power of the transceiver or linear amplifier to a safe level, or it can overheat.

DEV: Like a runner who can sprint, but not sprint for an hour.

ASHA: Nice. Receiving. The manual says it's quite simple. Tune in the transmitting ham's S S B voice so it sounds natural. Then, when the S S T V transmission begins, it'll be in tune. A transceiver with pass band tuning helps. In good conditions, you can boost the audio highs for better resolution. In poor conditions, you tune the pass band to cut interference.

The converter takes the audio from the receiver and turns it into digital pulses, with horizontal and vertical sync and binary grey-scale values. These are stored in memory, then a digital-to-analog converter turns them into a video signal for a T V monitor, giving a steady picture. Today, of course, most hams just use a computer program or even a phone app.

---

ASHA: Finally, the manual repeats the elementary idea of demodulation. We covered this in episode nine, so just a quick refresher.

Demodulation means extracting the original information from a modulated carrier. The circuit that does it is called a demodulator, or traditionally, a detector. In the early days of Morse code, the detector only had to detect whether a radio wave was present or not, using a device called a coherer, without even making it audible.

The manual gives the modem as an example. Modem is short for modulator-demodulator. It turns the signal from the wire network into a binary signal for the computer.

A M demodulation. An A M signal can simply be rectified, with an envelope detector, a diode rectifier. The output follows the original signal. But forms of A M with the carrier reduced or suppressed, like S S B, need coherent demodulation.

F M demodulation. The most common method is a discriminator. It's a filter whose output changes with frequency, followed by an A M demodulator. If the filter's response changes linearly with frequency, the output is proportional to the input frequency.

DEV: Envelope detector for A M, discriminator for F M.

ASHA: Exactly.

---

ASHA: Worked examples from the study notes.

Example one. Bandwidth comparison. S S T V fits in about three kilohertz. A commercial T V channel needs about six megahertz. How many times more is that?

DEV: Six million divided by three thousand. Two thousand times.

ASHA: Correct. Example two. On H F fax, what tone represents a mid-grey point?

DEV: Halfway between fifteen hundred and twenty-three hundred hertz. About nineteen hundred hertz.

ASHA: Right. Example three. Which emission is narrowband F M fax, and which is A F S K R T T Y?

DEV: F three C for F M fax, and F two B for A F S K R T T Y.

ASHA: Perfect.

---

ASHA: Some fun facts.

The International Space Station sometimes transmits S S T V pictures on a hundred and forty-five point eight megahertz F M. With a simple handheld radio and a phone app, students all around the world have received pictures from space. Including many in India.

The India Meteorological Department and navies worldwide have long used radio fax to send weather maps to ships at sea.

And modern hams use digital modes like F T eight, which can be decoded even when the signal is too weak to hear. That's digital's noise tolerance at work. A low-power station can make contacts across the world.

DEV: I'm going to try the space station pictures. That sounds amazing.

---

ASHA: Exam traps quick-fire.

Which is more tolerant of noise, analog or digital?

DEV: Digital. In analog, noise accumulates.

ASHA: What tools detect corrupted bits?

DEV: Checksums and C R Cs.

ASHA: Pulse modulation is typically used in?

DEV: Radar.

ASHA: H F fax uses which subcarrier, and why?

DEV: F M. Black fifteen hundred hertz, white twenty-three hundred. To fight fading.

ASHA: The three fax standards?

DEV: Drum speed, scanning density or feed rate, and modulation characteristics.

ASHA: Bandwidth of S S T V?

DEV: About three kilohertz. Fast-scan needs about six megahertz, so U H F and above.

ASHA: When did S S T V start?

DEV: Nineteen fifty-eight, by a small group of hams.

ASHA: Great.

---

ASHA: Quiz time. Eight questions. I'll pause after each.

Question one. Give one advantage and one disadvantage of digital signals.

[PAUSE 5]

DEV: Advantage: more tolerant of noise, with error detection. Disadvantage: too much noise can corrupt it completely.

ASHA: Question two. What are the three steps of P C M?

[PAUSE 4]

DEV: Sample, quantise, code.

ASHA: Question three. What's the difference between F one B and F two B?

[PAUSE 4]

DEV: F one B shifts the carrier directly, F S K. F two B uses audio tones into the transmitter, A F S K.

ASHA: Question four. In H F fax, what tone represents white?

[PAUSE 4]

DEV: Twenty-three hundred hertz.

ASHA: Question five. In a fax transmitter, what gives the horizontal scanning, and what gives the vertical scanning?

[PAUSE 5]

DEV: The rotation of the drum gives horizontal scanning. The carriage moving along the drum gives vertical scanning.

ASHA: Question six. Why should transmitter power be reduced for S S T V?

[PAUSE 4]

DEV: Because the S S T V signal is continuous, a high duty cycle, so the transmitter could overheat.

ASHA: Question seven. Why can S S T V be sent on H F but fast-scan T V cannot?

[PAUSE 4]

DEV: S S T V needs only about three kilohertz. Fast-scan needs several megahertz.

ASHA: Question eight. What part of a T V signal keeps the picture locked in place?

[PAUSE 4]

DEV: The sync pulses.

ASHA: All correct!

---

DEV: Any fun news?

ASHA: The A R I S S team on the International Space Station runs special S S T V events now and then. For a few days, the station sends a series of commemorative pictures, and hams around the world collect them, like trading cards from space. Some people even get a special certificate for receiving them. Indian hams and students regularly take part, with nothing more than a handheld radio, a small antenna, and a phone app.

DEV: Collecting pictures from space with a phone. Those 1958 pioneers would be amazed.

---

ASHA: Recap. Analog signals are continuous. They use bandwidth well, but noise accumulates and the hardware is hard to change. Digital signals are ones and zeros. They tolerate noise, use checksums and C R Cs, and are flexible in software, but they can be completely corrupted by too much noise. Digital has higher flexibility, performance and efficiency.

Pulse modulation is used in radar. P C M converts analog to digital: sample, quantise, code. R T T Y uses F S K, F one B, or A F S K, F two B.

Fax: a drum turned by a synchronous motor, a light spot and photocell, horizontal scanning from the drum, vertical scanning from the carriage. An A M subcarrier, positive or negative, or an F M subcarrier, black fifteen hundred hertz, white twenty-three hundred, used on all H F fax to fight fading. Fax standards: drum speed, feed rate, modulation. Emissions A three C and F three C.

T V: frames of lines, with luminance, chrominance, sync pulses and sound. Fast-scan needs about six megahertz, so U H F and above, emission A three F. S S T V: invented by hams in nineteen fifty-eight, a still picture in a three kilohertz channel, fed into the microphone input, with reduced power because of the continuous signal.

And demodulation: envelope detector for A M, discriminator for F M, coherent detection for suppressed-carrier signals.

DEV: Next time?

ASHA: Episode fifteen, another General Grade one: space communications. Amateur satellites, orbits, uplinks and downlinks, Doppler shift, and talking to astronauts.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
