---
title: "Episode 7: Transistors and amplifiers"
parent: Podcast
nav_order: 7
---

# Ham Radio Study Hour, Episode 7: Transistors and amplifiers

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 50 to 58 (transistor construction, NPN and PNP, emitter, base, collector, how it works, alpha and beta, input characteristics, amplifier classes A, B, AB and C, push-pull, distortion, common base, emitter and collector circuits) and General Grade pages 98 to 101 (conduction, construction, symbols, three regions, the three configurations, biasing).
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Today's the transistor, right? The device that changed the world.

ASHA: It really did. A radio signal arriving at your antenna can be as tiny as a millionth of a volt. To hear it, we need to make it much, much stronger. The transistor lets a tiny signal control a much bigger current. That's amplification.

Today we'll cover what's inside a transistor, N P N and P N P, how it amplifies, alpha and beta, biasing, the three ways to connect it, and the classes of amplifier, A, B, A B and C. And the General Grade syllabus adds the principles of conduction and construction, the symbols, and the biasing methods. So we'll cover all of that.

---

ASHA: Let me start with a picture. Imagine an irrigation canal with a sluice gate. A farmer turns a small wheel, and that controls a huge flow of water through the gate. The farmer's effort is tiny. The water flow is large. But the flow follows exactly what the farmer does.

DEV: And the transistor is the gate.

ASHA: Exactly. A small current into one leg, the base, controls a large current flowing between the other two legs, the collector and the emitter. Wiggle the small base current with a weak signal, and the big current wiggles the same way, only much bigger. That's amplification.

DEV: Where does the name come from?

ASHA: "Transistor" is short for transfer resistor. It was invented in nineteen forty-seven at Bell Labs in America by John Bardeen, Walter Brattain and William Shockley, and they shared the Nobel Prize in nineteen fifty-six. The manual says the word was chosen for a three-terminal P N junction device that can amplify signal energy.

And a fun Indian fact: the first portable transistor radios were such a novelty that for decades, people in India simply called a portable radio "a transistor".

DEV: My grandfather did exactly that!

---

ASHA: So what's inside? A bipolar transistor is a sandwich of three semiconductor layers. That makes two P N junctions, back to back. The manual says: when a third doped region is added to a crystal diode so that two P N junctions are formed, you get a transistor.

There are two types. N P N: a thin P layer between two N layers. And P N P: a thin N layer between two P layers.

DEV: And the three layers have names.

ASHA: The emitter, the base and the collector.

The emitter is the section that supplies charge carriers. It's heavily doped, so it can inject lots of carriers into the base. It's always forward biased with respect to the base.

The base is the thin middle section. It's lightly doped and very thin. Its job is to pass most of the carriers from the emitter through to the collector.

The collector collects the carriers. It's moderately doped, and it's always reverse biased. It's also usually the largest part, because it has to shed heat.

DEV: Emitter heavily doped, base thin and lightly doped, collector moderately doped and largest.

ASHA: That's a frequent exam question.

---

DEV: How do I tell N P N from P N P in a circuit diagram?

ASHA: By the arrow on the symbol. The arrow is always on the emitter, and it points the way conventional current flows, from P to N, just like a diode.

In an N P N transistor, the arrow points out. In a P N P, it points in.

And there's a memory trick. N P N: "Not Pointing iN". P N P: "Points iN Proudly".

DEV: Not Pointing iN, Points iN Proudly. Brilliant.

ASHA: The manual adds one more helpful detail. The first two letters tell you the polarities. In a P N P, the emitter is made positive, and the collector is made negative. In an N P N, it's the other way round. The principle of operation is exactly the same, only the polarities differ.

---

ASHA: Now, how does it actually amplify? For a transistor to work as an amplifier, it must be biased correctly. Two rules.

The base-emitter junction is forward biased. Switched on.

The collector-base junction is reverse biased.

DEV: Base-emitter forward, collector-base reverse.

ASHA: Now let's follow the electrons in an N P N transistor. The forward bias makes electrons pour from the N type emitter into the P type base. That's the emitter current.

In the base, some of these electrons meet holes and combine. But because the base is so thin and so lightly doped, very few do. Less than five percent. Those few make up the small base current.

The other ninety-five percent or more shoot straight through the thin base and get swept into the collector by its strong positive voltage. That's the large collector current.

DEV: Why don't more of them get stuck in the base?

ASHA: The manual gives two reasons. One, the base is lightly doped and very thin, so there are few holes and little time to combine. Two, the reverse bias on the collector is quite high, and it attracts these electrons strongly.

In a P N P transistor, exactly the same thing happens, but with holes as the carriers and all the polarities reversed.

DEV: And the currents add up?

ASHA: Always. Emitter current equals base current plus collector current. I E equals I B plus I C.

---

ASHA: Now, two numbers describe a transistor's gain. Alpha and beta.

Alpha is the collector current divided by the emitter current. It's the fraction of emitter current that reaches the collector. It's always just under one. Typically zero point nine five to zero point nine nine.

Beta is the collector current divided by the base current. It's the current gain from base to collector. Because the base current is less than five percent of the emitter current, beta is generally more than twenty. The manual says it typically ranges from twenty to five hundred.

DEV: Are they connected?

ASHA: Yes. Beta equals alpha divided by one minus alpha. And the manual points out: as alpha approaches one, beta approaches infinity.

Let's try. If beta is ninety-nine, then alpha equals beta over beta plus one. Ninety-nine over a hundred, zero point nine nine.

DEV: And a current example?

ASHA: A transistor with beta of a hundred and a base current of fifty microamps. Collector current is a hundred times fifty microamps, five milliamps. Emitter current is five plus zero point zero five, five point zero five milliamps.

DEV: So a tiny fifty microamps controls five milliamps. That's the farmer and the gate.

ASHA: Exactly.

---

ASHA: The manual also explains why this gives power gain. The emitter junction is forward biased, so the emitter circuit has low resistance, a few ohms. The collector junction is reverse biased, so the collector circuit has high resistance, hundreds or thousands of times higher. But the currents in both are almost equal. Since power is I squared R, the power in the collector circuit is much larger. The manual says power gains of twenty to forty decibels or more are possible.

DEV: Anything else from the manual about what's inside?

ASHA: One detail. Each P N junction has a depletion region, which behaves like a dielectric. So the material on either side forms a little capacitor. There's a base-emitter capacitance and a base-collector capacitance. These limit how high a frequency the transistor can handle.

And the manual mentions the input characteristic: a graph of base current against base-emitter voltage, with the collector-emitter voltage held constant.

---

DEV: You mentioned three operating regions?

ASHA: Yes, from the General Grade section. A transistor can work in three regions.

Cut-off: no base current, so no collector current. The transistor is like a switch that's off.

Active: the collector current follows the base current. This is where it amplifies.

Saturation: fully on, with collector current as large as the circuit allows. A switch that's on.

So a transistor has two basic jobs. Switching, for digital electronics, flipping between cut-off and saturation. And amplification, for analogue electronics, working in the active region. Computers use transistors as switches. Radios use them mostly as amplifiers.

---

ASHA: Now biasing, which the General Grade syllabus asks about by name.

Biasing means setting a small, steady D C current through the transistor before any signal arrives. This sets the operating point, also called the Q point. It's the resting position from which the signal swings up and down.

DEV: Why does it need a resting position?

ASHA: Think of a seesaw. You set it level before the children climb on, so it can move both ways. If it starts jammed at one end, it can only move one way, and the signal gets chopped.

There are three main biasing methods.

First, fixed bias, also called base bias. Just one resistor from the supply to the base. It's the simplest, but the operating point drifts badly with temperature, and from one transistor to another.

Second, collector-to-base bias, or collector feedback. The base resistor goes to the collector instead of the supply. It's self-correcting. If the collector current rises, the collector voltage falls, which reduces the base current, which pulls the collector current back down.

Third, voltage divider bias, also called potential divider or self bias. Two resistors form a divider that holds the base at a fixed voltage, plus a resistor in the emitter lead. This is the most stable, and the most widely used.

DEV: Why does stability matter so much?

ASHA: Because of something called thermal runaway. A transistor's current rises as it warms up. More current makes it warmer. Warmer means more current. Unchecked, that spiral can destroy it. The emitter resistor in voltage divider bias acts like a brake against this.

---

DEV: Now the three ways to connect it.

ASHA: A transistor has three legs. Any amplifier needs an input pair and an output pair. So one leg must be shared between input and output. Which leg is shared, or common, gives the circuit its name.

The manual summarises it in three lines worth memorising.

Common base: has voltage gain, but no current gain.

Common emitter: has both current gain and voltage gain.

Common collector: has current gain, but no voltage gain.

DEV: Let's go through each.

ASHA: Common emitter first, because it's the most used. The input goes between the base and emitter, and the output is taken from the collector. The emitter is common.

It gives the highest power gain of the three. Its current gain is roughly beta. It's used in about ninety to ninety-five percent of transistor applications. The General Grade section explains why: its input is a forward-biased junction, so low impedance, and its output is a reverse-biased junction, so high impedance.

And one very important feature. The common emitter is an inverting amplifier. The output is a hundred and eighty degrees out of phase with the input.

DEV: Inverted. A hundred eighty degrees.

ASHA: Next, common base. The input goes to the emitter, the output comes from the collector, and the base is common. Since the input is emitter current and the output is collector current, the current gain is alpha, which is just under one. So no current gain. But it does have voltage gain.

Its input impedance is very low. The manual says the emitter-to-base resistance is about twenty-six divided by the emitter current in milliamps. And the output is in phase with the input.

It has very good high-frequency response, so it's used for R F amplifiers and microphone preamplifiers.

DEV: And the third one?

ASHA: Common collector. The input goes to the base, the output is taken from the emitter, and the collector is common through the supply. It's also called the emitter follower, or voltage follower.

Its voltage gain is about one. The output simply follows the input. But it has current gain. And its big talent is impedance: very high input impedance, hundreds of thousands of ohms, and low output impedance. The output is in phase.

DEV: If the voltage gain is one, what's the point?

ASHA: Think of a power assistant. It copies the voltage at its input, but it can supply much more current. So a weak source can drive a heavy load without being dragged down. That's why it's used as a buffer, and for impedance matching.

Example: you need an amplifier with high input impedance and low output impedance, to feed a long cable. Which one?

DEV: Common collector. The emitter follower.

ASHA: Right. And the manual mentions the old valve equivalents. Common emitter is like grounded cathode. Common base is like grounded grid. And common collector is like the cathode follower.

---

ASHA: Now let's move to amplifiers in general. The manual defines an amplifier simply as a device that amplifies weak signals to strong signals. And amplifiers are grouped into classes, by how much of each input cycle the transistor or valve actually conducts.

DEV: Why would you want it to conduct for less than the whole cycle?

ASHA: Efficiency. More conduction gives a more faithful copy, but more wasted heat. Less conduction wastes less, but distorts more. Let's go through them.

Class A. It conducts for the whole cycle, three hundred and sixty degrees. It works on the straight, linear part of its curve, so the output looks exactly like the input. Very little distortion, high voltage gain. But the power output is small, and it's the least efficient. Used where freedom from distortion matters most: small-signal and hi-fi audio stages.

Class B. Biased right at cut-off, so it conducts for exactly half the cycle, a hundred and eighty degrees. On its own the distortion is high, because half the wave is missing. The manual gives its efficiency as fifty percent, and the power output is relatively high.

Class A B. In between. It conducts for more than half, but less than the whole cycle. Its characteristics lie between A and B.

Class C. Biased well beyond cut-off, as much as twice the cut-off value. So it conducts in short pulses, for less than half a cycle. The output pulses look nothing like the input, so distortion is exceedingly high. But the efficiency is as high as eighty-five to ninety percent.

DEV: Ninety percent! So why isn't everything class C?

ASHA: Because of that distortion. The manual says class C is never used as an audio amplifier. But it's excellent as a high-power R F amplifier. In a transmitter, a tuned circuit after the amplifier rings and restores a clean sine wave. Like a bell that keeps ringing smoothly after a sharp strike.

DEV: So which class for which transmitter?

ASHA: For C W and F M, where only the on-off timing or the frequency matters, class C is fine and efficient. But for S S B voice, the final amplifier must be linear, class A or A B, so the speech isn't distorted and doesn't spread onto neighbouring frequencies.

DEV: Efficiency ranking?

ASHA: From most to least efficient: C, then B, then A B, then A.

---

ASHA: Next, the push-pull amplifier. The manual describes it in detail.

Two transistors work together in class B. One handles the positive half of the signal, the other handles the negative half. When one is pushing, conducting, the other is pulling, switched off. Hence push-pull.

An input transformer with a centre-tapped secondary feeds equal and opposite signals to the two bases. An output transformer with a centre-tapped primary stitches the two halves back together into a complete wave.

Its advantages: high efficiency, about eighty percent. And the manual says the output power is nearly five times that of a single-transistor amplifier. The classic example is a public address system.

DEV: Why does efficiency matter so much?

ASHA: Here's a nice way to see it. A hundred watt amplifier at fifty percent efficiency must get rid of a hundred watts of heat. At eighty percent, only twenty-five watts. That's the difference between a small heat sink and a huge one.

---

ASHA: Last topic: distortion. The manual says an amplifier's output is distorted if its waveform differs from the input's. There are three types.

Nonlinear, or harmonic, distortion. The amplifier isn't a perfect straight line, so it adds harmonics, multiples of the input frequency.

Frequency distortion. Some frequencies are amplified more than others. In audio, this changes the quality of the sound.

Phase distortion. Different frequency components get delayed by different amounts. The manual notes the human ear can't really hear phase differences, so phase distortion is of no practical significance in audio amplifiers.

---

DEV: And valves? Do hams still use them?

ASHA: Some do. Before transistors, amplifiers used vacuum tubes, or valves. In a triode, the signal goes to the grid, which controls the flow of electrons from the cathode to the anode, also called the plate. Valves are still used in some high-power amateur linear amplifiers because they tolerate abuse well. And they glow orange in the dark, which hams love.

DEV: And modern phones?

ASHA: A modern smartphone processor has over ten billion transistors, each far smaller than a virus.

---

ASHA: Exam traps, quick fire.

DEV: Ready.

ASHA: For amplification, which junction is forward biased?

DEV: Base-emitter. Collector-base is reverse biased.

ASHA: Most heavily doped region.

DEV: Emitter. The base is thin and lightly doped.

ASHA: Majority carriers in N P N.

DEV: Electrons, flowing from emitter to collector.

ASHA: Beta.

DEV: I C over I B, twenty to five hundred.

ASHA: Alpha.

DEV: I C over I E, just under one.

ASHA: Which configuration inverts the signal?

DEV: Common emitter. A hundred eighty degrees.

ASHA: Highest power gain.

DEV: Common emitter.

ASHA: Emitter follower.

DEV: Common collector. High input, low output impedance, voltage gain about one.

ASHA: Most efficient class.

DEV: Class C, eighty-five to ninety percent. Never for audio.

ASHA: Most stable biasing.

DEV: Voltage divider bias.

---

ASHA: Quiz time. Pause and answer out loud.

Question one. Name the three terminals of a bipolar transistor.

[PAUSE 4]

DEV: Emitter, base, collector.

ASHA: Question two. On an N P N symbol, which way does the emitter arrow point?

[PAUSE 4]

DEV: Outwards. Not Pointing iN.

ASHA: Question three. If the base current is twenty microamps and beta is a hundred and fifty, what's the collector current?

[PAUSE 6]

DEV: A hundred fifty times twenty microamps. Three thousand microamps, which is three milliamps.

ASHA: Question four. Which configuration is called the emitter follower, and what's it good for?

[PAUSE 6]

DEV: Common collector. It's good for buffering and impedance matching, with high input impedance and low output impedance.

ASHA: Question five. Rank classes A, B and C from most to least efficient.

[PAUSE 5]

DEV: C, then B, then A.

ASHA: Question six. Why must an S S B final amplifier be linear?

[PAUSE 6]

DEV: Otherwise the voice is distorted and spreads into neighbouring frequencies.

ASHA: Question seven. What's the main danger that good biasing protects against?

[PAUSE 5]

DEV: Thermal runaway. Current rises with heat, which makes more heat.

ASHA: Question eight. Which configuration has voltage gain but no current gain?

[PAUSE 5]

DEV: Common base.

ASHA: Fantastic. Eight out of eight.

---

DEV: Any story from the ham world?

ASHA: A small but lovely one. Many of the most famous ham radio kits for beginners around the world are single-transistor or two-transistor transmitters. Hams call low-power operating Q R P, from the Q code meaning "reduce power". Some hams make contacts across continents with less than one watt, from a transmitter built on a little circuit board with a handful of transistors. At events like Hamfest India, coming up on the twenty-eighth and twenty-ninth of November at N I T Karnataka in Surathkal, you'll often find workshops where people build exactly these.

DEV: Building your own transmitter. That's on my list.

---

ASHA: Recap. A bipolar transistor is three layers, two junctions: N P N or P N P. Emitter heavily doped, base thin and lightly doped, collector moderately doped. Arrow on the emitter: out for N P N, in for P N P.

To amplify: base-emitter forward biased, collector-base reverse biased. Less than five percent of carriers make the base current. I E equals I B plus I C. Alpha is just under one, beta is twenty to five hundred, and beta equals alpha over one minus alpha.

Three regions: cut-off, active, saturation. Biasing sets the Q point: fixed, collector feedback, or voltage divider, the most stable.

Three configurations: common emitter for the highest power gain, inverting. Common base for high frequencies, no current gain. Common collector, the emitter follower, for buffering.

Amplifier classes: A, linear and least efficient. B, half cycle. A B in between. C, under half a cycle, eighty-five to ninety percent efficient, R F only. Push-pull uses two class B transistors for about eighty percent efficiency. And three types of distortion: harmonic, frequency and phase.

DEV: Next time?

ASHA: Episode eight: oscillators. How an amplifier, with a little feedback, can create its own signal from nothing. Hartley, Colpitts, and the quartz crystal that keeps radios rock steady.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
