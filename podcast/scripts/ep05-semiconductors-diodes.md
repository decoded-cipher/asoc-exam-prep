---
title: "Episode 5: Semiconductors and diodes"
parent: Podcast
nav_order: 5
---

# Ham Radio Study Hour, Episode 5: Semiconductors and diodes

Hosts: Asha (explains) and Dev (asks the beginner questions).
Source: NIAR Study Manual 2022, pages 38 to 42 (conductors, insulators and semiconductors, intrinsic and extrinsic material, doping, PN junction, forward and reverse bias, the diode, leakage, breakdown, junction capacitance, point contact) and General Grade pages 97 to 98 (diodes as one-way valves, forward voltage, PIV).
Lines marked [PAUSE n] are silent gaps of n seconds, so you can answer before the hosts do.

---

ASHA: Namaste, and welcome back to Ham Radio Study Hour. I'm Asha.

DEV: And I'm Dev. Asha, so far we've done resistors, capacitors, inductors and transformers. What's today?

ASHA: Today we cross into the world of semiconductors. They're the reason a full H F transceiver, which once filled a cupboard with glowing valves, now fits in a lunchbox. We'll cover what a semiconductor is, how adding tiny impurities creates N type and P type material, how joining the two makes a P N junction, and how that junction becomes a diode, a one-way valve for electricity.

DEV: One-way valve. Like the valve on a bicycle tyre?

ASHA: Exactly that. A tyre valve lets air in but not out. A diode lets current flow easily one way, and almost not at all the other way. And that one simple trick lets us turn A C into D C, pull audio out of a radio signal, and protect circuits from a battery connected backwards.

---

ASHA: Let's start with the three families of materials. Conductors, insulators and semiconductors.

The manual mentions something called band theory. Let me make it simple. Imagine electrons need to jump over a wall to become free and carry current.

In a conductor, like copper, there's effectively no wall. Plenty of electrons are already free.

In an insulator, like glass, the wall is very high. Almost no electron can get over it.

And in a semiconductor, like silicon or germanium, the wall is low. At room temperature, a few electrons pick up enough heat energy to hop over, so it conducts a little.

DEV: So heat helps a semiconductor conduct?

ASHA: Yes, and this leads to a surprising fact the exam loves. When you heat a semiconductor, its resistance goes down, because the heat frees more electrons. But when you heat a metal, its resistance goes up. Opposite behaviour.

And at absolute zero, zero kelvin, minus two hundred seventy-three degrees Celsius, a pure semiconductor has no free electrons at all. It behaves as a perfect insulator.

DEV: Semiconductor resistance falls with heat, metal resistance rises. At zero kelvin, a semiconductor is an insulator.

ASHA: Perfect.

---

DEV: Are silicon and germanium the only semiconductors?

ASHA: They're called elemental semiconductors, because every atom is the same element. Silicon is Si, germanium is Ge.

There are also compound semiconductors, made of two or more elements. The common example is gallium arsenide. These are used in L E Ds and microwave devices.

Now, inside a silicon crystal, each atom has four outer electrons. And each atom shares those four electrons with four neighbours, forming strong links called covalent bonds. Everyone holding hands with everyone else.

DEV: So if everyone's holding hands, how does current flow?

ASHA: That's where heat comes in. When heat knocks one electron loose, it becomes a free electron. But it leaves behind a gap where it used to be. That gap is called a hole.

And here's the clever bit. A neighbouring electron can hop into that hole. But then there's a new hole where that electron came from. So the hole appears to move. The manual calls the hole a second carrier, of positive charge.

DEV: A hole that moves? That sounds strange.

ASHA: Picture a row of cinema seats with one empty seat at the end. Each person shifts one seat to fill the gap. Nobody walks very far, but the empty seat seems to travel all the way along the row, in the opposite direction.

So electrons move one way, and holes move the other way, behaving like positive charges.

DEV: The empty seat travels. Got it.

ASHA: Now, in a pure semiconductor, every freed electron leaves exactly one hole. So the number of electrons equals the number of holes. The manual writes it as n equals p. This pure material is called an intrinsic semiconductor, and the electrons and holes are called intrinsic charge carriers.

---

ASHA: Pure silicon, though, conducts too poorly to be very useful. So we do something called doping. We add a tiny trace of another element. The manual says less than one atom in a million. And that changes everything. The result is called an extrinsic semiconductor.

DEV: Doping. Like in sport, but for silicon.

ASHA: Ha, yes. There are two ways to dope.

First, add an element from group five of the periodic table. These atoms have five outer electrons. Four of them bond with the silicon neighbours, and one is left over, free to move. So each impurity atom donates an extra electron. These impurities are called donors.

The group five elements to remember: phosphorus, arsenic, antimony and bismuth.

The result is N type semiconductor, N for negative, because the main carriers are electrons.

DEV: Five outer electrons, one extra, N type.

ASHA: Second, add an element from group three. These have only three outer electrons. So when one sits in the silicon crystal, one bond is missing an electron. That's a hole. These impurities accept electrons, so they're called acceptors.

The group three elements: boron, aluminium, gallium and indium.

The result is P type semiconductor, P for positive, because the main carriers are holes.

DEV: Three outer electrons, one short, P type.

ASHA: Now two more terms. In each type, the carrier that's in the majority is called the majority carrier, and the other is the minority carrier.

In N type, the majority carriers are electrons, and the minority carriers are holes.

In P type, the majority carriers are holes, and the minority carriers are electrons.

DEV: And there's a trap here, isn't there?

ASHA: A classic one. Phosphorus starts with P, so people think it makes P type. It doesn't. Phosphorus is group five, and makes N type. Boron makes P type.

And one more subtle point. Both N type and P type material are electrically neutral overall. The N and P describe which carrier does most of the work, not a net charge.

---

ASHA: Now the main event. The P N junction.

DEV: Do we just press a piece of P type against a piece of N type?

ASHA: The manual says that's useless. Two separate blocks touching each other just behave like two conductors in contact. Nothing special happens.

The magic only happens in a single crystal, made with P type at one end and N type at the other.

Near the boundary, free electrons from the N side wander, or diffuse, across the junction and fill holes on the P side. This leaves a thin zone right at the junction with no free carriers at all. It's called the depletion region, because it's been depleted, emptied, of carriers.

DEV: So what's left in that region?

ASHA: Only fixed, immobile, charged atoms. Negative ions on the P side, where electrons arrived. Positive ions on the N side, where electrons left. The manual says this depleted layer is effectively an insulator separating the two conductive regions.

And those fixed charges create a small built-in voltage across the junction, called the potential barrier, or barrier potential.

For silicon, it's about zero point six to zero point seven volts. For germanium, it's lower, about zero point two to zero point three volts.

DEV: So it's like a speed bump.

ASHA: Exactly. Current can't flow until it's pushed hard enough to get over the bump. And the manual notes the barrier forms during manufacturing, and its size depends on the material. Silicon has a higher barrier than germanium.

---

DEV: So how do we push current over the bump?

ASHA: With biasing. There are two ways to connect a battery.

Forward bias: connect the battery's positive terminal to the P side, and the negative terminal to the N side. The battery pushes electrons and holes toward the junction. The depletion region narrows. And once the voltage passes the barrier, around zero point seven volts for silicon, electrons and holes meet at the junction and recombine, and current flows freely.

DEV: Positive to P. Forward bias.

ASHA: Reverse bias: connect positive to the N side. Now the battery pulls the carriers away from the junction, toward the battery terminals. The depletion region gets wider. There's no recombination, so almost no current flows.

DEV: Almost no current?

ASHA: There's a tiny leakage current. It's carried by the few minority carriers that heat creates. For small silicon diodes, it's less than a microamp. The manual adds that much of the real leakage actually comes from surface conduction, related to how clean the semiconductor surface is. Leakage rises with temperature. And for germanium, leakage is much higher, by orders of magnitude.

DEV: So forward bias narrows the barrier, reverse bias widens it.

ASHA: Exactly that.

---

ASHA: And this P N junction, packaged up, is the diode. The manual calls it a unidirectional device. Current flows one way only.

Let's talk about the symbol. It's an arrow pointing at a bar.

The arrow side is the anode, which is the P type material.

The bar side is the cathode, the N type material. On a real diode, the cathode end is marked with a painted band.

DEV: How do I remember which is which?

ASHA: The manual's own trick. The bar is "Not pointing", so it's N type. The arrow is "Pointing", so it's P type.

Conventional current flows in the direction the arrow points, when forward biased. Electron current flows the other way, against the arrow.

---

ASHA: Let me describe the diode's behaviour as you slowly raise the forward voltage. At first, from zero volts, only a tiny current flows. As you approach zero point six volts for silicon, measurable current begins. Then, past a point called the knee, the current shoots up sharply. Push well beyond zero point seven volts without anything limiting the current, and the diode can be destroyed.

The forward voltage, V F, is a property of the material. Zero point six to zero point seven volts for silicon. About zero point two to zero point three for germanium. And a few volts for L E Ds, depending on their colour.

DEV: And how much current can diodes carry?

ASHA: A few milliamps for tiny point-contact diodes. Around a hundred milliamps for small-signal diodes. And tens or even thousands of amps for big power diodes.

The General Grade section adds a nice point. The forward voltage changes only slightly with current and temperature. It's mainly set by the chemistry of the junction.

---

DEV: What happens if I keep increasing the reverse voltage?

ASHA: The leakage stays tiny for a while. But push far enough and the junction breaks down. The current suddenly increases so much that the diode will be destroyed, unless a big resistor limits the current.

The maximum reverse voltage a diode can safely withstand is called the Peak Inverse Voltage, or P I V rating. You always pick a diode with a P I V higher than any voltage it will see. Silicon diodes typically come in ratings of fifty, a hundred, two hundred, four hundred, eight hundred volts and more.

DEV: P I V. Peak Inverse Voltage.

ASHA: And the manual mentions you can also make diodes that break down at just a few volts on purpose, for use as voltage standards. That's the Zener diode. It's designed to break down at a precise reverse voltage and survive it. It's always used reverse biased, to hold a voltage steady. We'll use it in the next episode.

---

DEV: The General Grade section had a battery and lamp example, I think.

ASHA: Yes. Imagine a battery, a diode and a lamp in a loop. With the diode forward biased, it drops only a small voltage, about zero point seven volts, and the rest of the battery voltage appears across the lamp. The lamp lights.

Reverse the battery, and the diode is reverse biased. Now the diode drops all of the battery voltage, and leaves none for the lamp. The lamp stays dark.

The manual describes diodes as "pressure operated", meaning voltage operated, devices.

DEV: Let me try a calculation. Five volt battery, forward-biased silicon diode, and a one kilohm resistor in series.

ASHA: Go on.

DEV: The diode takes about zero point seven volts. That leaves four point three volts across the resistor. Four point three divided by a thousand. Four point three milliamps.

ASHA: Perfect. And with the battery reversed?

DEV: Essentially zero current. The full five volts sits across the diode.

---

ASHA: A few more things from the manual. First, a P N junction compared with an old vacuum tube diode. Both rectify. But the semiconductor junction has a small, measurable reverse current, from those minority carriers. A vacuum tube doesn't.

Second, junction capacitance. Think about it. A P N junction is two conducting regions, P and N, separated by a very thin insulating gap, the depletion region. What does that sound like?

DEV: Two plates with a dielectric. A capacitor!

ASHA: Exactly. And because the gap is so thin, the capacitance is fairly high. That limits how high a frequency an ordinary junction diode can handle.

Third, semiconductors are more sensitive to temperature than vacuum tubes, because the number of carriers depends on temperature.

DEV: So how do you make a diode for high radio frequencies?

ASHA: Make the contact area tiny. That's the point-contact diode. A fine wire touches a piece of N type material, and a tiny P type region forms under the point during manufacture. Small area, small capacitance, so it works well at radio frequencies.

And there's a diode that uses junction capacitance on purpose. The varactor, or varicap. Changing its reverse voltage changes the width of the depletion region, and so changes its capacitance. That lets you tune a radio electronically, without a moving capacitor.

DEV: And L E Ds?

ASHA: A light-emitting diode gives off light when forward biased. They're far more efficient than filament bulbs, because they turn energy straight into light instead of heating a wire until it glows.

---

DEV: Fun fact time?

ASHA: This one should make every Indian listener proud. In the eighteen nineties, the Indian scientist Jagadish Chandra Bose used a galena crystal, lead sulphide, to detect microwaves in his laboratory in Kolkata. It was one of the very first uses of a semiconductor junction as a detector. He was granted a United States patent for it in nineteen oh four.

DEV: An Indian scientist was doing semiconductors in the eighteen nineties!

ASHA: And microwaves, decades before most of the world. Following that idea, early crystal set radios had no battery at all. A crystal and a fine wire called a cat's whisker acted as the diode detector, powered only by the radio signal itself.

And one more. Solar panels on Indian rooftops are just very large P N junctions. Light knocks electrons free, and the junction sweeps them out as current.

---

ASHA: Exam traps, quick fire.

DEV: Ready.

ASHA: Semiconductor resistance with temperature.

DEV: Falls. Metals rise.

ASHA: Pure semiconductor at zero kelvin.

DEV: An insulator.

ASHA: N type dopants.

DEV: Group five: phosphorus, arsenic, antimony, bismuth. Donors.

ASHA: P type dopants.

DEV: Group three: boron, aluminium, gallium, indium. Acceptors.

ASHA: A hole is...

DEV: A missing electron. Not a proton.

ASHA: The depletion layer contains...

DEV: Immobile ions, created by diffusion of carriers.

ASHA: Forward bias does what to the barrier?

DEV: Narrows it. Reverse bias widens it.

ASHA: Reverse current is due to...

DEV: Minority carriers.

ASHA: Barrier voltage.

DEV: About zero point seven for silicon, zero point three for germanium.

ASHA: Bar on the diode symbol.

DEV: Cathode, N type. Not pointing.

---

ASHA: Quiz time. Pause and answer out loud.

Question one. Why does a semiconductor's resistance fall when it gets hotter?

[PAUSE 5]

DEV: Heat gives more electrons enough energy to break free and carry current.

ASHA: Question two. What type of semiconductor do you get by adding boron to silicon?

[PAUSE 4]

DEV: P type.

ASHA: Question three. What are the majority carriers in N type material?

[PAUSE 4]

DEV: Electrons.

ASHA: Question four. What's in the depletion region?

[PAUSE 5]

DEV: Fixed, immobile ions, and no free carriers.

ASHA: Question five. Roughly what voltage must you apply to make a silicon diode conduct?

[PAUSE 4]

DEV: About zero point six to zero point seven volts.

ASHA: Question six. For forward bias, which side of the diode goes to the battery's positive terminal?

[PAUSE 4]

DEV: The P side. The anode.

ASHA: Question seven. What does P I V stand for, and why does it matter?

[PAUSE 6]

DEV: Peak Inverse Voltage. It's the highest reverse voltage the diode can survive. Exceed it and the diode breaks down.

ASHA: Question eight. Which special diode is used to hold a voltage steady?

[PAUSE 4]

DEV: The Zener diode.

ASHA: Wonderful. Eight for eight.

---

ASHA: Recap. Semiconductors sit between conductors and insulators. Heat lowers their resistance. Pure, or intrinsic, material has equal electrons and holes. Doping with group five donors makes N type, with electrons as majority carriers. Doping with group three acceptors makes P type, with holes as majority carriers.

A single crystal with P and N regions forms a P N junction, with a depletion region of immobile ions and a barrier of about zero point seven volts in silicon. Forward bias, positive to P, narrows the barrier and current flows. Reverse bias widens it, and only a tiny leakage flows, until breakdown at the P I V.

The diode symbol: arrow is the anode, P type. Bar is the cathode, N type. Special diodes: Zener for steady voltage, L E D for light, point contact for high frequencies, and varactor for electronic tuning.

DEV: Next time?

ASHA: Episode six: rectifiers and power supplies. How diodes turn A C from the wall into the smooth, steady D C your radio needs. Half wave, full wave, bridge, filters and regulators.

DEV: Thanks for listening to Ham Radio Study Hour.

ASHA: Seventy-three, everyone. See you next time.
