---
title: "Episode 15: Satellites and space communication"
parent: Podcast
nav_order: 15
---

# Ham Radio Study Hour, Episode 15: Satellites and space communication (General Grade)

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 107 to 114 (space communications: orbits, structure of a satellite, bandwidth, amateur satellites, Kepler's laws, orbit terms, satellite subsystems, TT&C, transponders, Doppler effect, uplink and downlink, uses of satellites), plus the study notes for Module 15.
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Last time, pictures by radio. Fax, T V, and slow-scan T V. And you promised space today!

ASHA: I did. Today is another General Grade episode: space communications. How satellites work, the types of orbit, Kepler's laws, the words used to describe an orbit, what's inside a satellite, the transponder, Doppler shift, amateur satellites, and all the ways satellites are used.

DEV: And hams really have their own satellites?

ASHA: They do. And with a handheld radio and a small antenna held in your hand, you can talk through one. We'll get there.

---

ASHA: Let's start with a picture. Remember from propagation that V H F and U H F travel in straight lines, so their range depends on height. A repeater on a hilltop can cover a whole district.

Now imagine a repeater on a tower hundreds, or even thousands, of kilometres tall. It would cover a whole continent. That's a satellite.

DEV: A repeater on an impossibly tall tower.

ASHA: Exactly. The manual says that when it's used for communication, a satellite acts as a repeater. A ground station transmits up to the satellite on one frequency. That's the uplink. The satellite receives it and retransmits it on another frequency. That's the downlink.

DEV: Why different frequencies?

ASHA: Same reason as a ground repeater. The satellite's transmitter and receiver are working at the same time, very close to each other. If they used the same frequency, the strong transmitter would deafen its own receiver.

---

ASHA: The manual's definition. A communications satellite, sometimes called a COMSAT, is an artificial satellite placed in space for telecommunications. Modern ones use a variety of orbits: geostationary, Molniya and other elliptical orbits, and low earth orbits, both polar and non-polar.

Let's take the three main orbit types.

First, geostationary, or GEO. The manual says a geostationary satellite revolves around the earth at the same angular speed as the earth itself, three hundred and sixty degrees every twenty-four hours, in an orbit over the equator. So to someone on the ground, it appears fixed in one position, over the equator. It's about thirty-five thousand eight hundred kilometres up.

DEV: Like two runners on a circular track running side by side at the same pace. To each other, they seem to stand still.

ASHA: Perfect analogy. And that's why your D T H T V dish at home never has to move. It points at one geostationary satellite, which never seems to move.

Second, low earth orbit, or LEO. The manual says it's typically a circular orbit about four hundred kilometres up, with a period of about ninety minutes. That's how long it takes to go once around the earth.

DEV: Ninety minutes for a whole lap around the planet?

ASHA: Yes. The International Space Station does exactly that, about sixteen times a day. Because it's so low, a LEO satellite is only visible from within about a thousand kilometres of the sub-satellite point. That's the point on earth directly beneath the satellite. And it crosses the sky quickly, in about ten to fifteen minutes.

So the manual says, for uninterrupted service, you need many LEO satellites working together. A group of satellites working together is called a satellite constellation.

On the plus side, LEO satellites are cheaper to launch than geostationary ones, and being close to the ground, they don't need such strong signals.

Third, elliptical orbits, like the Molniya orbit. Very low at one end and very high at the other, with a period of about twelve hours. It spends a long time high up over the far northern regions, like Russia, where geostationary satellites can't be seen well.

---

DEV: Why does a low satellite go so fast and a high one so slowly?

ASHA: That brings us to Kepler's laws. The manual says artificial satellites obey the same laws as planets going round the sun. Johannes Kepler worked them out in the early sixteen-hundreds.

Kepler's first law. The path of the satellite around the earth is an ellipse, with the earth at one focus. A circle is just a special kind of ellipse.

Kepler's second law. A line from the earth to the satellite sweeps out equal areas in equal times. That means the satellite moves faster when it's close to earth, and slower when it's far away.

DEV: Like a figure skater. Pull your arms in, you spin faster.

ASHA: That's the classic analogy.

Kepler's third law. The square of the orbital period is proportional to the cube of the mean distance between the two bodies. In plain words, higher orbits take much, much longer.

DEV: Ellipse. Equal areas in equal times. Period squared goes with distance cubed.

ASHA: That's it.

---

ASHA: Now the vocabulary of orbits. The exam loves these definitions.

Apogee. The point farthest from earth.

Perigee. The point of closest approach to earth.

Memory trick: Apogee, A for Away. Perigee, P for Proximity.

Line of apsides. The line joining the apogee and perigee, through the centre of the earth.

Ascending node. The point where the orbit crosses the equator going from south to north.

Descending node. Where it crosses going from north to south.

Line of nodes. The line joining the two nodes through the centre of the earth.

Inclination. The angle between the orbit and the earth's equator.

Prograde orbit. The satellite moves in the same direction as the earth's rotation.

Retrograde orbit. The satellite moves in the opposite direction to the earth's rotation.

DEV: Wait, I think the manual says "same direction" for retrograde as well.

ASHA: Good catch. That's a misprint in the manual. Retrograde means opposite. Retro, as in going backwards. Prograde is the same direction, retrograde is opposite.

Then a few more. Argument of perigee. The angle from the ascending node to the perigee, measured in the orbital plane at the earth's centre, in the direction of the satellite's motion.

Mean anomaly. An average value of the satellite's angular position, measured from the perigee.

True anomaly. The actual angle from the perigee to the satellite's position, measured at the earth's centre. It gives the true position of the satellite in its orbit at any moment.

And sub-satellite point, which we already met. The point on earth directly beneath the satellite.

---

ASHA: Now, what's a satellite made of? The manual describes the subsystems.

DEV: Let me guess. Solar panels.

ASHA: Yes. Power supply first. The main electrical power comes from solar cells. One cell produces very little, so arrays of cells are connected in series and parallel.

There are two styles. Spinning satellites use cylindrical solar arrays, wrapped around the body. The spin acts like a gyroscope and keeps the satellite stable. But only part of the cylinder is in sunlight at any moment.

The other style is the flat rectangular panel, which the manual calls a solar sail. It's folded up for launch and opened once in orbit. And it turns to face the sun. Since all its cells are in sunlight, it gives more power than a cylindrical array with the same number of cells.

And to keep working during an eclipse, when the earth blocks the sun, satellites carry storage batteries.

DEV: Solar cells plus batteries for eclipses.

ASHA: Exactly. Next, attitude control. Attitude means the satellite's orientation, which way it's pointing.

DEV: The manual writes "altitude".

ASHA: Another misprint. It means attitude, the direction it faces. Not altitude, its height. Attitude control makes sure the antennas point in the right direction, and that earth-watching instruments cover the right regions. Disturbance forces can upset it. The manual names the gravity of the earth and moon, solar radiation, and meteorite impacts.

Next, station keeping. Even a geostationary satellite slowly drifts, mainly because of the pull of the sun and the moon. To correct this, small jets, little thrusters, are fired at the right times to push it back into position.

DEV: Like a boat on a river that needs small paddle strokes now and then to stay in place.

ASHA: Lovely. Next, thermal control. A satellite bakes in the sun on one side, while the other side faces the freezing cold of space. The equipment also makes its own heat. The electronics need a steady temperature. So satellites use thermal blankets and shields for insulation, radiation mirrors to let heat escape into space, and heaters that switch on to make up the heat when the transponders are switched off.

---

ASHA: Next, T T and C. Telemetry, tracking and command.

Telemetry means measurement at a distance. The satellite measures things, turns them into signals, encodes them and sends them down to an earth station. Things like temperatures, power supply voltages, fuel pressure, readings from sun and earth sensors, the magnetic field, and how often meteorites hit.

DEV: Like a fitness band that sends your heart rate to your phone.

ASHA: Exactly. Tracking. The satellite transmits beacon signals, which are received at the earth stations so they know exactly where it is. This is especially important during launch and while it drifts into position. And the satellite's range, its distance, can be measured from the propagation delay of special ranging signals.

Command. The command system receives instructions from the ground, decodes them and passes them on to the other systems.

---

ASHA: Now the heart of a communications satellite. The transponder.

The manual says the circuit in the satellite that acts as receiver, frequency changer and transmitter is called a transponder. It's basically three parts. A low noise amplifier. A frequency changer, made of a mixer and a local oscillator. And a high power amplifier.

There's a filter at the input, so that out-of-band signals, including the satellite's own transmitter output, don't overload the amplifier. And a filter at the output to reduce spurious signals.

DEV: Mixer and local oscillator. That sounds like the superhet receiver from episode ten.

ASHA: Exactly. The manual says the frequency change happens in the same way as in a superheterodyne receiver. So the satellite receives in one band of frequencies and transmits in another.

And because the receiver and transmitter work at the same time, so close together, care is needed so the transmitter doesn't interfere with the receiver. Either through spurious signals, or by desensitising the receiver with its strong signal. The filters take care of that.

DEV: And the manual says a transponder is a channel, not a box?

ASHA: Yes. The manual says it's a series of connected units forming a single communication channel between the receiving and transmitting antennas. Some units may be shared between transponders, so think of it as a channel of equipment. And here's an exam point. The bandwidth a satellite offers depends on the number of transponders. More transponders, more bandwidth.

Then the antennas. The satellite's antennas receive the uplink and transmit the downlink. They range from simple dipoles, where all-round coverage is needed, to highly directional dishes for telecom and T V.

---

ASHA: Now, Doppler shift. You've heard an ambulance race past?

DEV: Yes. The siren sounds higher as it comes towards you, and then drops lower as it goes away.

ASHA: That's the Doppler effect. Radio does the same. The manual defines Doppler shift in satellite communications as the change in frequency of the signal caused by the relative speed of the satellite and the earth terminal.

A fast LEO satellite's downlink appears a few kilohertz higher as it approaches, and a few kilohertz lower as it moves away. So satellite operators retune their radios during a pass to follow it.

And the manual gives two interesting uses. If you know the satellite's orbit, Doppler shift can tell you the position of the earth terminal. And if you know the earth terminal's position, Doppler shift can help work out the satellite's orbit.

DEV: So Doppler is both a nuisance and a tool.

ASHA: Exactly.

---

DEV: You mentioned delay with geostationary satellites. How long is it?

ASHA: Radio travels at three hundred thousand kilometres per second. Up to a geostationary satellite and back down is about seventy-two thousand kilometres. So that's about a quarter of a second.

DEV: That's why old international phone calls had that awkward pause!

ASHA: Exactly. You'd say something, and the other person would start talking at the same time. The manual mentions this delay as a problem for telephone calls.

---

ASHA: Now the part you've been waiting for. Amateur satellites.

The manual says amateur radio operators have access to satellites designed specifically for amateur radio traffic. Most work as space-borne repeaters. They're usually reached with V H F or U H F equipment and highly directional antennas, like Yagis or dishes. Because of launch costs, most are in fairly low earth orbits, and they handle a limited number of brief contacts at a time. Some also offer data store-and-forward services using A X dot twenty-five packet radio.

DEV: And what are they called?

ASHA: OSCAR. Orbiting Satellite Carrying Amateur Radio. OSCAR one was launched in nineteen sixty-one, only four years after Sputnik. And amateur satellites are open to licensed hams in all countries.

DEV: How do you actually work one?

ASHA: Many hams use a small handheld Yagi, held in one hand and pointed at the satellite as it crosses the sky in ten minutes or so. You check a tracking app for when the pass happens, you listen to the downlink, you transmit on the uplink, and you keep adjusting your frequency for Doppler. It's a bit of a juggling act, and huge fun.

---

ASHA: The manual also covers other uses of satellites.

Telecommunication links between countries and continents. Satellites were once the ideal alternative to expensive cables. But in recent years undersea fibre cables have gained huge bandwidth, and they don't have the delay of geostationary satellites.

Mobile satellite services, for ships, aircraft and remote land users. H F radio was traditionally used, but it's unreliable. The manual says satellite communication is now fitted as standard on all ships, and increasingly on aircraft. One limitation: these use geostationary satellites, so communication isn't possible near the poles, where the satellites are below the horizon.

Direct broadcast satellites, D B S, for T V. They carry many channels and cover huge areas with one system. They need high transmitted power, because people don't want big dishes on their houses. So they have very large solar arrays and big batteries. And different antennas on the same satellite can have totally different footprints, the area each one covers.

DEV: Like our D T H T V.

ASHA: Exactly. And satellite phones. The manual says they weren't as successful as expected, because ordinary mobile networks spread so fast. Some use a LEO constellation of around sixty-six satellites for true global coverage. That's Iridium. Others use geostationary satellites, which need a more directional antenna, and have more delay. But handover between satellites is less of a problem. Satellite phones work anywhere, from ships and remote places, but they're expensive, because the network costs so much to build and run.

ASHA: The manual also says signals sent to satellites usually carry many signals multiplexed together, so one transmission can carry many phone calls or T V channels. And to add more capacity, satellites can be placed a few degrees apart in the sky. Ground antennas with very high gain and very narrow beams can tell them apart.

---

ASHA: Worked examples.

Example one. Geostationary delay. Up and down is about two times thirty-six thousand, seventy-two thousand kilometres. Divide by three hundred thousand. Answer?

DEV: About zero point two four seconds. A quarter of a second.

ASHA: Example two. Where in an elliptical orbit does a satellite move fastest?

DEV: At perigee, closest to earth. Kepler's second law.

ASHA: Example three. Why can't you use a geostationary satellite near the poles?

DEV: Because geostationary satellites sit over the equator. From near the poles they're below the horizon. So you use LEO or elliptical orbits instead.

ASHA: All correct.

---

ASHA: Some fun facts.

India's I S R O launched HAMSAT in two thousand and five. Its OSCAR name is V U Sat OSCAR fifty-two. It was built with help from Indian and Dutch amateurs, and hams around the world used it.

GPS satellites orbit at about twenty thousand two hundred kilometres. Between LEO and GEO.

And the idea of geostationary communications satellites was popularised in nineteen forty-five by the science fiction writer Arthur C. Clarke. That's why the geostationary belt is sometimes called the Clarke orbit.

DEV: A science fiction writer predicted D T H T V. I love that.

---

ASHA: Exam traps quick-fire.

GEO period and position?

DEV: Twenty-four hours, over the equator, appears fixed.

ASHA: LEO height and period?

DEV: About four hundred kilometres, about ninety minutes.

ASHA: Kepler's three laws?

DEV: Ellipse. Equal areas in equal times. Period squared proportional to distance cubed.

ASHA: Apogee and perigee?

DEV: Apogee is farthest, perigee is nearest.

ASHA: Retrograde?

DEV: Opposite to the earth's rotation. The manual misprints it.

ASHA: What does a satellite's bandwidth depend on?

DEV: The number of transponders.

ASHA: What does OSCAR stand for?

DEV: Orbiting Satellite Carrying Amateur Radio.

ASHA: Great.

---

ASHA: Quiz time. Eight questions. I'll pause after each.

Question one. Why does a geostationary satellite appear to stay still?

[PAUSE 4]

DEV: It orbits over the equator once every twenty-four hours, matching the earth's rotation.

ASHA: Question two. What is the sub-satellite point?

[PAUSE 4]

DEV: The point on earth directly beneath the satellite.

ASHA: Question three. State Kepler's second law in plain words.

[PAUSE 4]

DEV: The satellite sweeps equal areas in equal times, so it speeds up near earth and slows down far away.

ASHA: Question four. What is the ascending node?

[PAUSE 4]

DEV: The point where the orbit crosses the equator going from south to north.

ASHA: Question five. What three main parts make up a transponder?

[PAUSE 5]

DEV: A low noise amplifier, a frequency changer with mixer and local oscillator, and a high power amplifier.

ASHA: Question six. Why does a satellite carry batteries as well as solar cells?

[PAUSE 4]

DEV: To keep working during an eclipse.

ASHA: Question seven. What does T T and C stand for?

[PAUSE 4]

DEV: Telemetry, tracking and command.

ASHA: Question eight. What is Doppler shift, and why does it matter to satellite operators?

[PAUSE 5]

DEV: The change in received frequency caused by the satellite's motion. Operators must retune during a pass.

ASHA: All correct!

---

DEV: Now the news. I know which story this is.

ASHA: You do! On the fourth of July twenty twenty-five, Indian astronaut Shubhanshu Shukla, on the International Space Station for the Axiom-four mission, made an amateur radio contact with students at the U R Rao Satellite Centre in Bengaluru. His call sign was V U two T N I. The contact was arranged through the A R I S S programme, using a telebridge station, K six D U E, so students could talk to him while the station was passing over another part of the world.

DEV: And that connects to today's episode. A LEO satellite, at about four hundred kilometres, ninety minutes per orbit, in view for only about ten minutes.

ASHA: Exactly. Every A R I S S contact is a race against the clock. The students have their questions ready, and they get about ten minutes before the station drops below the horizon. Everything you learnt today, LEO orbits, Doppler, uplink and downlink, was at work in that contact.

DEV: And any ham with a licence can listen to the space station.

ASHA: Yes. Its downlink is on a hundred and forty-five point eight megahertz. A simple handheld and a small Yagi are enough to hear it.

---

ASHA: Recap. A satellite is a repeater on a very tall tower. Uplink on one frequency, downlink on another.

Orbits: geostationary, about thirty-five thousand eight hundred kilometres, twenty-four hours, over the equator, appears fixed, no use near the poles, a quarter-second delay. Low earth orbit, about four hundred kilometres, ninety minutes, visible within about a thousand kilometres of the sub-satellite point, needs a constellation. And elliptical orbits like Molniya.

Kepler: ellipse, equal areas in equal times, period squared proportional to distance cubed. Apogee farthest, perigee nearest. Line of apsides, nodes, line of nodes, inclination. Prograde same direction, retrograde opposite. Argument of perigee, mean anomaly, true anomaly.

Subsystems: solar cells, cylindrical or solar sail, plus batteries for eclipses. Attitude control. Station keeping with jets. Thermal control with blankets, mirrors and heaters. T T and C. Transponders: low noise amplifier, mixer and local oscillator, high power amplifier, with filters. Bandwidth depends on the number of transponders. Doppler shift.

Amateur satellites: OSCAR, mostly low earth orbit, space repeaters on V H F and U H F, worked with Yagis or dishes, some with A X dot twenty-five data. And uses: telecom links, ships and aircraft, D T H broadcasting, and satellite phones.

DEV: Next time?

ASHA: Episode sixteen. We leave the theory behind and start Section B, the rules. Who issues licences, the categories, eligibility, what you may and may not say on air, secrecy, and the new twenty twenty-four rules.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
