---
title: "Episode 4: AC, reactance and resonance"
parent: Podcast
nav_order: 4
---

# Ham Radio Study Hour, Episode 4: AC, reactance and resonance

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 31 to 33 (sine wave, frequency, period, wavelength, peak, average and RMS values, phase, reactance, impedance, power factor, resonance in series and parallel circuits), plus coupled circuits and Q from the syllabus.
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Asha, you've been teasing this episode for a while.

ASHA: I have, because today we reach the single most important idea in radio. Resonance. It's how your receiver picks one station out of the thousands of signals hitting its antenna at every moment.

But to get there, we need a few building blocks. First, how we describe and measure A C. Then phase, reactance, impedance and power factor. Then resonance itself, series and parallel. And finally coupled circuits and something called Q.

DEV: That's a big list.

ASHA: It is, but each piece is small. And I promise there's a swing in this story.

---

ASHA: Let's start with the shape of A C. Alternating current rises from zero up to a positive peak, falls back through zero to a negative peak, and then returns to zero. That's one complete cycle. And the smooth curve it traces is called a sine wave.

DEV: Why a sine wave and not some other shape?

ASHA: Because of how A C is generated. Picture a rider on a giant wheel at a fair. If you plot their height above the axle against time, as the wheel turns steadily, you draw a perfect sine wave. A generator's armature turns in a circle in just the same way. The manual even defines phase as the angular position of the armature in an A C generator.

---

DEV: Okay. How do we describe a sine wave?

ASHA: With three numbers. Frequency, period and wavelength.

Frequency is the number of cycles per second. The unit is the hertz. Indian mains is fifty hertz, fifty cycles every second. The forty-metre amateur band is around seven million hertz, seven megahertz.

Period is the time taken for one cycle. Period equals one over frequency. At fifty hertz, the period is one fiftieth of a second, zero point zero two seconds, or twenty milliseconds.

DEV: And wavelength?

ASHA: Wavelength is the length of one complete cycle. For a radio wave, it's the distance the wave travels during one cycle. And radio waves travel at the speed of light. The manual gives it as a hundred and eighty-six thousand miles per second, or three times ten to the ten centimetres per second. That's three hundred million metres per second.

Here's the formula every ham knows by heart. Wavelength in metres equals three hundred divided by the frequency in megahertz.

DEV: So seven megahertz?

ASHA: Three hundred divided by seven, about forty-three metres. That's why it's called the forty-metre band. Fourteen megahertz is about twenty metres. And a hundred and forty-four megahertz is about two metres. That's why amateur bands are named in metres.

DEV: Higher frequency, shorter wavelength.

ASHA: Always.

---

ASHA: Now, here's a puzzle. An A C voltage keeps changing all the time. So when we say "two hundred and thirty volts", which number do we mean?

DEV: Good question. Which one?

ASHA: There are four ways to describe it.

The peak value is the highest point of the wave. It applies to either the positive or the negative peak.

Peak-to-peak is from the very top to the very bottom. That's twice the peak.

The average value is the arithmetic average of all the values over half a cycle. It's zero point six three seven times the peak.

And the R M S value. R M S stands for root mean square. It's zero point seven zero seven times the peak.

DEV: Which one is the useful one?

ASHA: R M S. The manual defines it beautifully. The R M S value of an alternating current is the value of the direct current that would produce the same heating effect in a conductor.

So if your heater runs on two hundred and thirty volts R M S A C, it gets exactly as hot as it would on two hundred and thirty volts D C.

And the name tells you how to calculate it. Square all the instantaneous values, take the mean, then take the square root. Root of the mean of the squares.

DEV: So the two hundred and thirty volts on my wall is R M S.

ASHA: Yes. And here's the scary part. Its peak is two hundred thirty divided by zero point seven zero seven, about three hundred and twenty-five volts. That's why mains shocks are worse than the number suggests.

DEV: Let me get the numbers straight. R M S is zero point seven zero seven times peak. Average is zero point six three seven times peak.

ASHA: And the reverse: peak is one point four one four times R M S. Let's try one. A sine wave with a hundred volts peak.

DEV: R M S is seventy point seven volts. Average is sixty-three point seven volts.

ASHA: Perfect.

---

ASHA: Now, phase. Phase describes where in its cycle a wave is at a given moment, measured in degrees. One full cycle is three hundred and sixty degrees.

Two waves that rise and fall in step, reaching their peaks at the same moment, are in phase. If one reaches its peak a quarter cycle earlier, it leads the other by ninety degrees. That difference is called the phase angle.

DEV: Like two runners on a circular track?

ASHA: Exactly. Side by side, they're in phase. If one is a quarter-lap ahead, it leads by ninety degrees.

Now, the important part. In each basic component, voltage and current have a fixed phase relationship.

In a resistor, voltage and current are in phase. They rise and fall together.

In an inductor, voltage leads current by ninety degrees. Remember, the coil resists any change in current, so the current lags behind.

In a capacitor, current leads voltage by ninety degrees. Current has to flow in first to build up the voltage on the plates.

DEV: That's confusing. Inductor, voltage first. Capacitor, current first.

ASHA: There's a famous memory trick. The word CIVIL. C, I, V, I, L.

In a C, capacitor, I comes before V. Current leads.

V comes before I in an L, an inductor. Voltage leads.

DEV: CIVIL. C I V. V I L. I like that.

---

ASHA: Now reactance. Capacitors and inductors oppose A C, but in a different way from resistors. A resistor turns energy into heat. A capacitor or inductor stores energy and gives it back. This opposition is called reactance, symbol X, and it's measured in ohms.

And the manual makes a point: we speak of reactance only for A C, including audio and radio frequencies. Not D C.

DEV: So two kinds of reactance.

ASHA: Inductive reactance, X L, equals two pi f L. Two pi is about six point two eight, f is the frequency in hertz, and L is the inductance in henries.

Notice f is on top. So inductive reactance rises with frequency. A coil is almost a short circuit for D C, but a big obstacle at high frequency.

DEV: So a coil blocks radio frequencies but lets D C through.

ASHA: Exactly. And that's a real component called an R F choke. A coil that lets D C pass but chokes off R F.

Capacitive reactance, X C, equals one over two pi f C. Now f is underneath. So capacitive reactance falls as frequency rises. A capacitor is an open circuit for D C, and almost a short circuit at high frequency.

DEV: So capacitors are used to send R F to ground?

ASHA: Yes, that's called bypassing. A bypass capacitor gives R F an easy path to ground while D C is blocked.

So the two behave as opposites. X L goes up with frequency. X C goes down. And that is the key to resonance.

DEV: Can we do the manual's examples?

ASHA: Sure. A six point eight microhenry inductor at seven megahertz. Two pi, times seven million, times zero point zero zero zero zero zero six eight. About two hundred ninety-nine ohms.

And a thirty-three picofarad capacitor at seven megahertz. One over two pi times seven million times thirty-three picofarads. About six hundred eighty-nine ohms.

DEV: I won't do those in my head, but I get the idea.

ASHA: In the exam you'll usually be asked what happens when frequency changes. For example, if the frequency doubles, the capacitive reactance halves. And the inductive reactance doubles.

---

ASHA: Next, impedance. The manual defines it as the opposition to current from a combination of components, like resistors, inductors and capacitors. Symbol Z, measured in ohms.

DEV: Can I just add resistance and reactance together?

ASHA: No, and that's the subtle part. Reactance is ninety degrees out of step with resistance. So they combine like the two sides of a right-angled triangle. Z equals the square root of R squared plus X squared. And if there's both inductance and capacitance, X is X L minus X C, because they work in opposite directions.

DEV: Pythagoras from school!

ASHA: Exactly. Example: thirty ohms of resistance in series with forty ohms of inductive reactance. Thirty squared is nine hundred. Forty squared is sixteen hundred. Add them: two thousand five hundred. Square root: fifty ohms.

DEV: Three, four, five triangle. Thirty, forty, fifty.

ASHA: Nicely spotted. And Ohm's law still works for A C, with Z in place of R. V equals I times Z.

---

ASHA: Power factor. In an A C circuit with reactance, voltage and current aren't perfectly in step. So not all the current does useful work.

True power, in watts, is the power actually used. Apparent power is just V times I. And power factor is true power divided by apparent power. The manual gives it as R over Z, which also equals the cosine of the phase angle.

DEV: In our example?

ASHA: R is thirty, Z is fifty. Power factor is zero point six.

A pure resistor has a power factor of one. All the power is used. A pure inductor or pure capacitor has a power factor of zero. It just stores and returns energy, using nothing.

DEV: Does power factor matter in real life?

ASHA: A lot. Factories with lots of motors often have a poor power factor. The grid still has to carry all that extra current, so electricity boards penalise them. That's why you see big capacitor banks in factories, to correct the power factor.

---

ASHA: Okay. Now the moment we've been building to. Resonance.

DEV: The swing story.

ASHA: The swing story. Push a child's swing at random moments, and not much happens. Push it at exactly its natural rhythm, and it swings higher and higher with very little effort. That natural rhythm is the swing's resonant frequency.

An inductor and a capacitor together behave like that swing. Energy sloshes back and forth between the capacitor's electric field and the inductor's magnetic field, at one natural frequency. Feed in a signal at that frequency, and the circuit responds strongly. Feed in other frequencies, and it barely reacts.

DEV: And how do we find that frequency?

ASHA: Remember, X L rises with frequency and X C falls. So at exactly one frequency, they're equal. And since they act in opposite directions, a hundred and eighty degrees apart, they cancel out completely. That's resonance.

Set two pi f L equal to one over two pi f C, solve for f, and you get: f equals one over two pi times the square root of L C.

DEV: So bigger L or bigger C means...

ASHA: A lower resonant frequency. Smaller values, higher frequency.

And the manual specifically says "make sure you learn it" about this shortcut for radio work. L times C equals twenty-five thousand three hundred and thirty, divided by f squared. With f in megahertz, L in microhenries, and C in picofarads.

DEV: Twenty-five thousand three hundred thirty. Let's try it.

ASHA: L is ten microhenries, C is a hundred picofarads. L times C is one thousand. So f squared equals twenty-five thousand three hundred thirty divided by a thousand, twenty-five point three three. Square root: about five point zero three megahertz.

DEV: And on a radio, turning the tuning knob changes the capacitor...

ASHA: Which changes the resonant frequency, so the circuit's natural rhythm matches the station you want. Every station you've ever tuned in was a resonance.

---

ASHA: Now there are two ways to build a resonant circuit, and they behave in opposite ways.

In series resonance, the L and C are in series. At resonance, the reactances cancel, so the only opposition left is the resistance of the coil. The impedance is at its minimum, and it's purely resistive. The current is at its maximum. The circuit welcomes the resonant frequency. It's sometimes called an acceptor circuit.

DEV: And parallel?

ASHA: In parallel resonance, L and C are side by side. This is often called a tank circuit. At resonance, the impedance rises to a maximum, and the current from the source is at a minimum. It's sometimes called a rejector circuit.

DEV: Series: minimum impedance, maximum current. Parallel: maximum impedance.

ASHA: Exactly. And the manual has one statement it calls "profoundly important" and asks you to read several times. Here it is:

For a series circuit at resonance, frequencies far removed from resonance see an ever increasing impedance. For a parallel circuit at resonance, frequencies far removed from resonance see an ever decreasing impedance.

DEV: Let me think about that. So a parallel tank circuit connected from the signal line to ground...

ASHA: At resonance, it has such high impedance that it's almost invisible, so your wanted signal passes right by. But as you move away from resonance, its impedance falls, and other signals leak away to ground. Far from resonance, it looks like a short to ground.

DEV: So it keeps the station I want and dumps the rest.

ASHA: That's how tuned circuits filter signals in a radio.

---

ASHA: The syllabus also mentions coupled circuits, right next to resonance.

Two tuned circuits are coupled when energy passes from one to the other, usually because their coils share magnetic flux. That's mutual inductance from episode two. The I F transformers inside every superhet receiver are exactly this: two tuned circuits in one little metal can.

DEV: And how tightly they're coupled matters?

ASHA: It changes the shape of the response. With loose coupling, coils far apart, little energy transfers. You get one narrow, low peak. Very selective, but weak.

At critical coupling, you get the most energy transfer possible while still having a single peak. One tall peak.

With tight coupling, coils close together, each circuit pulls the other off tune. The response splits into two humps with a dip in between, and the bandwidth gets wider.

DEV: Any analogy?

ASHA: Two swings tied together with a rubber band. A slack band barely moves the second swing. A tight band makes the two swings fight, so they rock at two slightly different rhythms.

Designers usually choose coupling just over critical. That gives a flat-topped response, wide enough for speech, but still rejecting the neighbouring stations.

---

ASHA: Last idea. Q, the quality factor. Q measures how sharp the resonance is.

High Q means a tall, narrow peak. The circuit picks one frequency and rejects its neighbours. That's good selectivity. Low Q means a broad, gentle peak.

And there's a simple formula. Bandwidth equals the resonant frequency divided by Q.

DEV: Example?

ASHA: A circuit tuned to seven megahertz with a Q of a hundred. Seven million divided by a hundred is seventy thousand hertz. Seventy kilohertz of bandwidth.

Resistance in the circuit lowers Q, the way friction makes a swing stop sooner. An ordinary coil and capacitor might manage a Q of about a hundred. A quartz crystal can reach ten thousand or more. That's why crystals are used for very stable, very sharp circuits. More on that in episode eight.

---

DEV: Fun facts?

ASHA: Soldiers break step when marching across a bridge, so their rhythm can't accidentally match the bridge's natural frequency and set it swinging.

A trained singer can shatter a wine glass by holding a note at the glass's resonant frequency.

And radio waves, light, X-rays and the waves in a microwave oven are all the same thing: electromagnetic waves. They differ only in frequency and wavelength.

---

ASHA: Exam traps, quick fire.

DEV: Ready.

ASHA: R M S equals...

DEV: Zero point seven zero seven times peak.

ASHA: Average equals...

DEV: Zero point six three seven times peak.

ASHA: Peak equals...

DEV: One point four one four times R M S.

ASHA: X L with frequency.

DEV: Goes up.

ASHA: X C with frequency.

DEV: Goes down.

ASHA: At resonance, the impedance is...

DEV: Purely resistive.

ASHA: Series resonance.

DEV: Minimum impedance, maximum current.

ASHA: Parallel resonance.

DEV: Maximum impedance.

ASHA: Power factor.

DEV: R over Z, cosine of the phase angle.

ASHA: Phase trick.

DEV: CIVIL.

ASHA: Wavelength.

DEV: Three hundred divided by megahertz.

---

ASHA: Quiz time. Pause and answer out loud.

Question one. What's the period of a fifty hertz wave?

[PAUSE 5]

DEV: One over fifty. Zero point zero two seconds, twenty milliseconds.

ASHA: Question two. A meter reads ten volts R M S. What's the peak voltage?

[PAUSE 5]

DEV: Ten times one point four one four. About fourteen point one volts.

ASHA: Question three. In which component does current lead voltage by ninety degrees?

[PAUSE 4]

DEV: The capacitor. CIVIL.

ASHA: Question four. What happens to a capacitor's reactance if the frequency doubles?

[PAUSE 4]

DEV: It halves.

ASHA: Question five. At series resonance, is the impedance at its maximum or its minimum?

[PAUSE 4]

DEV: Minimum.

ASHA: Question six. If you increase the capacitance in a tuned circuit, does the resonant frequency go up or down?

[PAUSE 4]

DEV: Down.

ASHA: Question seven. What's the wavelength of a twenty-one megahertz signal?

[PAUSE 5]

DEV: Three hundred divided by twenty-one. About fourteen point three metres. That's the fifteen-metre band.

ASHA: Question eight. A circuit has six ohms resistance and eight ohms reactance. Find the impedance and the power factor.

[PAUSE 7]

DEV: Six squared is thirty-six, eight squared is sixty-four, total a hundred, square root ten. Z is ten ohms. Power factor is six over ten, zero point six.

ASHA: Excellent. All eight.

---

DEV: Any news for us?

ASHA: Here's one that connects nicely to resonance. Every year, hams around the world chase rare stations in faraway places. These trips are called DXpeditions. In March twenty twenty-five, a team operated from South Andaman Island as V U four A X, running six stations non-stop in intense heat and humidity. The Andaman and Nicobar Islands, with the V U four prefix, are one of the most wanted places in the world for hams to contact.

DEV: So there's a part of India that foreign hams are desperate to talk to.

ASHA: Two parts, actually. Lakshadweep, with the V U seven prefix, is also very rare. And every one of those contacts relied on tuned circuits resonating at exactly the right frequency.

---

ASHA: Recap. A C is a sine wave. Frequency in hertz, period is one over frequency, and wavelength in metres is three hundred over megahertz. R M S is zero point seven zero seven of peak, and it's the D C equivalent for heating. Average is zero point six three seven of peak.

In a resistor, voltage and current are in phase. CIVIL for capacitors and inductors.

X L equals two pi f L, rising with frequency. X C equals one over two pi f C, falling with frequency. Impedance combines R and X like a right-angled triangle. Power factor is R over Z.

At resonance, X L equals X C and they cancel. f equals one over two pi root L C, or L C equals twenty-five thousand three hundred thirty over f squared. Series resonance gives minimum impedance. Parallel gives maximum. Q measures sharpness, and bandwidth equals frequency over Q.

DEV: Next time?

ASHA: Episode five: semiconductors and diodes. Why silicon is special, what P type and N type mean, and how a diode works like a one-way valve for electricity.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
