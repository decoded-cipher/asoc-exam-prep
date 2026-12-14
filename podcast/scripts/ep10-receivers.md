---
title: "Episode 10: Receivers"
parent: Podcast
nav_order: 10
---

# Ham Radio Study Hour, Episode 10: Receivers

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 68 to 73 (receiver characteristics, TRF receiver, superheterodyne receiver, diode detector, advantages of the superhet, communication receiver and its features, noise limiter, tuning indicator, muting, BFO, AGC, squelch, AVC, image interference, signal to noise ratio, adjacent channel interference, receiver noise, sidebands, SSB receiver).
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Asha, you said this is a big one.

ASHA: It is. Receivers are one of the most popular topics in the exam. The manual's model questions lean heavily on this chapter. So today we'll go carefully.

A receiver has three jobs. Pick out one signal from thousands. Amplify it from millionths of a volt to something useful. And demodulate it back into sound.

We'll cover how receivers are judged, the simple T R F receiver, the superheterodyne that almost every radio uses, image and adjacent channel interference, and the extras a ham's communication receiver adds: B F O, A G C, squelch, noise limiter and more.

---

ASHA: The manual's definition first. A radio receiver is an electronic device that takes a transmitted signal, extracts the original signal from it, and amplifies it. The receiver separates the wanted signal from many others, and plays it through its speaker. It can be designed to decode sound, pictures or digital data.

Now, how do we judge a receiver? Let me use a picture. You're at a crowded wedding reception. Lots of conversations, music, noise.

DEV: Sounds like every wedding I've been to.

ASHA: You can focus on one friend's voice and ignore all the rest. That's selectivity.

You can strain to hear someone speaking very softly. That's sensitivity.

You can hear them clearly enough to catch every word accurately. That's fidelity.

And you don't lose track of your friend as the evening goes on. That's stability.

---

DEV: Let's get the exact definitions.

ASHA: Sensitivity is the ability of a receiver to pick up and reproduce weak signals. The manual measures it by the R F voltage you must feed to the antenna terminals to get a normal output. The lower the input voltage needed, the higher the sensitivity. Modern receivers range from several microvolts to several millivolts, depending on the number and quality of amplifying stages.

Selectivity is the ability to separate the wanted station from unwanted stations on other frequencies. In other words, receiving within a comparatively narrow band. It depends on the number and the quality of tuned circuits. More tuned circuits, and higher Q, give higher selectivity.

Fidelity is the quality or precision with which the output is reproduced. The lower the distortion, the higher the fidelity.

Stability is the ability to deliver a constant output over time, when fed a signal of constant amplitude and frequency. There are two kinds: mechanical stability and electrical stability.

DEV: Sensitivity for weak signals, selectivity for separating stations, fidelity for accuracy, stability for staying steady.

ASHA: Perfect.

---

ASHA: Now the first receiver design: the T R F, tuned radio frequency, receiver. It's the simplest practical design, with four stages.

One. A tuned input circuit, coupled to the aerial. It's tuned to the incoming signal, gives a little amplification, and some preliminary selectivity.

Two. The R F amplifier. The manual says usually not more than two stages. Each stage is tuned to the same frequency.

Three. The detector, which rectifies the signal and recovers the audio.

Four. The A F, audio frequency, amplifier, which drives the loudspeaker or earphones.

DEV: Sounds simple enough. What's the problem?

ASHA: Every tuned stage has to be retuned together whenever you change station. And the selectivity gets worse at higher frequencies. That limitation led to a brilliant invention.

---

ASHA: The superheterodyne receiver. Invented by Edwin Armstrong, the same man who later invented F M, around nineteen eighteen. Almost every receiver made since uses the idea.

The trick: convert every incoming signal, whatever its frequency, to one fixed frequency. That's called the intermediate frequency, the I F. Then do most of the amplifying and filtering at that one fixed frequency, where it can be done really well.

DEV: Why is that easier?

ASHA: Think of a factory that receives parcels of every shape and size. First, it repacks each one into a standard box. Then one highly tuned machine handles all the standard boxes. Building one excellent machine for one box size is far easier than building a machine for every possible shape.

DEV: So the I F is the standard box.

ASHA: Exactly. Now the stages, in order. This is a favourite exam question.

One. The R F amplifier. It selects the wanted signal with a tuned circuit and raises its strength. It also improves the signal-to-noise ratio, and gives better coupling between the antenna and the receiver.

Two. The mixer, also called the frequency changer. It combines the signal with the output of a local oscillator. When two frequencies are mixed, or beat together, you get their sum and their difference. The difference is kept, and that's the I F.

Three. The local oscillator, L O. It usually runs above the incoming signal frequency, by exactly the I F. It's tuned together with the R F stage.

Four. The I F amplifier. It's fixed-tuned to the I F. For broadcast receivers, that's four hundred and fifty-five kilohertz. It provides most of the gain and selectivity.

Five. The detector. It extracts the audio. For A M, a diode detector, because of its low distortion and excellent audio fidelity.

Six. The A F amplifier. It boosts the audio to drive the speaker.

DEV: That's a long chain to remember.

ASHA: Here's a mnemonic. Radio Makes Indians Dance All night. R F amp, Mixer, I F amp, Detector, A F amp. And the local oscillator feeds the mixer.

DEV: Radio Makes Indians Dance All night. Love it.

ASHA: And the key formula. I F equals the local oscillator frequency minus the signal frequency. The manual says the I F is always four hundred fifty-five kilohertz, regardless of the station you tune to. The L O moves with the tuning knob, so the difference always stays the same.

DEV: Example?

ASHA: You want to receive two thousand kilohertz, with an I F of four hundred sixty-five kilohertz, and the L O above. L O equals two thousand plus four sixty-five, two thousand four hundred sixty-five kilohertz.

---

DEV: How does the diode detector work?

ASHA: The manual describes it. The modulated wave is selected by a parallel tuned circuit and applied to a diode. On positive half-cycles, the diode conducts. On negative half-cycles, it doesn't. So the output is just the positive halves of the modulated wave.

But that still contains R F, which can't go to the speaker. So a capacitor is connected across the output. It's chosen to have low reactance to R F, so R F is bypassed to ground, but high reactance to audio, so the audio passes on to the speaker.

DEV: Capacitor: easy path for R F, hard path for audio. That's from episode four.

ASHA: Exactly. Low reactance at high frequency.

---

ASHA: The manual lists five advantages of the superhet over the T R F.

One. Better sensitivity, because after conversion, the signal is amplified at a single, convenient frequency.

Two. Better selectivity, because the I F stages are tuned, with good selectivity and the right bandwidth.

Three. Only three circuits need continuous tuning: the R F amplifier, the mixer and the local oscillator.

Four. Better fidelity, because the I F bandwidth is set to the right value.

Five. The R F stage improves the signal-to-noise ratio, reduces I F interference, and gives better coupling between the antenna and the receiver.

DEV: Any disadvantage?

ASHA: One the manual mentions. Because a superhet has more stages and more gain, its internal noise is much higher than a T R F's.

---

ASHA: Now a classic problem: image interference.

The mixer keeps the difference between the L O and the signal. But here's the catch. There are two different input frequencies that are exactly one I F away from the L O. One below the L O, which is your wanted signal. And one above the L O. That one is the image.

DEV: Example please.

ASHA: The manual's example. The L O is at one thousand and five kilohertz, and the I F is four fifty-five. A signal at five hundred fifty kilohertz gives one thousand and five minus five fifty, four fifty-five. That's wanted.

But a signal at one thousand four hundred sixty kilohertz gives one four sixty minus one thousand and five, also four fifty-five. Both come out at the I F, and you hear both.

DEV: So the image is twice the I F above the wanted signal.

ASHA: Exactly. With the L O above the signal, the image frequency equals the signal frequency plus two times the I F.

Let's try one. You're tuned to seven thousand fifty kilohertz, the I F is four fifty-five, L O above. What's the image?

DEV: Two times four fifty-five is nine hundred ten. Seven thousand fifty plus nine ten. Seven thousand nine hundred sixty kilohertz.

ASHA: Perfect. And how do we cure image interference? Two ways. One, good R F tuning before the mixer, called pre-selection, so the image never reaches the mixer. Two, a higher I F, which puts the image further away and easier to filter.

The ratio of the wanted output to the image output is called the signal to image ratio, or image rejection ratio. And the manual notes image interference is worst in shortwave receivers.

---

ASHA: Then adjacent channel interference. That's a station right next to yours in frequency.

Here, a lower I F actually helps. The manual explains it with percentages. Adjacent stations may be only ten kilohertz apart. At a hundred seventy-five kilohertz I F, ten kilohertz is five point seven percent of the I F, easy to separate. At two hundred sixty-two kilohertz, three point eight percent. At four hundred fifty-five, only two point one percent.

DEV: So low I F is good for adjacent channels, but high I F is good for images.

ASHA: That's the trade-off. The manual concludes by recommending an I F between four hundred fifty and four hundred seventy kilohertz as the practical choice, which is why four fifty-five became the standard.

And this trade-off led to the communication receiver's clever trick: double conversion.

---

DEV: What's a communication receiver?

ASHA: It's a ham-grade superhet with extras. The manual says it uses two mixers with two local oscillators, producing two different intermediate frequencies. In the manual's example, the first I F is two megahertz, and the second I F is two hundred kilohertz.

The high first I F gives good image rejection. The low second I F gives sharp adjacent channel selectivity. Best of both.

DEV: Clever!

ASHA: And the second mixer uses a crystal-controlled local oscillator, which doesn't drift. So the I F output is always correct. That same crystal oscillator can also be used to calibrate the dial periodically.

DEV: What other features does it have?

ASHA: The manual lists the salient features. Let me run through them.

A band switch, typically covering two hundred kilohertz to thirty megahertz in six to eight ranges, and a fine-tuning control.

A high-gain R F amplifier stage, with an R F gain control.

Amplified and delayed A G C, which can be switched off.

Adjustable selectivity: narrow, medium and wide bandwidths. Narrow for C W, medium for S S B, wide for A M.

A noise limiter, and a muting circuit, also called the inter-channel noise suppressor.

Automatic frequency control and a tuning indicator.

An S meter, to measure the incoming signal strength.

Circuits to receive F M and S S B.

In some, a frequency synthesiser and microprocessor control.

And a fully regulated power supply.

---

DEV: Let's go through some of those extras. Start with the B F O.

ASHA: The beat frequency oscillator. A communication receiver must be able to receive Morse code, which is just a carrier switched on and off. Now, in a normal diode detector, there's no difference between the presence and absence of a carrier. So the dots and dashes would produce no sound at all!

DEV: So you'd hear nothing.

ASHA: Nothing. So the receiver has a B F O at the detector. It beats against the incoming carrier and makes an audible tone. When the carrier is on, you hear the tone. When it's off, silence. That's how you hear di-dah.

And the manual has a fun line: the B F O isn't really a special beat frequency oscillator at all. It's merely a simple L C oscillator.

DEV: And A G C?

ASHA: Automatic gain control, also called A V C, automatic volume control. Signal strengths at the antenna vary enormously. Without A G C, you'd turn up the volume to hear a weak station, then tune to a strong one and get blasted out of the room.

A G C automatically increases the gain on weak signals and decreases it on strong signals. It also equalises the output when signals fade, prevents overloading, and keeps the output fairly constant.

DEV: And squelch?

ASHA: Squelch is different, and the exam likes to test the difference. When no carrier is present, between stations or when nobody is transmitting, A G C disappears. So the receiver goes to full sensitivity and amplifies the noise. You get loud, annoying hiss.

Squelch cuts off the receiver's output completely, until a carrier arrives. It's essential for police, ambulance, coast radio stations, and V H F ham radios, where you listen for long periods but transmissions are occasional.

The manual gives it many names: muting, quieting, inter-channel noise suppressor, tuning silencer, and CODAN, which stands for carrier operated device anti-noise.

DEV: So A G C adjusts the volume. Squelch shuts it off when nothing's there.

ASHA: Exactly. And two more. The noise limiter simply removes any output voltage above a set level, to tame crashes and clicks. And the tuning indicator is a visual display that shows when a station is properly tuned.

---

ASHA: Now noise. The manual says all receivers generate some internal noise. It comes from irregularities in the emission of valves, and the random thermal movement of electrons in the wiring and resistances.

An ideal receiver would add no noise at all. The weakest signal you could detect would then be limited only by the thermal noise in the antenna. In a real receiver, what matters is how well the antenna noise overrides the receiver's own input-stage noise.

This is measured as the noise figure, in decibels. The manual says around five to ten decibels for a good communication receiver below thirty megahertz.

And the related term: signal-to-noise ratio, comparing the wanted signal with the noise.

---

DEV: The manual also has a section on the S S B receiver?

ASHA: Yes. It's a superhet too. R F amplifier, mixer converting to the I F around four fifty-five kilohertz, local oscillator, and I F amplifier with enough gain to give a usable level at the detector.

The difference is the detector. For S S B, a product detector is preferred, because it minimises intermodulation distortion in the demodulating process. The wanted audio product is selected and passed to the audio amplifier.

The manual also repeats the sideband definitions here. When a carrier is modulated by an audio note, the upper side frequency is the carrier plus the audio, and the lower is the carrier minus the audio. The band containing the sums is the upper sideband, and the band containing the differences is the lower sideband.

---

DEV: Fun facts?

ASHA: Your F M radio, T V tuner, mobile phone and Wi-Fi all use variations of Armstrong's superhet idea, or its modern digital equivalent.

F M broadcast receivers use a ten point seven megahertz I F. A M broadcast receivers use about four fifty-five kilohertz.

Many modern ham radios are S D Rs, software-defined radios. The signal is digitised early, and the filtering and demodulation happen in software. You can even listen to shared S D R receivers around the world, through a web browser. Some of them are in India.

And the S meter on a ham radio is calibrated in S units, from S one to S nine. That's the same S as in the R S T signal report, which you'll meet in episode seventeen.

---

ASHA: Exam traps, quick fire.

DEV: Ready.

ASHA: Superhet chain.

DEV: R F amp, mixer with local oscillator, I F amp, detector, A F amp. Radio Makes Indians Dance All night.

ASHA: Typical I F.

DEV: Four fifty-five kilohertz.

ASHA: I F equals...

DEV: L O minus signal.

ASHA: Image frequency.

DEV: Signal plus two times I F, with the L O above.

ASHA: Cure for images.

DEV: R F pre-selection, or a higher I F.

ASHA: Better adjacent channel selectivity.

DEV: Lower I F.

ASHA: Selectivity depends on...

DEV: The number and Q of tuned circuits.

ASHA: B F O is for...

DEV: Making C W audible.

ASHA: S S B detector.

DEV: Product detector.

ASHA: A G C is also called...

DEV: A V C.

ASHA: Squelch is also called...

DEV: Muting, quieting, or CODAN.

ASHA: Which has more internal noise, superhet or T R F?

DEV: Superhet.

---

ASHA: Quiz time. Pause and answer out loud.

Question one. Define sensitivity and selectivity in one line each.

[PAUSE 7]

DEV: Sensitivity is the ability to receive weak signals. Selectivity is the ability to reject signals on nearby frequencies.

ASHA: Question two. What does the mixer produce, and which part is kept?

[PAUSE 5]

DEV: The sum and difference frequencies. The difference, the I F, is kept.

ASHA: Question three. A receiver with a four fifty-five kilohertz I F is tuned to three thousand six hundred kilohertz, with the L O above. What's the L O frequency?

[PAUSE 6]

DEV: Three thousand six hundred plus four fifty-five. Four thousand and fifty-five kilohertz.

ASHA: Question four. What's the image frequency in question three?

[PAUSE 6]

DEV: Three thousand six hundred plus nine ten. Four thousand five hundred and ten kilohertz.

ASHA: Question five. Why do communication receivers often use two I Fs?

[PAUSE 6]

DEV: A high first I F rejects images, and a low second I F gives sharp selectivity against adjacent channels.

ASHA: Question six. What does A G C do?

[PAUSE 5]

DEV: It automatically lowers the gain for strong signals and raises it for weak ones.

ASHA: Question seven. Why would a ham turn on squelch?

[PAUSE 4]

DEV: To silence the hiss when nobody is transmitting.

ASHA: Question eight. Which circuit lets you hear a C W signal?

[PAUSE 4]

DEV: The B F O.

ASHA: A perfect score on the hardest episode so far.

---

DEV: Any news about receivers?

ASHA: A nice one about sharing. Around the world, hams have set up web-based S D R receivers that anyone can tune from a browser. Several are run by Indian hams. Before you even get your licence, you can tune into the forty-metre band from a receiver in India, and listen to how Indian hams make contacts, how they give reports, and how they use the Q codes. It's one of the best ways to prepare for the exam and the Morse test.

DEV: Homework before the licence. I like it.

ASHA: And it's completely legal to listen. Only transmitting needs the licence.

---

ASHA: Recap. Receivers are judged on sensitivity, selectivity, fidelity and stability. The T R F has a tuned input, up to two R F stages, a detector and an A F amplifier, but every stage must be retuned together.

The superhet converts every signal to a fixed I F, usually four fifty-five kilohertz, where amplification and filtering are easy. The chain: R F amp, mixer with local oscillator, I F amp, detector, A F amp. I F equals L O minus signal. It has better sensitivity, selectivity and fidelity, but more internal noise.

Image interference comes from a signal two I Fs above the wanted one. Cure it with pre-selection or a higher I F. A lower I F helps adjacent channel selectivity. The communication receiver uses double conversion with a crystal second oscillator.

The extras: B F O for C W, product detector for S S B, A G C or A V C for automatic gain, squelch or muting to silence noise, noise limiter, tuning indicator, S meter, and a regulated power supply.

DEV: Next time?

ASHA: Episode eleven: transmitters. The master oscillator, buffer, frequency multipliers and power amplifier. How to build a clean, stable signal, and how to stay out of your neighbour's television.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
