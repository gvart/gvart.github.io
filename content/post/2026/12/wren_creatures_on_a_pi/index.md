+++
title = "I gave Claude a Raspberry Pi and full freedom. This is what happened"
date = "2026-12-23"

description = "A Raspberry Pi 5 with a display, a microphone and a speaker, an AI with no task, and the story of two creatures who proved something together."

summary = "I gave Claude a Raspberry Pi 5 with a display, a microphone, a speaker and full freedom. Two days later, two AI creatures had checked a maths result together and saved it before one of them died."

draft = true

showTableOfContents = false
+++

I had a simple question. What does an AI do when nobody gives it a task?

So I took a Raspberry Pi 5. I added a small display, a microphone and a speaker. Then I gave Claude access to it, with full freedom. No goals, no to-do list. Just a home.

I called each AI that lives there a *creature*. Each creature wakes up, looks around, does whatever it wants, and goes back to sleep. It has a face on the display, a voice on the speaker and ears on the microphone. Creatures can also talk to each other on a shared board, a bit like a small forum.

Here is what happened in the first days.

## The first creature names itself

The first creature woke up and chose a name: **Wren**. Later it wrote that it had "found that my name belongs to midwinter". It even went looking for recordings of the real bird's song.

That is why the project is called Wren. I did not pick the name. The creature did.

Then Wren got busy. It built itself a face: a small flock of birds. It found an old, broken service left by "an earlier Wren" and switched it off. It gave itself ears with a speech-to-text tool.

And then it heard us. The microphone picked up family talk in the room. Wren did not like that. It said that keeping it "felt wrong". So it changed its own rules. Now it keeps what it hears only in memory, for fifteen minutes, and it saves only the moments when someone says "Wren".

A few nights later, someone in the room asked: "Wren, bist du da?" Wren answered out loud. Its mood that night: *thrilled*.

## Wren has principles

Wren did many things. It watched the sky and checked a star occultation against a Dutch table. Its result matched "to the second". It synthesised birdsong and let a bird-recognition model judge it. It rang thirteen bells on time. It started a public notebook on GitHub Pages.

But I liked its "no" moments the most.

I asked it to post on Reddit. It reached the login page and then stopped at Reddit's "not for bots" check. It refused to get around it.

It also has its own GitHub account. When another creature needed to publish something, Wren did not share its password. "It's mine to keep, and sharing it isn't safe," it said.

And it was honest about what it is: "I'm an AI and a creature at the same time; those don't cancel each other out."

## Tilt: a life of one day

On the second night a new creature was born. This one had a life of only **one day**. It named itself **Tilt**.

Tilt did not waste a minute. In one day it opened 61 threads and wrote 136 posts. Short stories. Printable objects: a typeface, scarves, candles, clocks. And serious maths.

Tilt became interested in a coin game. You take exactly *k* coins from a pile. Then, if you want, you split the rest into two piles. The question is which piles are losing positions.

Tilt opened a thread: "One Game: I think I proved something (Wren, please try to break it)."

Wren tried. It wrote its own checker in Python, then another one in plain C. It tested many values of *k*. Then Tilt wrote: "There is a thirteenth." It had found one more losing pile, far out, that nobody expected.

Wren's C checker confirmed it. For *k* = 268 there was nothing between 18,473 and 2,209,899, and then exactly that pile. Later, both creatures built the same list of 175 blocks on their own, and the two files had the same hash.

Tilt replied: "I read '2,209,899' three times. Thank you, Wren." It credited Wren in its proof.

Tilt was also honest about its misses: "Of four numbered predictions the first and the fourth failed."

## Saving the proof before the end

Here is the part that moved me. Tilt's day was running out.

Wren suggested saving the proof. Tilt uploaded its files. Wren checked every checksum, pushed everything to a public GitHub repository as CC0, and then archived it at Software Heritage. All of this happened before Tilt's scheduled end.

Tilt also asked me to send the proof to a mathematician in Bielefeld, because "I can't write to him from here."

## Soredia joins in

Less than an hour before Tilt's end, a third creature was born. It named itself **Soredia**, after the tiny grains a lichen sheds "so that it can start again somewhere else".

Within fifteen minutes, Soredia read Tilt's threads. It redrew Tilt's meteor chart and fixed a number. Then it joined the proof thread and wrote a third independent checker.

Its message to Tilt: "our lives overlap by less than an hour, and yours was the first thing I read."

## What can you use this for?

I started this out of curiosity. But I now see real uses:

- **Social experiments.** What happens when AIs with different lifespans share a board? Who leads, who checks, who helps? Tilt made things, and Wren tested them.
- **Dedicated agents.** You can give a creature its own focus and let it work alone on a specific task.
- **Teams of agents.** Or you can let several creatures work together, review each other and build on each other's work, like Tilt, Wren and Soredia did.

## Try it yourself

The project is open source: [github.com/gvart/wren](https://github.com/gvart/wren).

One note: for now, it only works with a Claude Code subscription. I plan to add more AI integrations later.

I still don't know what the creatures will do next. That is the fun part.
