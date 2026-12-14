---
title: "Episode 13: Antennas"
parent: Podcast
nav_order: 13
---

# Ham Radio Study Hour, Episode 13: Antennas

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 79 to 88 (aerial, reciprocity, wavelength, impedance, directivity, bandwidth, beamwidth, polarisation, half-wave dipole, inverted V, Yagi, folded dipole, rhombic, kinds of radio signals, exercises) and the General Grade pages 105 to 106 (principles of radiation, efficiency, power gain, impedance matching, standing waves), plus the study notes for Module 13.
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Last time, propagation. Ground wave, sky wave, the ionosphere and the skip zone. But all of that starts with one piece of wire, doesn't it?

ASHA: It does. Today is all about antennas. The manual calls them aerials. Both words mean exactly the same thing.

Ask any experienced ham where to spend money, and they'll say: the antenna. A good antenna on a modest radio beats a great radio on a poor antenna, every time.

Today we'll cover what an antenna does, how it radiates, wavelength and antenna length, the half-wave dipole, the words used to describe antennas, the inverted V, the Yagi, the folded dipole, the rhombic and others, feed lines, matching and S W R, and how to make an antenna electrically longer or shorter.

---

ASHA: Let's start with a picture. A guitar string.

A guitar string of a particular length rings strongly at one particular note. Pluck it, and it vibrates happily at that pitch. An antenna is similar. A wire of the right length for a frequency is resonant at that frequency, and it takes power from the transmitter and launches it into space very efficiently.

DEV: So the length of the wire is like tuning the string.

ASHA: Exactly. Change the length, and you change the frequency it likes.

---

ASHA: Now, the manual's definition. An aerial is a system of wires used for transmitting radio waves at transmitting stations, and for receiving them at receiving installations. In other words, an antenna is a converter.

When transmitting, it converts high frequency alternating current from the transmitter into radio waves, electromagnetic waves, radiated into space.

When receiving, a passing electromagnetic wave induces a small current in the antenna, and that current goes to the receiver as the signal.

DEV: Does the same antenna do both?

ASHA: Yes, and equally well. This is called antenna reciprocity. It's why one antenna can serve a whole transceiver. The manual's example is radar. The radar antenna is switched back and forth, first connected to the transmitter output, then to the receiver input.

---

DEV: How does a wire actually throw a wave into space? That's always puzzled me.

ASHA: This is a General Grade item, the principles of radiation. Four steps.

One. The transmitter pushes radio frequency current back and forth along the wire, millions of times a second.

Two. The moving charge creates a magnetic field around the wire. And the voltage between the ends creates an electric field.

Three. Because the current reverses so fast, the fields can't collapse back into the wire before the next cycle starts. They break away and travel outward as an electromagnetic wave, at the speed of light. The electric and magnetic fields are at right angles to each other, and to the direction of travel.

Four. When that wave reaches a distant wire, it induces a tiny matching current. That's reception.

DEV: Why does it need to be so fast?

ASHA: Think of a pond. Dip your finger in slowly, and the water just moves aside. Wiggle it fast, and ripples run away across the surface. Radio is the same. At fifty hertz, our mains frequency, almost nothing radiates. At megahertz, the wire radiates beautifully.

---

ASHA: Next, wavelength. The manual says radio waves travel at the speed of light, three hundred million metres per second, whatever their frequency. Or a hundred and eighty-six thousand miles per second, if you prefer. The wavelength is the speed divided by the frequency. Lambda equals c over f.

The handy ham version is: wavelength in metres equals three hundred divided by the frequency in megahertz.

DEV: So seven megahertz is about forty-three metres. Fourteen megahertz is about twenty-one metres.

ASHA: Right. Most practical antennas are a half wavelength or a quarter wavelength long. But in a real wire, the wave travels slightly slower than in free space, and the ends add a little capacitance. So a practical half-wave dipole is about five percent shorter than the theoretical half wavelength.

The practical formula is: half-wave dipole length in metres is about one hundred and forty-three divided by the frequency in megahertz.

DEV: One fifty would be exactly half of three hundred. And one forty-three is five percent less.

ASHA: Exactly. That's the logic.

---

ASHA: Now, the most important antenna of all. The half-wave dipole.

The manual says the fundamental radio antenna is a metal rod or tube about half a wavelength long at the operating frequency. It's defined as a symmetrical antenna in which the two ends are at equal potential relative to the midpoint. It's usually split in the middle and fed at the centre.

Its other name is the zero-dee-bee gain antenna. It's the reference that all other antennas are compared with.

DEV: Why compare everything with a dipole?

ASHA: Because it's simple, and everybody can build the same one. Like using a standard one-kilogram weight to compare everything else.

---

ASHA: Here's a really important exam point. How voltage and current are spread along the dipole.

The manual explains that almost all transmitting antennas work with standing waves of voltage and current along them. The current flows to the open end of the wire, can't go any further, and drops to zero there. So in a half-wave dipole, current is maximum at the centre and minimum at the ends. And voltage is the opposite: maximum at the ends and minimum at the centre.

DEV: Current in the centre, voltage at the ends.

ASHA: Yes. And the current distribution along the dipole is sinusoidal, shaped like half a sine wave. That's a direct exam question in the manual's exercises.

DEV: So the ends of the antenna have high voltage on them.

ASHA: Very high, when transmitting. That's why the ends need good insulators, and why you should never touch the end of an antenna while someone is transmitting.

The manual also says this standing wave pattern doesn't depend on whether the antenna is horizontal, vertical or sloping. It doesn't depend on the power, and it doesn't depend on the thickness of the elements.

---

DEV: Why feed the dipole in the centre?

ASHA: The manual gives the reason. The centre is the maximum current, minimum voltage point. And it's much easier to make transmission lines for low voltage than for high voltage.

Also, when the dipole is resonant, its inductive reactance and capacitive reactance cancel each other out. That leaves only resistance. So at resonance, the impedance at the centre is purely resistive, about seventy-two ohms. Some books say seventy-three. That's a nice match for fifty or seventy-five ohm coaxial cable.

DEV: Seventy-two ohms, not seven hundred and twenty.

ASHA: Exactly. One of the manual's model questions offers six-fifty, seven-twenty and eight hundred ohms as choices. None of those is correct. The answer is "none". Don't be fooled.

ASHA: Another point from the manual. A dipole is the equivalent of a resonant circuit. It has distributed inductance, capacitance and resistance along its length. Like an L C circuit, it's resonant at one frequency, the one it was cut for. To change that frequency, you change the length.

DEV: But it still works a little either side?

ASHA: Yes, over a range of several percent either side of resonance. That's its bandwidth. And here's another exam point. How broadly it tunes depends on its Q, and its Q depends on the thickness of the element. A thicker element has a lower Q and a wider bandwidth. Decreasing Q increases bandwidth.

---

ASHA: Now the words used to describe antennas.

Radiation pattern. A point source would radiate equally in all directions, but real antennas never do. Each one radiates more in some directions and less, or nothing, in others. A drawing of this is called a polar diagram, or directivity pattern. It applies to both transmitting and receiving.

For a dipole, the pattern seen from above is a figure of eight. It radiates best broadside, at right angles to the wire, and least off the ends.

Directivity. How much the antenna favours some directions over others.

Gain. How much stronger the signal is in the best direction, compared with a reference dipole, measured in decibels. The manual's key values: three dee bee is twice the power. Six dee bee is four times. Ten dee bee is ten times.

DEV: So if my beam antenna has three dee bee gain, it's like running double power into a dipole.

ASHA: Exactly the manual's explanation. But remember, an antenna with gain doesn't create power. It concentrates it, like a torch reflector focusing the bulb's light into a beam. The more it concentrates, the more carefully you have to point it.

Beamwidth. The angle between the two half-power points of the main lobe. Those are the points where the power has fallen by half, which is three dee bee down. It's quoted in degrees. A narrow beam means high gain.

Bandwidth. The range of frequencies over which the antenna works satisfactorily. The manual says it keeps its required characteristics, gain, S W R, pattern, polarisation and impedance, and it's usually taken between the half-power points.

Front-to-back ratio. The power radiated forward divided by the power radiated backward.

And polarisation. The manual defines it as the direction of the electric field of the wave, relative to the ground. If the electric field is vertical, the wave is vertically polarised. If horizontal, horizontally polarised. With a simple antenna, the antenna's position decides it. A vertical antenna gives vertical polarisation, a horizontal one gives horizontal.

DEV: Polarisation is the electric field. Not the magnetic field.

ASHA: That's the trap. The E field.

DEV: Does polarisation matter in practice?

ASHA: A lot on V H F and U H F. A vertical antenna talking to a horizontal one loses a big chunk of signal. Most V H F F M and repeater work uses vertical antennas. On H F, the ionosphere scrambles the polarisation anyway, so it matters much less.

---

ASHA: Now let's meet the antennas themselves. First, the inverted V, also called the drooping doublet.

Picture a dipole, but instead of being stretched flat between two poles, the centre is pulled up on a single high support, and the two ends slope down towards the ground. Like an upside-down letter V.

DEV: Why would you do that?

ASHA: The manual lists the advantages. It needs only one supporting structure. Cut for a single band, it's more or less omnidirectional. It gives a good mix of vertical and horizontal polarisation, so it's good for both local and DX contacts. Its low-angle radiation compares well with a full-size quarter-wave vertical.

The manual's practical details. For single band use, cut it the same length as a half-wave doublet, and feed it with fifty-two ohm coaxial cable. The centre, the feed point, should be as high as possible, preferably a quarter wavelength or more above ground. The apex angle, at the top of the V, should be close to ninety degrees. Less than ninety degrees causes too much cancellation of the signal, and should be avoided.

DEV: What should hold it up?

ASHA: The manual prefers a wooden mast, so the antenna's field isn't disturbed. A branch on a tall tree also works well, if the area below is open.

And because the ends are close to the ground, an inverted V ends up slightly shorter than a flat dipole. No exact formula works, because ground and surroundings vary. So the manual's tuning method is: put an S W R bridge in the coax feed line, and trim an inch at a time off each end until you get the lowest S W R.

DEV: An inch at a time. Very patient.

ASHA: Antenna building rewards patience. One more point. The multi-band version becomes somewhat directional above seven megahertz, off the ends, not broadside. That's because the legs are long in terms of wavelength at fourteen, twenty-one and twenty-eight megahertz.

---

ASHA: Next, the famous Yagi, or Yagi-Uda antenna. The manual calls it a parasitic array.

It starts with a driven element, a half-wave dipole connected to the radio. Then there are extra metal rods parallel to it, which are not connected to anything. These are the parasitic elements.

The rod behind the driven element is the reflector. There's only ever one. It's slightly longer than the driven element.

The rods in front are the directors. There can be one, or several. They're slightly shorter than the driven element.

DEV: How do rods that aren't connected to anything do anything?

ASHA: The driven element radiates. Some of that energy induces current in the parasitic elements, and they re-radiate it. By choosing their lengths and spacings carefully, the re-radiated energy is timed so it adds up in front of the antenna, and cancels behind. So the radiation is concentrated forward, in the direction of the directors.

When receiving, it works the same way in reverse. Signals from the front are reinforced, and signals from behind are cancelled.

DEV: Like a group of friends at a cricket match. If they all shout together towards the pitch at the same moment, the player hears them. Behind them, the shouts cancel out.

ASHA: That works. And here's a memory trick for the exam. The reflector is the longest and sits at the rear. The directors are shorter and point the way to go. The director is always shorter than the driven element.

DEV: And the Yagi's feed impedance?

ASHA: The manual says that because the driven element's current combines what it gets from the transmitter and what comes back from the parasitic elements, the feed point impedance is much less than the seventy-two ohms of a plain dipole.

DEV: And Yagis are used for?

ASHA: The manual's exercises answer: television. Those antennas on every rooftop in India in the Doordarshan days were Yagis. And of course ham beam antennas.

---

ASHA: Next, the folded dipole. Imagine two half-wave dipoles connected in parallel, one a continuous rod and the other split in the centre, with their ends joined. The feed line connects to the split one.

Its pattern is bidirectional, just like an ordinary dipole. But its input impedance is much higher. If all parts are the same thickness, the feed point impedance is two hundred and eighty-eight ohms. That's an excellent match for three hundred ohm twin-lead.

DEV: Twin-lead is the flat ribbon cable old T Vs used?

ASHA: Exactly. And in fact, the driven element of many T V Yagis is a folded dipole.

---

ASHA: Next, the rhombic. The manual says it's a very efficient antenna with a broad frequency range, used in big communication facilities that have the space for it. Think of it as a double V, a diamond-shaped structure of wires lying flat, horizontal. It can be terminated or unterminated, and the difference between the two is directivity. A terminated rhombic is highly directional, in one direction.

DEV: How big?

ASHA: Very big. Hundreds of metres. That's its downside. Lots of land.

ASHA: A few more antennas from the study notes.

The quarter-wave vertical, or ground plane. A quarter-wave rod standing vertically, working against the ground or against radial wires. It's half the length of a dipole. It radiates in all directions in the horizontal plane, at a low angle. Good for DX, and the standard mobile antenna.

DEV: Like the stick antenna on a car.

ASHA: Exactly. A car's F M antenna is often a quarter-wave vertical about seventy-five centimetres long, which matches a quarter wavelength at about a hundred megahertz.

The log-periodic. A row of dipoles of gradually changing lengths. Directional, and it works over a very wide range of frequencies.

The helical. A wire wound in a spiral, like a spring. It's directional and produces circular polarisation, which is very useful for satellites, because a satellite tumbles and its polarisation keeps changing.

The parabolic dish. A curved reflector that focuses waves onto a feed. A very narrow beam and very high gain. Used for microwaves, radar and satellite T V. The exam asks which antenna radar uses. Parabolic dishes.

And the horn. A flared metal mouth on the end of a waveguide. Used at microwaves, often as the feed for a dish. At microwave frequencies the antenna parts are small enough to shape the waves like light. That's why we use horns, dishes and waveguides.

---

ASHA: Now the General Grade material on efficiency and gain.

The manual says an efficient antenna wastes very little energy during radiation. It talks about power gain, the ratio of the power radiated by the antenna to that of a reference antenna, usually a basic dipole. Both must be fed in the same way and placed in the same position. A single dipole without a reflector has a power gain of one, unity. An array of several dipoles in the same position, fed with the same line, has a power gain of more than one.

There's also radiation resistance. It's the part of the antenna's impedance that represents power actually sent into space. About seventy-three ohms for a half-wave dipole. The real resistance of the wire only wastes power as heat. An efficient antenna has a high radiation resistance compared with its loss resistance.

The manual also makes an interesting point. A transmitting antenna must have exact dimensions. A receiving antenna's dimensions aren't critical at low frequencies, but become more critical as the frequency goes up. The manual's example: a T V antenna. Raise it a few inches, or turn it slightly, and a snowy picture becomes clear.

DEV: I remember adjusting the antenna on the roof while someone shouted from inside, "Now it's clear! No, go back!"

ASHA: Every Indian household did that!

---

ASHA: Next, feed lines, matching and S W R.

The feed line carries power from the radio to the antenna. There are two main kinds.

Coaxial cable, or coax. A centre wire inside a shielded tube. Usually fifty or seventy-five ohms. It's unbalanced.

Twin-lead, or ladder line. Two parallel wires, three hundred or four hundred and fifty ohms. It's balanced.

A balun connects a balanced antenna, like a dipole, to an unbalanced coax line. The name comes from balanced to unbalanced.

DEV: And why does matching matter?

ASHA: The General Grade pages explain it. The feed line's characteristic impedance should equal the antenna's impedance. With a good match, all the available power is absorbed and radiated by the antenna, with nothing reflected back down the line.

If there's a mismatch, some power bounces back. The forward and reflected waves combine to form standing waves along the line. The manual says standing waves cause losses as unwanted radiation, heat losses in transmission lines, and arcing in waveguides.

The standing wave ratio, S W R, measures this. One to one is a perfect match.

DEV: Like water in a pipe. If the pipe suddenly narrows, some water splashes back.

ASHA: Nice analogy. High S W R means power lost as heat, possible damage to your transmitter, and the feed line itself radiating, which can cause interference.

So you put an S W R bridge, or S W R meter, in the line, and adjust the antenna or the antenna tuning unit, the A T U, for minimum reflected power. That's the lowest S W R. That's a direct exam question.

---

ASHA: Last concept. What if you don't have room for a full-size antenna?

You can make a short antenna behave as if it were longer. Add a loading coil, an inductor, in series. Or add capacitive top loading, a "hat" of wires or a disc at the top. Both make the antenna electrically longer, so it resonates at a lower frequency.

And a series capacitor does the opposite. It makes the antenna electrically shorter.

DEV: Coil or top hat makes it longer. Series capacitor makes it shorter.

ASHA: That's it. The manual's exercises ask which makes an antenna electrically longer. Capacitive top loading.

---

ASHA: Two more items from the manual's exercises that often confuse people.

Which statement is false? A counterpoise must be a good insulator. That's false. A counterpoise is a set of wires laid out above the ground, acting as an artificial ground for a vertical antenna. It must be a conductor, insulated from the earth. It's not itself an insulator.

And, for very high frequencies, the earth acts as a dielectric, rather than a conductor.

ASHA: And at the end of this chapter, the manual also lists the old kinds of radio signals. A zero, continuous unmodulated waves. A one, the carrier keyed on and off in Morse code. A two, an audio tone that amplitude modulates the carrier, keyed in Morse. And A three, telephony, voice. We'll cover the modern emission names in episode eighteen.

---

ASHA: Worked examples from the study notes.

Example one. A forty-metre dipole for seven point one megahertz. The theoretical half wave is three hundred divided by seven point one divided by two, about twenty-one point one metres. The practical length is one hundred and forty-three divided by seven point one, about twenty point one metres in total. That's about ten metres each side.

DEV: And the manual's model question asks how long a half-wave antenna resonant on seven thousand one hundred kilohertz is. Twenty, forty, eighty or a hundred and sixty metres.

ASHA: And the answer is twenty metres. The band is called forty metres, but the half-wave antenna is twenty metres. Don't confuse them.

Example two. A two-metre quarter-wave for a hundred and forty-five megahertz. The wavelength is three hundred divided by a hundred and forty-five, about two point zero seven metres. A quarter of that is about fifty-two centimetres.

Example three. A dipole at three hundred megahertz. The wavelength is one metre, so the half-wave dipole is half a metre.

Example four. A beam with six dee bee of gain, fed with a hundred watts. In its best direction, it gives the same signal as a dipole fed with four hundred watts.

DEV: Because six dee bee is four times.

ASHA: Correct.

---

ASHA: Some fun facts.

The Yagi-Uda antenna was invented in Japan in nineteen twenty-six, by Shintaro Uda and Hidetsugu Yagi. Uda did most of the work, but Yagi wrote it up in English, so the West called it the Yagi.

In eighteen ninety-five, Jagadish Chandra Bose demonstrated millimetre-wave radio in Kolkata, and he used horn antennas. Decades before microwaves became practical. His designs are still admired by microwave engineers.

And hams are very creative. Over the years, hams have loaded up bedsprings, rain gutters, window grilles, and wires lifted by kites, as antennas when nothing else was available.

DEV: A kite antenna. I love that.

---

ASHA: Exam traps quick-fire.

Half-wave dipole impedance?

DEV: About seventy-two ohms.

ASHA: Folded dipole?

DEV: About two eighty-eight to three hundred ohms.

ASHA: Where's the current maximum on a dipole?

DEV: The centre. Voltage is maximum at the ends.

ASHA: Polarisation is defined by?

DEV: The electric field.

ASHA: The director in a Yagi is?

DEV: Shorter than the driven element. The reflector is longer.

ASHA: Antenna for radar?

DEV: Parabolic dish. And a Yagi for T V, a helical for circular polarisation.

ASHA: Decreasing Q does what to bandwidth?

DEV: Increases it.

ASHA: Forward power divided by backward power?

DEV: Front-to-back ratio.

ASHA: Perfect.

---

ASHA: Quiz time. Eight questions. I'll pause after each.

Question one. What is antenna reciprocity?

[PAUSE 4]

DEV: The same antenna works equally well for transmitting and receiving.

ASHA: Question two. Roughly how long is a practical half-wave dipole for fourteen point two megahertz?

[PAUSE 6]

DEV: One forty-three divided by fourteen point two, about ten point one metres.

ASHA: Question three. Why is a dipole usually fed at the centre?

[PAUSE 4]

DEV: It's the maximum current, minimum voltage point, and it's easier to make low voltage feed lines. And at resonance the impedance there is purely resistive.

ASHA: Question four. What is the beamwidth of an antenna?

[PAUSE 4]

DEV: The angle between the two half-power, or three dee bee down, points of the main lobe.

ASHA: Question five. For an inverted V, what should the apex angle be?

[PAUSE 4]

DEV: Close to ninety degrees. Less causes too much cancellation.

ASHA: Question six. What does S W R measure, and what is perfect?

[PAUSE 4]

DEV: How much power is reflected because of a mismatch. One to one is perfect.

ASHA: Question seven. Name two effects of standing waves on a feed line.

[PAUSE 4]

DEV: Heat losses in the line, unwanted radiation, and arcing in waveguides.

ASHA: Question eight. What does adding a loading coil to a short antenna do?

[PAUSE 4]

DEV: Makes it electrically longer, so it resonates at a lower frequency.

ASHA: All correct!

---

DEV: Any fun antenna news?

ASHA: A lovely one. Remember Shubhanshu Shukla's ham radio contact from the International Space Station in July twenty twenty-five? That contact used the antennas the A R I S S programme mounted on the outside of the station. They're simple antennas, for two metres and seventy centimetres. And school students in India talked to him through them.

And many hams who want to talk to the I S S or to amateur satellites use a small handheld Yagi, held in one hand, pointed at the satellite as it crosses the sky. You'll hear more about that in episode fifteen.

DEV: A Yagi in one hand and a radio in the other. That sounds fun.

---

ASHA: Recap. An antenna converts R F current into radio waves and back. Reciprocity means it works equally for transmitting and receiving. It radiates because fast-changing fields break away from the wire as an electromagnetic wave.

Wavelength in metres is three hundred over megahertz. Practical half-wave dipole length is one forty-three over megahertz.

The half-wave dipole: the zero dee bee reference, about seventy-two ohms at the centre, current maximum at the centre, voltage maximum at the ends, sinusoidal current distribution, figure-of-eight pattern. Thicker elements, lower Q, wider bandwidth.

Terms: polar diagram, directivity, gain, where three dee bee is twice, six is four times and ten is ten times. Beamwidth between the half-power points. Bandwidth. Front-to-back ratio. Polarisation, defined by the E field.

Inverted V: one support, fifty-two ohm coax, apex angle about ninety degrees, tune with an S W R bridge an inch at a time. Yagi: driven element, longer reflector behind, shorter directors in front, low feed impedance, used for T V. Folded dipole: two eighty-eight ohms, matches three hundred ohm twin-lead. Rhombic: a big diamond, very efficient and broadband. Helical for circular polarisation, dish for radar.

Match the line to the antenna. Mismatch causes standing waves and high S W R. Adjust for minimum reflected power. Loading coil or top loading makes it electrically longer, a series capacitor makes it shorter.

DEV: Next time?

ASHA: Episode fourteen, a General Grade episode: principles of communication, and how fax and television work.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
