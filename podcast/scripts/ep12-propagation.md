---
title: "Episode 12: Propagation"
parent: Podcast
nav_order: 12
---

# Ham Radio Study Hour, Episode 12: Propagation

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 77 to 78 (radio wave propagation, ionosphere layers, selective fading, diversity reception, ground wave, sky wave, skip zone) and pages 103 to 104 (troposphere, critical frequency), plus the study notes for Module 12.
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Last time we built a transmitter. Carrier, modulation, power amplifier, antenna. So the signal has left the antenna. Where does it go?

ASHA: That's today's topic. Propagation. How a radio wave travels from your antenna to someone else's. Sometimes it's the next street, sometimes it's the other side of the planet, using nothing but your antenna and a few watts.

DEV: That's the part that always sounded like magic to me.

ASHA: It's physics, but it feels like magic. And it's a favourite exam topic. Today we'll cover the three routes a wave can take, the bands of the radio spectrum, the ionosphere and its layers, critical frequency and M U F, skip zone, fading, diversity reception, and the troposphere.

---

ASHA: Let's start with a picture. Imagine you're standing in a large hall and you want to send a message to a friend.

You can shout straight at them, if they're in view. That's like the space wave, or line of sight.

You can roll a ball along the floor, and it follows the floor, even around a gentle corner. That's like the ground wave hugging the earth.

Or you can bounce the ball off the ceiling, and it comes down far away, at the other end of the hall. That's the sky wave, bouncing off the ionosphere.

DEV: Floor, straight line, or ceiling.

ASHA: Exactly. Ground wave, space wave, sky wave. Which one your signal uses depends mostly on its frequency.

---

DEV: Before the routes, remind me of the spectrum names. I always mix them up.

ASHA: The radio spectrum is divided into bands, each ten times the one below it. Let me go up the ladder.

V L F, very low frequency, three to thirty kilohertz. Wavelengths are huge, ten to a hundred kilometres. These are called myriametric waves.

L F, low frequency, thirty to three hundred kilohertz. Kilometric waves.

M F, medium frequency, three hundred kilohertz to three megahertz. Hectometric waves. This is where A M broadcast radio lives, and the hundred-and-sixty metre ham band.

H F, high frequency, three to thirty megahertz. Decametric waves, ten to a hundred metres. This is the home of long-distance ham radio. Eighty metres, forty metres, twenty metres, fifteen, ten.

V H F, very high frequency, thirty to three hundred megahertz. Metric waves. F M radio and the two-metre ham band.

U H F, ultra high frequency, three hundred megahertz to three gigahertz. Decimetric waves. Mobile phones, Wi-Fi, the seventy-centimetre ham band.

S H F, super high frequency, three to thirty gigahertz. Centimetric waves. Satellite dishes and radar.

And E H F, extremely high frequency, thirty to three hundred gigahertz. Millimetric waves.

DEV: So the trick is: each band is ten times higher, and the metric name tells you the wavelength.

ASHA: Yes. Decametric means wavelengths in tens of metres, so that's H F. Metric is metres, V H F. Decimetric is tenths of a metre, U H F. Remember that H F is three to thirty megahertz, and that the wavelength in metres equals three hundred divided by the frequency in megahertz. You'll use that again and again.

---

ASHA: Now the first route. The ground wave.

The manual says the ground wave's electromagnetic field travels parallel to the surface of the earth. And here's an exam point: the ground wave actually has three distinct components.

DEV: Three? I thought it was just one wave hugging the ground.

ASHA: That's the surface wave, and it's one of the three. The three are:

One. The direct wave, or line of sight wave. It travels in a straight line from the transmitting antenna to the receiving antenna.

Two. The reflected wave. It bounces off the ground between the two antennas and reaches the receiver.

Three. The surface wave. This one really does follow the curve of the earth, gliding along the surface.

Each of the three contributes to the ground wave signal.

DEV: And which frequencies use the surface wave?

ASHA: The low ones. V L F, L F and M F. The ground absorbs a bit of the wave as it travels, and the higher the frequency, the faster it dies out. At low frequencies, the surface wave can go hundreds or even thousands of kilometres. That's why medium wave A M stations are heard reliably across a whole region during the day. It also travels better over sea water than over dry sand, because sea water conducts well.

DEV: So the navy uses V L F to talk to submarines?

ASHA: Great example. V L F can even penetrate a little into sea water. That's exactly why navies use it for submarines. India's navy has a V L F station at Tirunelveli in Tamil Nadu, I N S Kattabomman, for exactly that purpose.

---

ASHA: The second route. The space wave, or line of sight.

At V H F and above, the ionosphere usually doesn't send the waves back. They pass straight through it into space. And the surface wave dies very quickly. So what's left is the direct path, in a straight line, from antenna to antenna.

DEV: So how far can a V H F signal go?

ASHA: As far as the antennas can "see" each other, plus a little. The earth is curved, so the horizon limits you. That's why the height of the antenna matters so much.

There's a handy formula from the study notes. The distance to the radio horizon, in kilometres, is roughly four point one two times the square root of the antenna height in metres.

DEV: Let me try one. An antenna on a building, sixteen metres high.

ASHA: The square root of sixteen is four. Four times four point one two is about sixteen and a half kilometres. That's the radio horizon for that one antenna. If the other station also has a raised antenna, you add their horizon too.

DEV: And the radio horizon is a bit further than the visible horizon?

ASHA: About a third further, yes. The atmosphere bends radio waves slightly downward, so they follow the earth's curve a little. This is why hams put V H F antennas on rooftops and hilltops, and why repeaters are placed on tall towers and mountains. Height is everything at V H F.

---

ASHA: The third route, and the star of the show. The sky wave.

The manual defines it simply. An electromagnetic wave is called a sky wave if it has been returned to the earth by the ionosphere. Sky wave propagation can use either the E layer or the F layer. And it's this form of propagation that's responsible for most long-distance communication.

DEV: So what exactly is the ionosphere?

ASHA: It's the upper part of the atmosphere. The sun's radiation, ultraviolet and X-rays, along with cosmic rays, hits the gas molecules up there with so much energy that it knocks electrons off them. The molecules split into positive ions and free electrons. That's called ionisation. And a layer full of free electrons acts like a mirror for H F radio waves.

DEV: A mirror in the sky.

ASHA: Strictly speaking, it's refraction, not a hard reflection. The wave enters the layer and bends gradually, more and more, until it turns back down to earth. Like light bending in water, but bending all the way round. In practice, hams call it reflection, and so does the manual.

---

ASHA: The ionosphere has four main layers. D, E, F one and F two. Let's go up from the bottom.

The D layer. The lowest, at an average height of about seventy kilometres. It disappears at night. It's the least important layer for H F propagation. It reflects some V L F and L F waves, but it absorbs M F and H F waves to a certain extent.

DEV: So the D layer is the villain. It eats signals.

ASHA: In the daytime, yes. That's why the medium wave A M band is mostly local during the day. The D layer swallows the sky wave. At night the D layer vanishes, and suddenly you can hear medium wave stations from hundreds of kilometres away.

DEV: I've noticed that on old radios! At night you get stations from other states.

ASHA: That's the D layer going away. Now, the E layer. Next in height, at about a hundred kilometres. Like the D layer, it disappears at night. The manual gives two reasons. First, the ions recombine into neutral molecules. Second, the sun is gone, so no new radiation arrives to ionise them again. The main effect of the E layer is to reflect some H F waves in the daytime.

DEV: Then F one.

ASHA: The F one layer exists at about a hundred and eighty kilometres in the daytime. At night it combines with the F two layer. Some H F waves are reflected from it, but most pass through and get reflected higher up, by F two. The manual says the main effect of F one is to provide more absorption for H F waves.

And finally, the F two layer. The most important reflecting layer for H F radio. In the daytime it's at two hundred and fifty to four hundred kilometres. At night, F one and F two merge into a single F layer at about three hundred kilometres.

---

DEV: Wait. The D and E layers disappear at night because the sun has gone. Why doesn't the F layer disappear too?

ASHA: That's a classic exam question. The manual gives three reasons why the F layer survives at night.

One. It's the topmost layer, and the most highly ionised. So there's a good chance some ionisation remains through the night.

Two. The air up there is very thin. There are very few molecules, but most of them are ionised. With so few particles, ions and electrons rarely bump into each other to recombine. So the ionisation doesn't disappear as soon as the sun sets.

Three. F one and F two combine into one F layer at night, which gives better H F reception at night.

DEV: Like a crowded room versus an empty stadium. In a crowded room, people bump into each other all the time. In a huge empty stadium, two people could wander around for hours without meeting.

ASHA: That's a lovely analogy. The ions and electrons in the F layer are in the empty stadium. They take hours to find each other and recombine.

---

ASHA: Now, critical frequency. Send a wave straight up, vertically. At low frequencies the layer bends it back down. As you raise the frequency, the wave penetrates deeper and deeper, and at some point it goes straight through and escapes into space. The highest frequency that's still returned to earth when sent straight up is the critical frequency.

DEV: Why is there a limit at all?

ASHA: The manual calls it electron limitation. There simply aren't enough free electrons in the layer to bend back waves of higher frequency. A higher-frequency wave needs a denser crowd of electrons to turn it around.

The manual also says the critical frequency changes with the time of day, with atmospheric conditions, and with the angle of fire of the radio wave from the antenna.

DEV: And M U F?

ASHA: The Maximum Usable Frequency. It's the highest frequency that will be returned to earth between two particular places, at a particular time. If you don't send the wave straight up, but at a low angle, it hits the layer at a glancing angle and is much easier to bend back. So the M U F is always higher than the critical frequency. For a long, low-angle path it can be three or more times higher.

DEV: Like skipping a flat stone on a lake. Throw it straight down, it sinks. Throw it at a shallow angle, it bounces.

ASHA: Perfect. And the practical rule: operate just below the M U F. That's where signals are strongest, because absorption is lowest near the M U F. Go above it, and your signal just goes off into space.

---

ASHA: This explains day versus night bands. In the daytime, the sun makes the layers dense and the M U F is high. The higher bands, twenty metres, fifteen metres, ten metres, open up for long distance.

At night, ionisation falls, the M U F drops, and the higher bands close. The lower bands, eighty metres and forty metres, become the long-distance bands, especially because the D layer, which was absorbing them all day, is gone.

DEV: So a rough rule is: high bands by day, low bands by night.

ASHA: That's the rule hams live by. Forty metres is the classic example. During the day it's great for contacts within India. At night it can carry your signal to Europe, Africa or America.

---

ASHA: Next, skip zone. When your signal goes up and comes back down from the ionosphere, it lands a long way away. But what about the places in between?

DEV: Near the transmitter, the ground wave reaches them.

ASHA: Right, but the ground wave at H F dies out within a few tens of kilometres. And the sky wave comes down much further away. So between the end of the ground wave and the place where the sky wave first comes down, there's a gap where nothing is heard. That dead area is the skip zone.

The manual defines skip as the tendency of signals to pass over a certain geographical region. Stations inside the skip zone cannot hear you, even though stations much further away can.

DEV: And skip distance?

ASHA: The skip distance is the shortest distance from the transmitter to where the sky wave first returns to earth. The higher the frequency, the less the wave bends, so it needs a lower angle to come back, and the skip distance grows.

Now a really important exam line from the manual. At very low and medium frequencies, a skip zone is never observed. In the high frequency spectrum, a skip zone is often present. And in the upper part of the H F band, a skip zone is always observed.

DEV: Never at V L F and M F, often at H F, always at upper H F.

ASHA: Memorise that line. Never, often, always.

DEV: So it's like a cricket ball hit for a six. It flies over the fielders near the boundary and lands in the crowd. The fielders in between never get a touch.

ASHA: Exactly. The fielders are in the skip zone.

---

ASHA: Next, fading. If you've listened to short wave radio, you've heard the signal swell up and fade away, again and again.

It happens because the signal often arrives by more than one path. Some via the ground wave and some via the sky wave, or by two different sky wave paths. These paths change length constantly as the ionosphere moves. Sometimes the waves arrive in step and add up. Sometimes they arrive out of step and cancel. So the signal goes up and down.

DEV: And selective fading?

ASHA: The manual defines selective fading as the effect where different frequencies within the sidebands of a modulated wave are affected differently, which distorts the modulated wave. So it's not just the volume going up and down. Some parts of the signal fade while others don't, and speech or music sounds garbled. It's particularly bad for A M, because if the carrier fades while the sidebands don't, the receiver produces terrible distortion.

DEV: How do we fight fading?

ASHA: The manual says automatic volume control, A V C, helps. It turns up the gain when the signal weakens. But A V C is not a complete solution. The real fix is diversity reception, and the manual names two types.

One. Space diversity. You use two or more receiving antennas, spaced several wavelengths apart. It's unlikely that the signal fades at both places at the same moment, so you take whichever is stronger.

Two. Frequency diversity. The same message is sent on two or more different frequencies. Since fading affects different frequencies at different times, at least one usually gets through.

DEV: Like having two phones on different networks. If one drops, the other is still up.

ASHA: Exactly.

---

ASHA: Last topic. The troposphere. This is the lowest layer of the atmosphere, where we live and where the weather happens.

The manual says the word comes from the Greek "tropo", meaning turbulence or mixing. Almost all weather happens here. Fog, clouds, dew, frost, hail, storms, thunder, lightning. It contains nearly all the water vapour and most of the dust, and it's subject to intense mixing, both horizontal and vertical.

DEV: How high does it go?

ASHA: The manual actually gives two sets of figures in different places. One passage says about sixteen kilometres over the equator and six kilometres over the poles. Another says about eighteen kilometres at the equator, declining to eight kilometres at the poles. The key idea for the exam is that it's highest at the equator and lowest at the poles. It also changes with the season. It's higher in summer and lower in winter.

The top of the troposphere is called the tropopause. That's where the temperature stops falling. The temperature there can be as low as minus fifty-eight degrees Celsius.

DEV: And the temperature falls as you go up?

ASHA: Yes, at an average rate of six point five degrees Celsius per kilometre. That's called the normal lapse rate. The manual also says it as one degree per hundred and sixty-seven metres, which works out to the same thing.

DEV: That's why hill stations are cooler. Ooty is about two kilometres up, so it's about thirteen degrees cooler than the plains below.

ASHA: Exactly that.

DEV: But what does the weather layer have to do with radio?

ASHA: It matters for V H F and U H F. Sometimes a layer of warm air sits on top of cooler air. That's called a temperature inversion. It bends V H F and U H F waves back down, and they can travel along a kind of channel between the layers, far beyond the normal horizon. That's called tropospheric ducting. A two-metre signal that normally travels fifty kilometres can suddenly travel five hundred or more.

DEV: So V H F is line of sight, except when the weather gives it a boost.

ASHA: Exactly. Hams call it a "tropo opening". Along India's coasts, especially over the Arabian Sea and the Bay of Bengal, ducting can carry V H F signals a surprisingly long way.

---

ASHA: Let's do a couple of worked examples from the study notes.

Example one. What's the wavelength of a seven megahertz signal, and which band is it?

DEV: Three hundred divided by seven, about forty-three metres. So it's the forty-metre band, in the H F range.

ASHA: Correct. Example two. An antenna is mounted twenty-five metres high. What's the approximate radio horizon?

DEV: Square root of twenty-five is five. Five times four point one two is about twenty point six kilometres.

ASHA: Right. Example three. A station on fourteen megahertz can be heard in Europe but not by a ham friend two hundred kilometres away. Why?

DEV: The friend is in the skip zone. The ground wave doesn't reach that far at fourteen megahertz, and the sky wave comes down further away.

ASHA: Exactly right.

---

ASHA: Some fun facts.

In nineteen-oh-one, Guglielmo Marconi received the letter S in Morse, three dots, across the Atlantic Ocean, from Cornwall in England to Newfoundland in Canada. Scientists at the time said it was impossible, because radio waves travel in straight lines and the earth is curved. Nobody knew about the ionosphere then. It was the sky wave that made it work.

DEV: Marconi got lucky with physics he didn't know about.

ASHA: And here's another. In the early days, governments gave hams the short wavelengths, below two hundred metres, because they thought those were useless. Then, in the nineteen-twenties, hams discovered that short waves could travel around the world with tiny power. That's how H F became the long-distance band it is today. Hams made one of the biggest discoveries in radio history.

DEV: That's amazing. And what about the six-metre band? I've heard people call it the magic band.

ASHA: It sits at fifty megahertz, right at the edge between H F and V H F. Most of the time it behaves like V H F, local only. But now and then, especially near the peak of the solar cycle, or during sporadic E events, it suddenly opens up across continents. Nobody can predict it precisely, so it feels like magic.

---

ASHA: Exam traps quick-fire. Ready?

DEV: Go.

ASHA: Which is the lowest layer of the ionosphere?

DEV: The D layer, at about seventy kilometres.

ASHA: Which layer is most important for H F long-distance communication?

DEV: The F two layer.

ASHA: Which layers disappear at night?

DEV: D and E. F one and F two merge into one F layer.

ASHA: The ground wave has how many components?

DEV: Three. Direct, reflected and surface wave.

ASHA: Is the M U F higher or lower than the critical frequency?

DEV: Higher.

ASHA: Is a skip zone seen at medium frequencies?

DEV: Never. Often at H F, always at upper H F.

ASHA: What's the normal lapse rate?

DEV: Six point five degrees Celsius per kilometre.

ASHA: Excellent.

---

ASHA: Quiz time. Eight questions. I'll pause after each so you can answer first.

Question one. What is a sky wave?

[PAUSE 4]

DEV: A wave that has been returned to earth by the ionosphere.

ASHA: Question two. At what height is the D layer, and what does it do to H F waves?

[PAUSE 4]

DEV: About seventy kilometres. It absorbs M F and H F waves to some extent, and it disappears at night.

ASHA: Question three. Give two reasons why the F layer persists at night.

[PAUSE 5]

DEV: It's the topmost and most highly ionised layer. And the air is thin, so ions and electrons rarely recombine. Also, F one and F two combine into a single F layer.

ASHA: Question four. What is the critical frequency, and why does it exist?

[PAUSE 5]

DEV: The highest frequency returned to earth when the wave is sent vertically. It exists because of electron limitation, not enough free electrons to reflect higher frequencies.

ASHA: Question five. What is a skip zone?

[PAUSE 4]

DEV: The dead area between the end of the ground wave and the place where the sky wave first returns to earth. Signals pass over it.

ASHA: Question six. What is selective fading?

[PAUSE 4]

DEV: When different frequencies in the sidebands of a modulated wave fade differently, distorting the signal.

ASHA: Question seven. Name the two types of diversity reception.

[PAUSE 4]

DEV: Space diversity and frequency diversity.

ASHA: Question eight. What does the word "tropo" mean, and what is the upper limit of the troposphere called?

[PAUSE 4]

DEV: Turbulence or mixing. The upper limit is the tropopause.

ASHA: All correct!

---

DEV: Any fun news about propagation?

ASHA: The big story is the sun. The sun goes through an eleven-year cycle of sunspots. More sunspots mean more ultraviolet radiation, a denser ionosphere, a higher M U F, and better long-distance conditions on the higher H F bands. We're in Solar Cycle twenty-five, and NASA and NOAA announced in October twenty twenty-four that the sun had reached its solar maximum. The ten-metre and six-metre bands have had some fantastic openings these past couple of years.

DEV: And now?

ASHA: Now the cycle is slowly declining. The higher bands will gradually open less often over the next few years, and the lower bands, forty and eighty metres, will become more important. So if you get your licence soon, you'll still catch some of the good conditions.

And one more fun story. In May twenty twenty-four, a huge solar storm hit the earth. It was so strong that the Indian Astronomical Observatory at Hanle, in Ladakh, photographed the northern lights, the aurora, from India! Those same storms can blank out H F radio for hours. The sun gives, and the sun takes away.

DEV: Northern lights in Ladakh. That's incredible.

---

ASHA: Recap. Radio waves travel by three routes. Ground wave, which has direct, reflected and surface components, and is best at low frequencies. Space wave, or line of sight, used at V H F and above, limited by the horizon, roughly four point one two times the square root of the antenna height. And sky wave, returned to earth by the ionosphere, which gives most long-distance communication.

The ionosphere layers: D at seventy kilometres, absorbs, vanishes at night. E at a hundred kilometres, vanishes at night. F one at a hundred and eighty kilometres, merges with F two at night. F two at two hundred and fifty to four hundred kilometres, the most important layer for H F.

Critical frequency: the highest frequency returned when sent vertically, limited by electrons. M U F: the highest usable frequency between two points, always higher than the critical frequency. High bands by day, low bands by night.

Skip zone: never at V L F and M F, often at H F, always at upper H F. Fading and selective fading, fought with A V C and diversity reception, space and frequency. And the troposphere: the weather layer, lapse rate six point five degrees per kilometre, topped by the tropopause, with ducting giving V H F a long-distance boost.

DEV: Next time?

ASHA: Episode thirteen: antennas, or aerials as the manual calls them. The dipole, the ground plane, the Yagi, feeders, standing wave ratio, and how to make your signal go where you want it.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
