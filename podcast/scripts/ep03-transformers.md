---
title: "Episode 3: Transformers"
parent: Podcast
nav_order: 3
---

# Ham Radio Study Hour, Episode 3: Transformers

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 27 to 30 (transformer basics, turns ratio, step up and step down, types, construction, losses, impedance matching) and General Grade pages 94 to 96 (construction, load and no-load losses, transformer as a matching device).
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Last episode we met the inductor, and you promised that two coils and a lump of iron could turn two hundred and thirty volts into twelve.

ASHA: I did, and today we keep that promise. Episode three is all about the transformer. What it is, how it's built, the turns ratio formula, the different types, where the energy gets lost, and finally impedance matching, which is a big deal in ham radio.

And this is one of those topics where the General Grade syllabus adds extra material. The General Grade asks specifically about transformer construction, transformer losses, and the transformer as a matching device. So we'll cover all of that.

DEV: Let's go.

---

ASHA: First, the manual's definition. A transformer is a device used to transfer electrical energy from one alternating current circuit to another, at the same frequency. In the process, the voltage or current is transformed from one set of values to another.

DEV: Same frequency. So fifty hertz in, fifty hertz out.

ASHA: Exactly. A transformer changes voltage and current, but not frequency. Remember that.

Now, how is it built? Two coils of insulated wire, wound on a shared core made of magnetic material, usually iron. The windings are insulated from each other and from the core.

The coil connected to the power supply is called the primary. The coil connected to the load is called the secondary.

DEV: And the two coils aren't connected by wire?

ASHA: Not at all. That's the magic. The energy crosses only through the magnetic field in the core. A C in the primary creates a constantly changing magnetic field. That changing field flows through the core, cuts through the turns of the secondary, and induces a voltage in every single turn.

DEV: That's mutual inductance from last time.

ASHA: Exactly. The manual calls the transformer an important application of mutual inductance.

DEV: What happens if I connect a battery to the primary?

ASHA: Nothing useful. A steady D C current makes a steady magnetic field, and a steady field doesn't induce anything. Only a changing field induces voltage. So a transformer does not work on steady D C.

The manual adds one subtle detail: a varying D C, one that keeps rising and falling, can induce a voltage in the neighbouring coil. What matters is the change.

DEV: So that's why power companies use A C.

ASHA: That fact, more than any other, is why the whole world's power grids run on A C.

---

ASHA: Here's the best way to think about a transformer. It's a gearbox for electricity.

On a bicycle, a low gear gives you lots of turning force, but you go slowly. A high gear gives you speed, but you need more force. Your leg power is the same either way.

A transformer makes the same trade with voltage and current. Step the voltage up, and the current goes down. Step the voltage down, and the current goes up. The power going in equals the power coming out, apart from small losses.

DEV: So voltage times current stays the same on both sides.

ASHA: Yes. V P times I P equals V S times I S. Primary voltage times primary current equals secondary voltage times secondary current. That's for an ideal transformer with no losses.

---

DEV: So what decides whether it steps up or down?

ASHA: The number of turns on each coil. The manual defines the turns ratio as the number of turns on the secondary divided by the number on the primary. N S over N P.

And the key rule: voltage follows the turns. The secondary voltage equals the primary voltage times N S over N P.

DEV: Let's try the manual's example.

ASHA: Primary has fifty turns. Secondary has one thousand turns. You put in a hundred volts. What comes out?

DEV: One thousand over fifty is twenty. A hundred times twenty. Two thousand volts.

ASHA: Two thousand volts. That's a step-up transformer: more turns on the secondary, and the turns ratio is more than one.

Now flip it. Primary fifty turns, secondary five turns, a hundred volts in.

DEV: Five over fifty is one tenth. A hundred times one tenth. Ten volts.

ASHA: Ten volts. That's step-down: fewer turns on the secondary, ratio less than one.

And if the turns are equal, one to one, you get the same voltage out. That's an isolation transformer. It's used for safety, to separate equipment from the mains.

DEV: And the current goes the opposite way.

ASHA: The current ratio is the opposite of the voltage ratio. The side with more voltage has less current. Example: a transformer converts two hundred and thirty volts down to twelve volts, and the secondary supplies two amps. Power out is twelve times two, twenty-four watts. If it's ideal, power in is also twenty-four watts. So the primary current is twenty-four divided by two hundred and thirty, about a tenth of an amp.

DEV: High voltage side, tiny current. Low voltage side, bigger current.

ASHA: Perfect.

One warning for the exam. The manual defines the turns ratio as N S over N P in one place, and later, in the General Grade section, as N P to N S. So read each question carefully. What never changes: voltage follows turns, current goes the opposite way.

---

ASHA: Let's try one more. You need twelve volts from two hundred and forty volts, and the primary has twelve hundred turns. How many turns on the secondary?

DEV: Twelve over two hundred forty is one twentieth. Twelve hundred divided by twenty. Sixty turns.

ASHA: Sixty turns. Well done.

---

DEV: You said there are different types of transformers.

ASHA: The manual lists seven. Let's go through them.

One, the auto-transformer. This one is special. It has just one coil, with a tapped connection partway along. That single winding acts as both primary and secondary. It can step up or step down, and it's popular because it's compact, efficient and cheap. The voltage stabiliser behind many Indian refrigerators and TVs uses an auto-transformer, and so does a variac, the adjustable one in workshops.

Two, the power transformer. The one in power supplies, turning two hundred and thirty volts mains into lower voltages.

Three, the audio transformer. Used to couple audio frequency stages, and to increase the voltage of audio signals. The manual says they work from about a hundred to five thousand cycles per second, and they're wound on a laminated iron or steel core.

Four, the radio frequency, or R F, transformer. Used to couple one stage of R F amplification to the next. At these high frequencies, an iron core would waste too much energy. So R F transformers are usually air-cored, or use a special powdered iron core.

Five, the intermediate frequency, or I F, transformer. Used in the I F stages of a receiver. The manual says they work between four hundred fifty and four hundred sixty kilohertz, so around four fifty-five, and they use a ferrite core.

Six, instrument transformers. Used to measure large voltages and currents safely.

Seven, three-phase transformers, for industrial and grid power.

DEV: The pattern seems to be: the higher the frequency, the less iron.

ASHA: That's exactly the pattern. Power and audio transformers: laminated iron. I F: ferrite. R F: air or powdered iron. Because core losses climb steeply as frequency goes up.

---

DEV: Let's talk about those losses. Where does the missing power go?

ASHA: The manual says a transformer can be made almost a hundred percent efficient. Real ones are often over ninety-five percent. But there are some losses you can reduce but never fully remove. They come in two families.

The first family is copper losses, also called load losses. The windings are made of copper wire, and wire has resistance. So when current flows, it heats the wire. That's I squared R, from episode one.

DEV: And they're called load losses because...

ASHA: Because they grow as the load grows. More current drawn, more heating. This is also why a transformer's output voltage drops slightly when you load it, compared with when it's unloaded. Designers reduce copper losses by using the thickest practical wire. Copper is chosen because it gives the best balance of weight, size, cost and resistance.

DEV: And the second family?

ASHA: Core losses, also called no-load losses. These happen whenever the transformer is switched on, even with nothing connected at all. The manual says they're constant, twenty-four hours a day, three hundred and sixty-five days a year.

The two big ones are hysteresis loss and eddy current loss.

DEV: Hysteresis. That's a tough word.

ASHA: It's Greek for "to lag" or "lagging behind". Inside the iron core, there are tiny magnetic regions. With fifty hertz A C, they get magnetised one way, then the other, a hundred times a second. They resist being flipped, and they lag behind the changing current. That creates a kind of internal friction, which turns into heat.

The fix is to use soft silicon steel for the core. It flips easily, so less energy is wasted.

DEV: Hysteresis, fixed with silicon steel. And eddy currents?

ASHA: The iron core is itself a conductor. So the changing magnetic field induces little whirlpools of current inside the core itself. The manual describes the core as acting like a single short-circuited turn. These whirlpools heat up the core.

The fix is to build the core not from a solid block, but from a stack of thin sheets, insulated from each other. These sheets are called laminations.

Picture a wide swimming pool where whirlpools form easily. Now divide that pool into narrow lanes with walls between them. No big whirlpool can form.

DEV: Laminations break up the whirlpools.

ASHA: Exactly. And the manual gives the maths in words: eddy current loss rises with the square of the frequency, and falls with the square of the lamination thickness. Thinner laminations, much less eddy loss. All low-frequency transformers use laminated cores.

DEV: Are there other no-load losses?

ASHA: The General Grade section lists five components. Hysteresis in the core. Eddy currents in the core. I squared R losses from the small no-load current. Stray eddy currents in the clamps, bolts and other metal parts. And dielectric losses in the insulation.

But hysteresis and eddy currents together make up over ninety-nine percent of the no-load losses. And the biggest single contributor is hysteresis.

DEV: Load losses in the copper, no-load losses in the core. Biggest no-load loss is hysteresis.

ASHA: That's the summary.

---

ASHA: Now the part that really matters for ham radio. Impedance matching.

DEV: We haven't really done impedance yet.

ASHA: You'll get the full story next episode. For now, think of impedance as the total opposition to A C, measured in ohms. Like resistance, but for alternating current.

Here's the rule: maximum power is transferred from a source to a load when the load impedance equals the source impedance.

DEV: Why does that matter so much?

ASHA: Think of throwing a ball to a friend. If they're ready, with hands open, they catch it. That's a match. If they're not ready, the ball bounces off them and comes back to you. That's a mismatch.

In radio, a transmitter is designed for fifty ohms. But an antenna might be three hundred ohms, or twenty-five. If you connect them directly, part of the power bounces back from the antenna instead of being radiated.

DEV: And a transformer can fix that?

ASHA: Yes. A transformer changes impedance by the square of its turns ratio. The impedance ratio equals the turns ratio squared. So the turns ratio equals the square root of the impedance ratio.

The side with more turns, which is the higher voltage side, is the high impedance side. The side with fewer turns is the low impedance side.

DEV: Example?

ASHA: The manual's example. Match a ten thousand ohm source to a four hundred ohm load.

Impedance ratio: ten thousand divided by four hundred is twenty-five. Square root of twenty-five is five. So you need a five to one turns ratio.

Now check it. Put a hundred volts on the primary. The secondary gives a fifth of that, twenty volts. Secondary current: twenty volts over four hundred ohms, zero point zero five amps. Primary current: a hundred volts over ten thousand ohms, zero point zero one amps.

Primary power: a hundred times zero point zero one is one watt. Secondary power: twenty times zero point zero five is also one watt.

DEV: Same power on both sides. So the match works.

ASHA: The source sees a matching impedance, and the load sees a matching impedance. Maximum power transfer.

---

DEV: Does the General Grade section add anything more on matching?

ASHA: A little vocabulary. The manual mentions two kinds of matching.

Reflectionless, or broadband, matching. That's the most common kind. It aims to stop reflections and maximise power over a fairly wide range of frequencies. For this, the load must be purely resistive and match the source exactly.

And complex conjugate matching. That's used when the source and load both have reactance, which you'll meet next episode. It only maximises power at a single frequency.

DEV: And the devices?

ASHA: Engineers match impedances using transformers, resistors, inductors, capacitors and transmission lines. The manual names several matching devices: baluns, antenna tuners, acoustic horns, matching networks and terminators.

Fun detail: the manual mentions that antenna tuners, A T Us, are sometimes called "roller coasters" because of how they look. Some older tuners have a big coil with a little wheel that rolls along it, called a roller inductor.

DEV: Balun is a funny word.

ASHA: It's short for balanced to unbalanced. Most H F dipole antennas fed with coaxial cable use a one-to-one balun right at the feed point. It's a small transformer that connects the balanced antenna to the unbalanced coax cable.

---

DEV: Fun facts time?

ASHA: The hum you hear from a transformer, or from the transformer on an electric pole outside, isn't electrical noise. It's the iron core physically flexing as it magnetises. It happens twice per cycle, so in India it hums at a hundred hertz.

And here's why old phone chargers were heavy. They had an iron-core transformer inside. Modern chargers are tiny because they first chop the mains into tens of thousands of cycles per second. At that high frequency, a very small ferrite transformer is enough.

DEV: And the electric lines across the country?

ASHA: They run at hundreds of thousands of volts, using step-up transformers at the power station. For the same power, higher voltage means lower current, and line losses go as the square of the current. Then step-down transformers near your home bring it back down to two hundred and thirty volts.

---

ASHA: Exam traps, quick fire.

DEV: Ready.

ASHA: A transformer changes voltage and current, but not...

DEV: Frequency.

ASHA: Transformers work on...

DEV: A C only, through mutual inductance.

ASHA: Step-up means...

DEV: More secondary turns, ratio more than one.

ASHA: Hysteresis loss is reduced by...

DEV: Silicon steel.

ASHA: Eddy current loss is reduced by...

DEV: Laminations. Thin insulated sheets.

ASHA: Copper losses are...

DEV: I squared R in the windings. Load losses.

ASHA: Biggest no-load loss.

DEV: Hysteresis.

ASHA: Impedance ratio equals...

DEV: Turns ratio squared.

ASHA: R F transformer cores.

DEV: Air or powdered iron.

ASHA: I F transformer cores.

DEV: Ferrite.

ASHA: Auto-transformer.

DEV: One tapped winding.

---

ASHA: Quiz time. Pause and answer out loud.

Question one. Why won't a transformer work on a steady D C supply?

[PAUSE 5]

DEV: A steady current gives a steady magnetic field, and only a changing field induces a voltage.

ASHA: Question two. A transformer has a ten to one turns ratio, primary to secondary, and two hundred thirty volts input. What's the output?

[PAUSE 5]

DEV: Ten to one step down. Twenty-three volts.

ASHA: Question three. In that same transformer, if the secondary current is five amps, what's the primary current, assuming it's ideal?

[PAUSE 6]

DEV: Current goes the opposite way. Five divided by ten. Half an amp.

ASHA: Question four. What's the purpose of laminating a transformer core?

[PAUSE 4]

DEV: To reduce eddy current loss.

ASHA: Question five. Which loss is reduced by using silicon steel?

[PAUSE 4]

DEV: Hysteresis loss.

ASHA: Question six. You want to match two hundred ohms to fifty ohms. What turns ratio do you need?

[PAUSE 6]

DEV: Impedance ratio is two hundred over fifty, which is four. Square root of four is two. Two to one.

ASHA: Question seven. What's special about an auto-transformer?

[PAUSE 4]

DEV: It uses a single tapped winding as both primary and secondary.

ASHA: Question eight. Why do R F transformers often have air cores?

[PAUSE 5]

DEV: Because iron core losses become too large at radio frequencies.

ASHA: Full marks again.

---

DEV: Any fun story for today?

ASHA: A history one, since transformers changed the world. In the eighteen eighties, there was a famous fight called the War of the Currents. Thomas Edison backed D C power. Nikola Tesla and George Westinghouse backed A C. A C won, largely because of the transformer. With A C, you could step voltage up for long-distance lines and back down for homes. With D C, you couldn't, at least not back then.

DEV: So every time I see a transformer on a pole, that's Tesla's win.

ASHA: In a way, yes. And a reminder for listeners in South India: Hamfest India twenty twenty-six is on the twenty-eighth and twenty-ninth of November at N I T Karnataka in Surathkal. A great place to see real baluns and antenna tuners up close.

---

ASHA: Let's recap. A transformer transfers energy between A C circuits at the same frequency, using mutual inductance. Voltage follows the turns ratio, current goes the opposite way, and power in equals power out in an ideal transformer.

There are seven types: auto, power, audio, R F, I F, instrument and three-phase. The higher the frequency, the less iron in the core.

Losses: copper, or load losses, are I squared R in the windings. Core, or no-load losses, are mainly hysteresis, fixed with silicon steel, and eddy currents, fixed with laminations.

And for maximum power transfer, the load must match the source. A transformer changes impedance by the square of its turns ratio.

DEV: Next time?

ASHA: Episode four: A C, reactance and resonance. Peak and R M S values, why capacitors and inductors behave differently at different frequencies, and the magic moment when they cancel out and a circuit tunes to one station.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
