---
title: "Episode 6: Rectifiers and power supplies"
parent: Podcast
nav_order: 6
---

# Ham Radio Study Hour, Episode 6: Rectifiers and power supplies

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 43 to 49 (half-wave, full-wave and bridge rectifiers, filters, unregulated and regulated supplies, percent regulation, linear, IC and switching regulators, Zener stabilisation) and General Grade page 102 (smoothing capacitor with a bridge rectifier).
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Last time we met the diode, the one-way valve. You said today we'd put it to work.

ASHA: We will. Your wall socket gives two hundred and thirty volts A C. But your radio needs low-voltage, rock-steady D C. Usually thirteen point eight volts. The box that does that conversion is the power supply, and that's today's topic.

We'll cover rectifiers, half-wave, full-wave and bridge. Then filters that smooth the output. Then why we need regulation, how to measure it, and the different kinds of regulators. And the General Grade syllabus specifically asks about half-wave and full-wave rectifiers, the bridge rectifier, and smoothing and regulating circuits. So this is an important one.

---

ASHA: Let me start with the big picture. Imagine filling a bucket with a hand pump. Water comes out in spurts, one push at a time.

Now put a storage tank between the pump and the tap. The tank fills up with each spurt and lets water out steadily, so the spurts are smoothed into a steady flow.

Now add an overflow pipe that keeps the tank level exactly constant. Now the tap flows perfectly evenly, no matter how you work the pump.

DEV: And each of those is a part of the power supply?

ASHA: Exactly. A power supply has four stages.

One, the transformer. It steps the two hundred thirty volts down to the level we need. Choosing the right size pump.

Two, the rectifier, made of diodes. It turns A C into one-directional but pulsing D C. One-way valves so water only flows forward.

Three, the filter, made of capacitors and chokes. It smooths the pulses into nearly steady D C. That's the storage tank.

Four, the regulator. It holds the output voltage constant, whatever happens. That's the overflow pipe.

DEV: Transformer, rectifier, filter, regulator.

ASHA: And here's a definition the manual gives. The first three together, transformer, rectifier and filter, make an ordinary D C power supply, also called an unregulated power supply. Add the regulator, and it becomes a regulated power supply.

---

DEV: Why do we need the transformer at all? Couldn't the diodes work straight from the mains?

ASHA: The manual gives two reasons for the transformer. First, it steps the voltage up or down to what you need. Most electronic circuits need somewhere between two and twenty-four volts, while Indian mains is two hundred thirty. Second, it isolates the rectifier circuit from the power line, which reduces the risk of electric shock.

---

ASHA: Now, the rectifier. The manual defines a rectifier as a device that converts alternating current into direct current.

The simplest is the half-wave rectifier. Just one diode, in series with the load.

On each positive half-cycle, the diode is forward biased, so it conducts. On each negative half-cycle, it's reverse biased, so it blocks. So current flows through the load in one direction only, but only during the positive halves.

DEV: So the output is half of each wave, with gaps in between?

ASHA: Exactly. A series of positive humps with gaps between them. That's called pulsating D C. It contains a D C part and an A C part.

DEV: Any downsides?

ASHA: Several. It uses only half of each cycle, so the output is low and wasteful. Its efficiency is at most forty point six percent.

And the ripple, the leftover A C part, repeats at the mains frequency, fifty hertz. That's hard to filter, so you need a big filter network.

The one advantage: it's simple. One diode, and no special transformer needed.

---

ASHA: Next, the full-wave rectifier. This uses two diodes, and a transformer whose secondary has a centre tap. A connection right in the middle of the winding.

On one half-cycle, one end of the secondary is positive, and the first diode conducts. On the next half-cycle, the other end is positive, and the second diode conducts. The two diodes take turns. Either way, the current flows through the load in the same direction.

The centre tap serves as the negative end of the output, and the point where the two diodes join is the positive end.

DEV: So it uses both halves.

ASHA: Both halves. So the efficiency doubles, to eighty-one point two percent.

And here's a key fact. The output pulses come twice as often. So the ripple is at twice the supply frequency, a hundred hertz in India. That's easier to smooth, because the filter capacitor has less time to drain between pulses.

DEV: Any drawback?

ASHA: You need the centre-tapped transformer. And each half of the secondary only works half the time.

---

ASHA: Then the most popular of all, the bridge rectifier. Four diodes, arranged in a diamond shape. Let's call them D one, D two, D three and D four.

The A C goes to two opposite corners of the diamond. The load connects across the other two corners.

On one half-cycle, D one and D three are forward biased and conduct, in series through the load. D two and D four are reverse biased.

On the other half-cycle, it swaps. D two and D four conduct, D one and D three block.

Either way, current goes through the load in the same direction.

DEV: So two diodes at a time.

ASHA: Two diodes conduct on each half-cycle. That's a common exam question.

Advantages: you get full-wave output without needing a centre tap. And for the same secondary voltage, the output is about twice that of the centre-tap circuit.

Disadvantages: you need four diodes. And since the current passes through two diodes in series each time, you lose about one point four volts instead of zero point seven. The manual says this is objectionable when the secondary voltage is small.

DEV: But diodes are cheap.

ASHA: Very cheap. That's why bridge rectifiers come as a single four-legged package, and they're in almost every mains-powered gadget in your house.

DEV: Let me make a summary. Half-wave: one diode, forty point six percent, fifty hertz ripple. Full-wave: two diodes plus a centre tap, eighty-one point two percent, a hundred hertz ripple. Bridge: four diodes, no centre tap.

ASHA: Perfect summary. Write that on your hand before the exam. Kidding. But do memorise it.

---

DEV: Now we have pulsating D C. How do we smooth it?

ASHA: With a filter, also called a smoothing circuit. The manual names two main types: the capacitor input filter and the choke input filter.

The capacitor input filter is a big capacitor across the output. Usually an aluminium electrolytic, a hundred microfarads or much more. It charges up to the peak on each hump, and then feeds the load in between, filling in the gaps. Like the storage tank.

The small wobble that remains is called ripple.

DEV: And the choke input filter?

ASHA: A choke is an inductor. It goes in series first. Remember, an inductor resists changes in current. So it smooths out the flow.

And the best of both is the pi filter: capacitor, choke, capacitor. Drawn on paper, it looks like the Greek letter pi. It gives a very smooth output. The manual's regulated supply example uses a bridge rectifier followed by a pi, or C L C, filter.

DEV: The General Grade section talks about the smoothing capacitor too?

ASHA: Yes. It points out that a full-wave bridge gives a higher average D C, zero point six three seven of the peak, with less ripple, at twice the supply frequency. Add a smoothing capacitor, and the average goes even higher, because the capacitor charges up to the peak voltage.

---

ASHA: And that brings up an important practical point. With a capacitor filter and little or no load, the output rises towards the peak of the A C, not the R M S.

So a twelve volt R M S winding can give about seventeen volts D C with no load. Twelve times one point four one four.

DEV: And with a bridge, minus the diode drops?

ASHA: Seventeen minus about one point four, around fifteen point six volts with no load.

The manual calls this the output "soaring" to the peak at light loads. And it warns: the filter capacitors must be rated for the highest voltage the output can soar to, when the load is removed.

---

ASHA: Another component to know: the bleeder resistor. It's a resistor across the output of the supply. It does two jobs. It drains the filter capacitors when the supply is switched off, for safety. And it can be tapped to work as a voltage divider, giving you several different output voltages from one supply.

DEV: Safety again. Those big capacitors.

ASHA: Always.

---

DEV: So after the filter, the D C is fairly smooth. Why do we need a regulator?

ASHA: Because an unregulated supply's output changes for three reasons, and the manual lists them.

One, poor regulation with load. As the load draws more current, more voltage is lost inside the supply, in its internal resistance. So the output sags.

Two, variations in the A C mains. The D C output is proportional to the A C input. If the mains drops from two hundred thirty to two hundred, the output drops too. In many parts of India, mains voltage swings a lot.

Three, temperature. Especially with semiconductors.

DEV: And why does that matter for a radio?

ASHA: The manual gives examples. In an oscillator, the frequency shifts. In a transmitter, the output gets distorted. In an amplifier, the operating point shifts. Hams call a frequency that wobbles as you transmit "chirp", and a drifting power supply is a common cause.

The fix is a feedback arrangement that acts as a voltage regulator. That gives you a regulated power supply: one that provides a constant D C voltage, regardless of mains fluctuations or load variations.

---

ASHA: Now, how do we measure regulation? With percent regulation.

Percent regulation equals a hundred times, no-load voltage minus full-load voltage, divided by full-load voltage.

A lower number is better.

DEV: Example?

ASHA: A supply gives fifteen volts with no load, and thirteen point eight volts at full load. Fifteen minus thirteen point eight is one point two. Divided by thirteen point eight, about zero point zero eight seven. Times a hundred, about eight point seven percent.

DEV: Got it. No load minus full load, over full load.

ASHA: The manual also adds a practical note. A steady load, like a receiver, doesn't need very good regulation, as long as it gets the right voltage under load. But when you need a truly constant voltage, for example to stabilise an oscillator, you need special regulating circuits.

---

ASHA: So, the types of regulator.

First, the simplest. The Zener diode regulator. Remember the Zener from last episode, the diode designed to break down at a precise reverse voltage?

You connect it reverse biased, with the cathode to the positive side, across the output, with a resistor in series feeding it. It holds a fixed voltage, like a pressure-relief valve. Any extra voltage is dropped across the series resistor.

DEV: Example?

ASHA: A twelve volt Zener, with a hundred ohm series resistor, fed from eighteen volts, with no load. The resistor drops eighteen minus twelve, six volts. Current is six over a hundred, sixty milliamps, all flowing through the Zener.

The manual adds that Zeners come from less than two volts up to a few hundred volts, and power ratings from under a quarter watt to fifty watts. Simple, but best for small currents.

DEV: And the bigger regulators?

ASHA: The manual splits electronic regulators into two families. Linear and switching.

In a linear regulator, a control element, usually a transistor in series with the load, acts like a self-adjusting resistor. A feedback amplifier compares the output with a reference voltage, and adjusts the transistor to keep the output exactly right. It's very clean and quiet, but it wastes the extra voltage as heat.

DEV: And the chips I've seen with three legs?

ASHA: Those are three-terminal I C regulators. A whole linear regulator in one chip: input, output and ground. Inside, the manual says, there's a reference, a high-gain error amplifier, temperature-compensated sensing resistors, and a pass transistor.

Many have thermal shutdown, overvoltage protection and current foldback, which makes them virtually foolproof. They come in positive and negative versions. The seven eight oh five gives five volts, and the seven eight one two gives twelve volts. Classics on every hobbyist's bench.

DEV: And switching regulators?

ASHA: A switching regulator switches a transistor fully on and fully off, very fast, and varies the on-time, the duty cycle, to control the output.

The manual lists its advantages: much higher efficiency, because very little power is wasted in the regulator. That's very desirable for battery-powered equipment. And it's lighter and smaller, because it needs less heat sink.

The manual says, just as the transistor replaced the vacuum tube, the linear regulator is rapidly being replaced by the switching regulator.

DEV: Any catch?

ASHA: For hams, yes. A poorly designed switching supply can produce radio noise. If you hear a buzzing noise every few kilohertz across the H F bands, a nearby cheap switching charger or L E D bulb is the usual suspect.

---

DEV: Real-world facts?

ASHA: Most amateur transceivers run on thirteen point eight volts D C. That's the voltage a car's charging system puts on a twelve volt battery. So the same radio works at home on a mains supply, and in a car.

A typical hundred watt H F rig draws around twenty amps on transmit, so ham power supplies are often rated twenty-five to thirty amps.

The faint hum on cheap audio equipment is often a hundred hertz ripple getting through a poor filter.

And your laptop charger is a switching supply. It's light because it runs its transformer at tens of kilohertz instead of fifty hertz.

---

ASHA: Exam traps, quick fire.

DEV: Ready.

ASHA: Half-wave efficiency.

DEV: Forty point six percent.

ASHA: Full-wave efficiency.

DEV: Eighty-one point two percent.

ASHA: Full-wave ripple frequency on fifty hertz mains.

DEV: A hundred hertz.

ASHA: Bridge rectifier diodes.

DEV: Four, with two conducting at a time. No centre tap.

ASHA: A diode alone gives...

DEV: Pulsating D C, not smooth D C.

ASHA: Filters do what, regulators do what?

DEV: Filters remove ripple. Regulators hold the voltage constant.

ASHA: Zener connection.

DEV: Reverse biased, cathode to positive.

ASHA: Switching versus linear.

DEV: Switching is more efficient and lighter.

ASHA: Transformer plus rectifier plus filter.

DEV: An unregulated power supply.

---

ASHA: Quiz time. Pause and answer out loud.

Question one. Put the four stages of a regulated power supply in order.

[PAUSE 5]

DEV: Transformer, rectifier, filter, regulator.

ASHA: Question two. Why is a full-wave rectifier's output easier to smooth than a half-wave's?

[PAUSE 6]

DEV: Its ripple is at a hundred hertz with no gaps, so the capacitor has less time to discharge between pulses.

ASHA: Question three. How many diodes conduct at once in a bridge rectifier?

[PAUSE 4]

DEV: Two.

ASHA: Question four. What's the job of a bleeder resistor?

[PAUSE 5]

DEV: To discharge the filter capacitors safely when the supply is off, and it can act as a voltage divider.

ASHA: Question five. With a capacitor filter and no load, does the output approach the R M S voltage or the peak voltage?

[PAUSE 4]

DEV: The peak.

ASHA: Question six. Name one advantage and one disadvantage of a switching regulator.

[PAUSE 5]

DEV: Advantage: more efficient and lighter. Disadvantage: it can create radio noise.

ASHA: Question seven. A supply drops from fourteen volts off-load to twelve volts at full load. What's its percent regulation?

[PAUSE 7]

DEV: Fourteen minus twelve is two. Two over twelve, times a hundred. About sixteen point seven percent.

ASHA: Question eight. Which way round is a Zener diode connected in a regulator?

[PAUSE 4]

DEV: Reverse biased. Cathode to positive.

ASHA: Eight out of eight!

---

DEV: Any ham radio story today?

ASHA: A perfect one for power supplies. Ham radio is valued in emergencies precisely because hams can run their stations on batteries, generators and solar panels when the mains fails. In Kerala, during the big floods of twenty eighteen, ham operators helped pass messages when mobile networks and power were down. And this September in Mumbai, more than forty members of the Mumbai Amateur Radio Institute supported the police during the Ganesh immersions on Anant Chaturdashi.

DEV: So a good power supply, and a good battery, are part of being ready.

ASHA: Exactly. Many hams keep a thirteen point eight volt battery setup charged, just in case.

---

ASHA: Recap. A rectifier converts A C to D C. Half-wave: one diode, forty point six percent, fifty hertz ripple. Full-wave with centre tap: two diodes, eighty-one point two percent, a hundred hertz ripple. Bridge: four diodes, two at a time, no centre tap, but two diode drops.

Filters smooth the pulses: capacitor input, choke input, or the pi filter. With light load, the output soars to the peak, so rate the capacitors for it. A bleeder resistor drains them for safety.

Regulators keep the voltage constant despite load, mains and temperature changes. Percent regulation is no-load minus full-load, over full-load, times a hundred. Types: Zener, linear series, three-terminal I C, and switching. Switching is efficient and light, but can be noisy.

DEV: Next time?

ASHA: Episode seven: transistors and amplifiers. The three-legged device that changed the world. N P N and P N P, biasing, the three configurations, and the classes of amplifiers.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
