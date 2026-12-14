---
title: "Episode 8: Oscillators"
parent: Podcast
nav_order: 8
---

# Ham Radio Study Hour, Episode 8: Oscillators

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 59 to 61 (what an oscillator is, positive feedback, the LC tank circuit, damped and undamped oscillations, Hartley and Colpitts oscillators, RF choke, piezoelectric effect, transistor crystal oscillator, advantages and disadvantages), plus selected questions from the exercise on pages 62 to 64.
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Last time we learned how a transistor amplifies. Today you promised it would create a signal from nothing.

ASHA: That's the oscillator. An oscillator makes a steady A C signal, at a chosen frequency, from a plain D C supply. Every transmitter starts with one. And every superhet receiver has at least one inside. So it's a core building block of radio.

Today we'll cover what an oscillator is, the two conditions it needs, the L C tank circuit, the Hartley and Colpitts oscillators, the crystal oscillator, and how to keep an oscillator stable.

---

ASHA: Let's start with a sound you've definitely heard. At a wedding or a school function, someone walks with a microphone too close to the speaker, and suddenly there's a loud squeal.

DEV: Oh yes. Everyone covers their ears.

ASHA: Here's what's happening. The microphone picks up a tiny bit of sound from the speaker. The amplifier makes it louder. The speaker plays it back into the microphone. The amplifier makes it louder again. And around and around it goes, building up into a loud howl at one particular pitch.

That howl is an oscillator.

DEV: So an oscillator is just a howling amplifier?

ASHA: Pretty much! The manual says an oscillator always uses a sensitive amplifier whose output is fed back to its input, in phase. So the signal regenerates and sustains itself. That's called positive feedback. And the manual itself compares it to the unwanted howling in public address systems.

In a P A system, it's a nuisance. In a radio, we do it on purpose, and we use a tuned circuit or a crystal to choose the exact frequency.

DEV: Positive feedback. Output fed back to the input, in phase.

---

ASHA: The manual starts with a broader view. An oscillator is any mechanical or electronic device that works on periodic fluctuations, swinging back and forth between two states.

A clock pendulum is a simple mechanical oscillator. The most accurate timepiece in the world, the atomic clock, keeps time from oscillations inside atoms. And electronic oscillators are used in computers, wireless receivers and transmitters, audio equipment, and music synthesisers.

In a computer, a special oscillator called the clock acts as a pacemaker for the processor. Its frequency, the clock speed, is given in megahertz or gigahertz, and it decides how fast the computer works.

---

DEV: So what does an oscillator need to keep going?

ASHA: Two conditions. These are sometimes called the Barkhausen conditions.

One. The feedback must be in phase with the input. The total phase shift around the loop must be three hundred and sixty degrees, or zero, so each trip around adds to the signal instead of cancelling it.

Two. The loop gain must be at least one. The amplifier must make up for all the energy lost on each trip around the loop.

DEV: What if the feedback is out of phase?

ASHA: Then it's negative feedback, and the signal cancels itself. No oscillation. Negative feedback is actually used deliberately in amplifiers, to make them stable.

DEV: But where does the very first signal come from? There's nothing to start with.

ASHA: Lovely question. The manual answers it. Every component has some tiny random electrical noise. The oscillator picks the bit of noise at its tuned frequency, feeds it back, amplifies it, again and again, and within a fraction of a second it has grown into a steady signal.

DEV: Like a whisper that grows into the howl.

ASHA: Exactly.

---

ASHA: Now, the heart of most oscillators: the L C tank circuit. An inductor and a capacitor connected together. The manual calls it the basic oscillator.

Let me walk through what happens. First, charge up the capacitor. Then close the switch to connect it across the coil.

One. Electrons start flowing from one plate of the capacitor, through the coil, to the other plate.

Two. As current starts flowing, the coil's self-inductance opposes it, so the discharge is slowed down.

Three. When both plates reach the same voltage, the current wants to stop. But the coil has what the manual calls electric inertia. Its magnetic field collapses and keeps the current going. So more electrons are pushed across than needed.

Four. Now the capacitor is charged again, but the other way round.

Five. Then it discharges in the opposite direction, and the whole thing repeats.

DEV: So energy sloshes back and forth between the capacitor and the coil.

ASHA: Exactly. Between the capacitor's electric field and the coil's magnetic field, at the circuit's resonant frequency. That's the resonance from episode four. Bigger L and C, lower frequency.

The best analogy is a pendulum. Energy swaps between height and speed on every swing.

DEV: Does it swing forever?

ASHA: No. On its own, the oscillations die away. The manual says they're damped, because some energy is lost as heat in the resistance, and some is radiated away as electromagnetic waves.

So we add an amplifier with positive feedback. It gives the tank a small push at just the right moment on every cycle, and that produces undamped, continuous oscillations. Like a clock's mechanism giving the pendulum a tiny nudge on each swing.

DEV: Damped dies away. Undamped keeps going.

ASHA: And here's an exam phrase. The manual asks: "Radio waves of constant amplitude can be generated with..." and the answer is an oscillator.

---

DEV: Now Hartley and Colpitts. They sound like a law firm.

ASHA: Ha! They're the two classic L C oscillators, named after their inventors, Ralph Hartley and Edwin Colpitts. Both use a tank circuit. The difference is how they tap off the feedback.

In the Hartley oscillator, the feedback is taken from a tap on the coil. The coil is split into two parts. The manual describes one part connected to the grid side, and one part to the plate side, the plate part having fewer turns. Moving the tap changes how much feedback you get. The coupling is electromagnetic, through the coil.

DEV: And the phase works out?

ASHA: Yes. Because of the tapped coil, the two ends of the coil are a hundred and eighty degrees out of phase. The amplifier adds another hundred and eighty. Total, three hundred and sixty degrees. So the feedback arrives exactly in phase, and the oscillations are maintained.

In the Colpitts oscillator, the tap is taken between two capacitors instead of between two parts of a coil. So the coupling is electrostatic, through the capacitors. The two capacitors act as a simple A C voltage divider.

DEV: Any detail about those two capacitors?

ASHA: One the manual mentions specifically. The amount of feedback depends on the ratio of the two capacitors, C one and C two. The smaller C one is, the greater the feedback.

DEV: How do I remember which is which?

ASHA: Hartley has a tapped Henry. Henry is the unit of inductance, so a tapped coil. Colpitts has split Capacitors. H for Henry, C for Capacitors.

DEV: Hartley, tapped Henry. Colpitts, split Capacitors. Done.

ASHA: Both circuits also contain an R F choke, R F C. Its job is to let the D C supply in, while stopping the R F energy in the tank from leaking out and being short-circuited through the power supply.

And there are also R C oscillators, which use resistors and capacitors instead of a coil. They're common at audio frequencies.

---

ASHA: Now my favourite. The crystal oscillator. It starts with something called the piezoelectric effect.

Certain crystals, namely quartz, Rochelle salt and tourmaline, behave in a special way. Apply an A C voltage across them, and they vibrate at the frequency of that voltage. And the other way round: squeeze them, or make them vibrate, and they produce an A C voltage.

DEV: Squeeze it, get voltage. Apply voltage, it flexes.

ASHA: Exactly. You've probably used this without knowing. The click-to-light gas lighter in many Indian kitchens uses a piezoelectric crystal. A spring-loaded hammer strikes the crystal, and it makes a spark.

DEV: I use that every morning!

ASHA: Now, a thin slice of quartz vibrates mechanically at one very precise frequency. That frequency depends on the slice's thickness and on how it was cut from the original rock. Just like a tuning fork rings at one note. Put the crystal in an oscillator circuit, and it locks the frequency to its own natural vibration.

Quartz is the most commonly used, because it's inexpensive and readily available in nature.

DEV: How does the transistor crystal oscillator in the manual work?

ASHA: There's a tank circuit, L one and C one, in the collector. The crystal sits in the base circuit, in series with a feedback coil, L two, which is coupled to L one by mutual inductance. That gives positive feedback. The tank is tuned close to the crystal's natural frequency.

Because the crystal sits in the base circuit, its influence on the frequency is much stronger than the L C tank's. So the whole circuit ends up vibrating at the crystal's natural frequency. And the manual says that frequency is practically independent of temperature, so the circuit generates a constant frequency.

DEV: Advantages and disadvantages?

ASHA: The manual lists two of each.

Advantages. One, a very high order of frequency stability, the best of any oscillator. Two, a very high Q, as high as ten thousand, compared with about a hundred for an L C tank.

Disadvantages. One, they're used only in low-power circuits. Too much current can crack the crystal. Two, the frequency can't be changed. You need a different crystal for each frequency.

DEV: So in the old days, hams needed a box of crystals?

ASHA: Exactly. Old-timers kept boxes of crystals, one for each frequency they wanted to use. Modern transceivers use a single crystal reference, and a frequency synthesiser that digitally generates any frequency from it.

---

DEV: You mentioned stability. Why does an oscillator drift?

ASHA: A drifting oscillator makes your signal wander off frequency. That's unpleasant for anyone listening, and it could even take you outside the amateur band. There are four main causes.

Temperature. Heat changes the values of components. So use stable parts and keep them away from heat.

Supply voltage. If the supply changes, the frequency shifts. So feed the oscillator from a regulated supply, as we said in episode six.

Load changes. If the following stages change the load on the oscillator, the frequency gets pulled. So put a buffer amplifier after the oscillator. You'll hear more about that in the transmitter episode.

And mechanical vibration. Build the oscillator solidly.

DEV: And if you don't?

ASHA: You get chirp. A slight change in frequency each time you press the Morse key. A good operator can hear it immediately.

---

DEV: Can we do a calculation?

ASHA: Sure. An oscillator tank uses two point five microhenries and a hundred picofarads. Using our shortcut, L times C equals twenty-five thousand three hundred thirty over f squared.

L times C is two hundred fifty. So f squared equals twenty-five thousand three hundred thirty divided by two hundred fifty, about a hundred and one point three. The square root is about ten point zero seven megahertz.

DEV: Is that a ham band?

ASHA: It's right around the thirty-metre band, which runs just above ten megahertz.

---

DEV: Fun facts?

ASHA: Most quartz watches use a crystal at thirty-two thousand seven hundred sixty-eight hertz. Why that odd number? Because it's two to the power fifteen. The watch's chip halves it fifteen times and gets exactly one pulse per second.

Every computer and phone has a crystal clock setting its pace.

And the most accurate clocks in the world, atomic clocks, are oscillators locked to vibrations inside atoms. India's official time, Indian Standard Time, is maintained by the C S I R National Physical Laboratory in New Delhi, using atomic clocks.

---

ASHA: Exam traps, quick fire.

DEV: Ready.

ASHA: An oscillator is an amplifier with...

DEV: Positive feedback.

ASHA: Constant amplitude radio waves come from...

DEV: An oscillator.

ASHA: Hartley.

DEV: Tapped coil. Electromagnetic coupling.

ASHA: Colpitts.

DEV: Tapped capacitors. Electrostatic coupling.

ASHA: Colpitts feedback increases when...

DEV: C one is made smaller.

ASHA: Most stable oscillator.

DEV: Crystal. Q about ten thousand.

ASHA: Crystal drawbacks.

DEV: Fixed frequency, low power only.

ASHA: Piezoelectric materials.

DEV: Quartz, Rochelle salt, tourmaline.

ASHA: Tank circuit oscillations on their own are...

DEV: Damped. Feedback makes them undamped.

ASHA: Purpose of the R F choke.

DEV: Lets D C in, keeps R F out of the supply.

---

ASHA: Quiz time. And today, because this module closes the manual's semiconductor section, I've mixed in a few questions from the manual's own exercise.

Question one. What kind of feedback does an oscillator need?

[PAUSE 4]

DEV: Positive feedback.

ASHA: Question two. State the two conditions for oscillation.

[PAUSE 6]

DEV: The feedback must be in phase, three hundred sixty degrees around the loop, and the loop gain must be at least one.

ASHA: Question three. Why do oscillations in a plain L C tank die away?

[PAUSE 5]

DEV: Energy is lost as heat in the resistance, and by radiation.

ASHA: Question four. Give one advantage and one disadvantage of a crystal oscillator.

[PAUSE 6]

DEV: Advantage: very high frequency stability. Disadvantage: fixed frequency, or low power only.

ASHA: Question five, from the manual's exercise. A piece of copper and a piece of germanium are cooled from room temperature to eighty kelvin. What happens to their resistance?

[PAUSE 7]

DEV: Copper is a metal, so its resistance decreases as it cools. Germanium is a semiconductor, so its resistance increases.

ASHA: Exactly right. Question six, also from the exercise. Why is diamond very hard?

[PAUSE 6]

DEV: Hmm. Diamond is carbon in a crystal, like silicon. So, strong covalent bonds?

ASHA: Yes. Each carbon atom is locked to its neighbours by strong covalent bonds. Question seven. If a full-wave rectifier is running from fifty hertz mains, what's the fundamental frequency of the ripple?

[PAUSE 5]

DEV: A hundred hertz. That's from episode six.

ASHA: Question eight. What's the purpose of an R F choke in an oscillator?

[PAUSE 5]

DEV: To pass D C from the supply, while blocking R F from escaping into it.

ASHA: Eight out of eight, and two of them were from the manual's own exercise.

---

DEV: Any ham radio story today?

ASHA: One about time and frequency, which ties into crystals and atomic clocks. Hams all over the world check their radios against standard frequency and time signal stations. These broadcast extremely precise frequencies and time ticks, controlled by atomic clocks. W W V in the United States, for example, has been transmitting on two point five, five, ten, fifteen and twenty megahertz for decades. You'll meet standard frequency and time signals properly in episode eighteen, because they're in the Section B syllabus too.

DEV: So my quartz watch, my radio and an atomic clock are all cousins.

ASHA: All oscillators. All cousins.

---

ASHA: Recap. An oscillator is an amplifier with positive feedback: output fed back in phase, with enough gain to make up the losses. It starts from random noise and builds into a steady signal.

An L C tank swaps energy between a capacitor and a coil, like a pendulum. Alone, the oscillations are damped. Feedback makes them undamped.

Hartley takes feedback from a tapped coil, electromagnetic. Colpitts uses a capacitive divider, electrostatic, and smaller C one means more feedback. The R F choke keeps R F out of the supply.

Crystals of quartz, Rochelle salt or tourmaline are piezoelectric. A crystal oscillator is the most stable, with Q around ten thousand, but has a fixed frequency and suits low power only.

And to stop drift and chirp: stable parts, a regulated supply, a buffer amplifier, and solid construction.

DEV: Next time?

ASHA: Episode nine: modulation and demodulation. How we put a voice onto a radio wave, A M, F M, S S B and pulse modulation, and how a receiver takes it back off.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
