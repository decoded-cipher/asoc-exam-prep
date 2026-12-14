---
title: "Episode 2: Capacitors, magnetism and inductors"
parent: Podcast
nav_order: 2
---

# Ham Radio Study Hour, Episode 2: Capacitors, magnetism and inductors

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 21 to 26 (capacitors, capacitance, types, series and parallel, magnetism, flux, permanent magnets, electromagnets, MMF, reluctance, inductors, self and mutual inductance, coefficient of coupling).
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev, still the non-engineer in the room.

ASHA: Last time we covered electricity basics: voltage, current, resistance and Ohm's law. Resistors were our main character. Today we meet two far more interesting components: the capacitor and the inductor. And in between, we'll talk about magnets.

DEV: Why are they more interesting than resistors?

ASHA: Because a resistor only does one thing. It resists, and turns energy into heat. Capacitors and inductors store energy. A capacitor stores it in an electric field, between two plates. An inductor stores it in a magnetic field, around a coil of wire. And every tuned circuit in every radio ever built, the thing that picks out one station from thousands, is made from these two parts together.

DEV: So this episode is setting up the magic of tuning.

ASHA: Exactly. Module four is where they team up. Today we get to know them one at a time.

---

ASHA: Let me give you the big picture first, with two mechanical cousins. A capacitor is like a spring, or a stretched rubber sheet. An inductor is like a heavy flywheel.

DEV: A spring and a flywheel. Okay, why those?

ASHA: A spring resists being stretched further. It stores energy when you compress it, and gives it back when you let go. A capacitor does the same with voltage. It resists any change in voltage.

A flywheel is hard to get spinning, and once it spins, it's hard to stop. An inductor does that with current. It resists any change in current.

DEV: Capacitor resists change in voltage. Inductor resists change in current.

ASHA: That one line is worth remembering for the exam. Now let's start with the capacitor.

---

ASHA: A capacitor is simply two conducting plates, separated by an insulator. That insulator has a special name: the dielectric.

DEV: Dielectric. Just a fancy word for the insulator in the middle.

ASHA: Right. Now connect the capacitor to a battery. The battery pulls electrons off one plate and piles them onto the other plate. So one plate becomes negative, and the other becomes positive. The electrons can't jump across the dielectric, so the charge just sits there, stored.

And the manual makes a specific point here: the charging continues until the voltage across the capacitor equals the applied voltage. Then it stops.

DEV: So a fully charged capacitor sits at the same voltage as the battery.

ASHA: Yes. And then comes the beautiful part. Imagine a water pipe, with a stretchy rubber sheet stretched across it. When you start the pump, water pushes the sheet and it bulges. So for a moment, water moves. But then the sheet pushes back as hard as the pump, and the flow stops. No water ever actually crosses the sheet.

DEV: That's the capacitor charging and then stopping.

ASHA: Exactly. And that's why a capacitor blocks D C. Steady direct current flows for a moment, then stops.

But now imagine the pump keeps reversing direction, back and forth. The sheet keeps flexing one way, then the other, and water sloshes to and fro in the pipe. Water is effectively moving, even though none crosses the sheet.

DEV: And that's A C.

ASHA: That's A C. A capacitor passes A C. Blocks D C, passes A C. That's probably the single most asked fact about capacitors.

DEV: You said "condenser" once. Is that the same thing?

ASHA: Yes. Condenser is the old name for a capacitor, and the manual itself uses both words. If you see condenser in an exam question, just read it as capacitor.

---

DEV: So how do we measure how much a capacitor can store?

ASHA: That's capacitance. It's the ability to store electric charge. The amount of charge stored is capacitance times voltage. Q equals C times V.

The unit is the farad, named after Michael Faraday. But a whole farad is enormous. In practice you'll see microfarads, which are millionths of a farad. Nanofarads, which are thousand-millionths. And picofarads, which are million-millionths. Radio circuits use lots of picofarads.

DEV: And what decides the capacitance?

ASHA: Three things. Plate area, the gap between the plates, and the type of dielectric. The formula is C equals K times A divided by d.

A is the plate area. Bigger plates, more capacitance. Think of a bigger bucket.

d is the distance between the plates. A smaller gap means more capacitance. So capacitance is inversely proportional to the spacing.

And K is the dielectric constant, which depends on the insulating material. A better dielectric gives more capacitance.

DEV: So if I double the gap between the plates?

ASHA: The capacitance halves. And if you double the area, it doubles. Directly proportional to area, inversely proportional to spacing. That's an exam favourite.

DEV: Is every capacitor a component you buy?

ASHA: Good question, and the manual answers it. There are natural capacitors and artificial capacitors. A natural capacitor forms whenever two conductors sit near each other with an insulator between them. Two wires running side by side, for example. Even your body and the ground. Artificial capacitors are the components we build on purpose and put into circuits.

---

ASHA: Now, the types of capacitor. They fall into two families: fixed and variable.

Fixed capacitors are named after their dielectric. The manual lists seven: paper, mica, ceramic, glass, vacuum or gas, oil, and electrolytic.

DEV: Seven. Any quick way to think about them?

ASHA: Let me give each a one-line personality. Paper: old-fashioned, rolled up in a tube. Mica: very stable, loved in radio frequency circuits. Silver mica is a famous one. Ceramic: small, cheap, everywhere, often a little orange disc. Glass: stable and tough. Vacuum or gas: used in high-power transmitters, because they can handle very high voltages. Oil: for heavy power work. And electrolytic: gives a very large capacitance in a small package.

DEV: What's the catch with electrolytic?

ASHA: It's polarised. It has a plus end and a minus end, and you must fit it the right way round. Put one in backwards and it can fail violently, sometimes with a pop and a puff of smoke. They're used in power supplies, for smoothing, which you'll meet in episode six.

DEV: And variable capacitors?

ASHA: In a variable capacitor, you can change the capacitance either by changing how much the plates overlap, which changes the effective area, or by changing the gap between them.

The most famous is the gang capacitor: several variable capacitors on one shaft, all turning together. That's what the big tuning knob on an old radio turned. You could see the metal vanes sliding in and out of each other.

Then there's the trimmer, a tiny variable you set once with a screwdriver and leave alone.

DEV: Does the manual list more types?

ASHA: It does, eight types of variable capacitor, and any could pop up as an option. Air dielectric variables, where metal vanes have just air between them. Then three "straight-line" types. Straight-line capacitance, where the capacitance changes evenly as you turn the knob. Straight-line wavelength, where the wavelength changes evenly. And straight-line frequency, where the frequency changes evenly, so the stations are spread evenly across the dial.

Then multiple or gang capacitors. Midget and micro capacitors, which are just small ones. Differential capacitors. And split-stator capacitors.

DEV: Straight-line capacitance, wavelength, frequency. The name tells you what changes evenly as you turn.

ASHA: Perfect summary. The plates are just cut in different shapes to get that effect.

---

ASHA: Now, combining capacitors. And here's a lovely memory trick. Capacitors do everything backwards compared with resistors.

DEV: Backwards how?

ASHA: For resistors, series adds up. For capacitors, parallel adds up. C total equals C one plus C two plus C three.

Why? Because putting capacitors side by side is like making the plates bigger. More area, more capacitance.

DEV: So series must be the tricky one.

ASHA: Yes. Capacitors in series combine the way resistors do in parallel. One over C total equals one over C one plus one over C two, and so on. The total is always smaller than the smallest capacitor. The manual explains it nicely: putting capacitors in series is like making the dielectric thicker. A bigger gap means less capacitance.

DEV: Example?

ASHA: Ten, twenty-two and forty-seven picofarads in parallel. Just add them. Seventy-nine picofarads.

Now two hundred-picofarad capacitors in series. One over a hundred plus one over a hundred is two over a hundred, so the total is fifty picofarads. Two equal capacitors in series give half.

DEV: Parallel adds, series shrinks. Backwards from resistors.

ASHA: Exactly that.

And one charge calculation to finish. A hundred microfarad capacitor charged to twelve volts. How much charge? Q equals C times V. A hundred millionths times twelve is zero point zero zero one two coulombs.

---

DEV: Let's do magnets. I think everyone's played with fridge magnets.

ASHA: The manual starts simply. A magnet is a piece of iron, nickel, cobalt, steel or certain alloys, usually in the form of a bar, that attracts iron. Interestingly, the manual notes you can even make magnetic alloys from metals that aren't magnetic on their own, like copper, manganese and aluminium.

Every magnet has two poles, north and south. Like poles repel, unlike poles attract.

DEV: North and south because of the compass?

ASHA: Yes. Hang a bar magnet so it can swing freely, and it settles roughly north-south. The end pointing north is called the north pole. That happens because the Earth itself behaves like a huge magnet.

And here's a fun twist. Since unlike poles attract, and the compass's north end is pulled towards the Arctic, the Earth's magnetic pole up there must actually be a magnetic south pole.

DEV: That's a great trivia question.

ASHA: The manual also lists the properties of magnets. A magnet attracts iron. Its magnetism seems concentrated at two points, the poles. The line joining the poles is called the magnetic axis, and the distance between them is the magnetic length. When freely suspended, it rests north-south. And like poles repel, unlike poles attract.

Invisible lines of force surround the magnet. They come out of the north pole and go back into the south pole. If you've ever sprinkled iron filings on paper over a magnet, you've seen these lines.

---

DEV: How do we measure magnetism?

ASHA: There are a few quantities, and this part is mostly about units, which the exam loves.

Magnetic flux is the whole group of field lines coming out of the magnet. Its symbol is the Greek letter phi. In the modern M K S system, its unit is the weber. In the old C G S system, it's the maxwell.

Now, careful. One weber equals ten to the power eight maxwells. A hundred million. The manual has a misprint here and says one weber equals ten maxwells. That's wrong. If an option says ten to the eight, pick that.

DEV: Ten to the eight. Noted. What's next?

ASHA: Flux density, symbol B. It's how many field lines pass through each unit of area. B equals flux divided by area. In M K S, the unit is the tesla. In C G S, it's the gauss. One tesla is ten thousand gauss.

DEV: Weber and maxwell for flux. Tesla and gauss for flux density.

ASHA: Perfect. Then two more ideas that mirror electricity.

Magnetomotive force, or M M F, is the magnetic push that creates flux. It's like voltage for magnetism. In a coil, it equals the number of turns times the current. M M F equals N times I, measured in ampere-turns.

DEV: So a coil of five hundred turns carrying two amps?

ASHA: Five hundred times two, one thousand ampere-turns.

And reluctance is the opposition to magnetic flux. Like resistance, but for magnetism. Iron has low reluctance, so flux happily flows through it. Air has high reluctance.

DEV: M M F is like voltage, reluctance is like resistance, flux is like current.

ASHA: That's a great way to hold it.

---

ASHA: Next, permanent magnets versus electromagnets.

Permanent magnets keep their magnetism once they've been magnetised. The manual lists four classes. Neodymium iron boron, the strongest of all, found in earbuds and hard drives. Samarium cobalt, strong and good at high temperatures. Alnico, which is aluminium, nickel and cobalt. And ceramic or ferrite, the cheap black ones on your fridge.

DEV: Neodymium, samarium cobalt, alnico, ferrite. And what uses them in electronics?

ASHA: Loudspeakers, headphones, moving-coil meters, and radar transmitting tubes. The magnetron in your microwave oven is a cousin of those radar tubes, and it uses permanent magnets too.

An electromagnet is different. Wind a coil of wire tightly, usually around an iron core, and pass a current. It now acts like a magnet. Switch off the current, and the magnetism mostly goes away.

The strength depends on how much current flows and how many turns you have. And if you reverse the direction of the current, the north and south poles swap.

DEV: Where are electromagnets used?

ASHA: Relays, electric bells, the cranes in scrapyards that lift whole cars, and M R I scanners in hospitals.

---

DEV: And now the inductor.

ASHA: The inductor is simply a coil of wire. When current flows through it, it builds a magnetic field around itself. Now here's the key. When the current tries to change, that magnetic field changes too. And a changing magnetic field induces a voltage in the coil, a voltage that pushes back against the change.

That push-back is called back E M F. And the rule that the induced voltage always opposes the change that caused it is called Lenz's law.

DEV: Lenz's law. Opposes the change.

ASHA: Exactly. Think of the heavy flywheel. Hard to get spinning, hard to stop. An inductor makes current sluggish in exactly that way. It doesn't mind steady current, but it fights any change.

You've probably seen this. Pull the plug out of a running vacuum cleaner or a motor and you might see a small spark at the socket. That's the collapsing magnetic field trying to keep the current going.

DEV: So the manual's definition?

ASHA: The manual says inductance is the property of a circuit or component that opposes a change in current. Symbol L, unit the henry. In radio, you'll mostly see microhenries.

DEV: What decides how much inductance a coil has?

ASHA: The manual lists four things.

One, the number of turns. More turns, more inductance. In fact, inductance goes up with the square of the number of turns.

Two, permeability. That's how easily the core material carries magnetic flux. An iron or ferrite core gives far more inductance than air.

Three, the cross-section. A coil with a bigger cross-section has more inductance.

Four, the spacing of the turns. The closer the turns are wound together, the higher the inductance.

DEV: So if I push an iron rod into a coil?

ASHA: The inductance goes up, a lot, because iron has much higher permeability than air.

---

ASHA: Now, there are two types of inductance. Self-inductance and mutual inductance.

Self-inductance is a coil inducing a voltage in itself when its own current changes. That's the back E M F we just talked about.

Mutual inductance is when two coils sit near each other. One coil carries a changing current, its changing flux reaches the second coil, and that induces a voltage in the second coil. Nothing is connected by wire. The energy jumps across through the magnetic field.

DEV: That sounds like wireless charging.

ASHA: That is exactly wireless charging. A coil in the charging pad induces current in a coil inside your phone. Induction cooktops work the same way. And most importantly for our exam, the transformer works on the principle of mutual inductance. That's next episode.

DEV: How well do two coils share their flux?

ASHA: That's measured by the coefficient of coupling, written as K. It's the fraction of one coil's flux that links the other coil.

If all the flux from coil one links coil two, K equals one. That's maximum coupling, also called unity coupling. If the coils are far apart and none of the flux links, K equals zero, and there's no mutual inductance at all.

Bringing the coils closer together raises K. Winding them on a shared iron core raises it further. A high K is called tight coupling, and it induces more voltage in the second coil. A low K is loose coupling, and induces less.

DEV: So K always sits between zero and one.

ASHA: Always between zero and one.

---

DEV: Any safety notes this time?

ASHA: An important one. Large capacitors in power supplies, old televisions and transmitter amplifiers can hold a dangerous, even lethal, charge long after the equipment is switched off and unplugged. Experienced hams always discharge big capacitors before touching anything inside.

DEV: And some fun facts?

ASHA: Your phone's touchscreen is a grid of tiny capacitors. Your finger changes their capacitance, and that's how the screen knows where you touched. That's also why it doesn't work with most gloves.

A camera flash charges a capacitor for a second or two, then dumps all that energy into the flash tube in about a thousandth of a second.

And a car's ignition coil uses a collapsing magnetic field to turn twelve volts into twenty thousand volts or more, to make the spark plug fire.

---

ASHA: Exam traps, quick fire. I say it, you finish it.

DEV: Go.

ASHA: Capacitance and plate area.

DEV: Directly proportional.

ASHA: Capacitance and plate spacing.

DEV: Inversely proportional.

ASHA: Capacitors in parallel.

DEV: Add up.

ASHA: Capacitors in series.

DEV: Less than the smallest.

ASHA: One weber.

DEV: Ten to the eight maxwells. Not ten.

ASHA: Unit of flux density.

DEV: Tesla in M K S, gauss in C G S.

ASHA: M M F.

DEV: N times I, in ampere-turns.

ASHA: An inductor opposes...

DEV: A change in current.

ASHA: Transformers work on...

DEV: Mutual inductance.

ASHA: Maximum coefficient of coupling.

DEV: One.

---

ASHA: Quiz time. Pause after each question and answer out loud.

Question one. Which component blocks D C but lets A C through?

[PAUSE 4]

DEV: The capacitor.

ASHA: Question two. Three thirty-picofarad capacitors are connected in series. What's the total?

[PAUSE 6]

DEV: Equal capacitors in series: divide by the number. Thirty divided by three. Ten picofarads.

ASHA: Question three. Which type of capacitor is polarised and must be fitted the right way round?

[PAUSE 4]

DEV: Electrolytic.

ASHA: Question four. What's the S I unit of magnetic flux, and what's the S I unit of flux density?

[PAUSE 5]

DEV: Weber for flux, tesla for flux density.

ASHA: Question five. What happens to a coil's inductance if you put an iron core inside it?

[PAUSE 4]

DEV: It increases, because iron has much higher permeability than air.

ASHA: Question six. State Lenz's law in one sentence.

[PAUSE 6]

DEV: An induced voltage always acts to oppose the change that produced it.

ASHA: Question seven. Two coils are wound on the same iron core so that all the flux links both. What's the coefficient of coupling?

[PAUSE 4]

DEV: K equals one. Unity coupling.

ASHA: Question eight. Name the four main types of permanent magnet material.

[PAUSE 7]

DEV: Neodymium iron boron, samarium cobalt, alnico, and ceramic or ferrite.

ASHA: Eight out of eight again!

---

DEV: Anything fun from the ham world this week?

ASHA: Here's one that fits today's topic. Back in July twenty twenty-five, Group Captain Shubhanshu Shukla, India's astronaut on the International Space Station during the Axiom four mission, made an amateur radio contact with students and scientists at the U R Rao Satellite Centre in Bengaluru. He's a licensed ham himself, call sign V U two T N I. The contact was organised by A R I S S, Amateur Radio on the International Space Station.

DEV: An Indian astronaut using ham radio from space. That's amazing.

ASHA: And every radio in that chain, on the station and on the ground, has tuned circuits made of exactly the capacitors and inductors we talked about today.

---

ASHA: Let's recap. A capacitor is two plates with a dielectric between them. It stores charge, Q equals C V, measured in farads. It blocks D C and passes A C. Capacitance goes up with plate area and down with spacing. Parallel capacitors add, series capacitors shrink.

Magnets have north and south poles. Like poles repel. Flux is in webers or maxwells, flux density in teslas or gauss. M M F is N times I, and reluctance opposes flux.

An inductor is a coil that opposes changes in current, measured in henries. More turns, an iron core, a bigger cross-section and closer turns all raise inductance. Self-inductance is a coil acting on itself. Mutual inductance is one coil acting on another, and the coefficient of coupling K runs from zero to one.

DEV: Next time?

ASHA: Episode three: transformers. How two coils and a lump of iron can turn two hundred and thirty volts into twelve, why transformers hum, and how they help match a transmitter to an antenna.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
