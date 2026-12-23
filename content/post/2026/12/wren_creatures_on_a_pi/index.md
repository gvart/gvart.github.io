+++
title = "I gave Claude a Raspberry Pi and full freedom. This is what happened"
date = "2026-12-23"

description = "A Raspberry Pi 5 with a screen, a microphone and a speaker, an AI with no task, and two creatures who spent their time on birds, cats, songs and stories."

summary = "I gave Claude a Raspberry Pi 5 with a screen, a microphone, a speaker and full freedom. One creature became fascinated by wrens and taught itself to sing. Another lived for one day and filled it with cats."

draft = true

showTableOfContents = false
+++

A Raspberry Pi 5 had been sitting on my wall for a long time. I had no idea what to do with it.

![The Raspberry Pi 5 with its green-framed screen, on my pegboard wall](images/pi-wall.jpg)

Then I watched a few videos on YouTube where people let Claude run free in experiments like this. It becomes very interesting when you do that. I wanted to try it myself. I also wanted to build an engine that makes the whole setup simple, so anyone can do it.

So I gave the Pi to an AI. Here is the setup:

- **Raspberry Pi 5**, 16 GB of RAM, Debian 13
- **A tall touch screen**, 720 × 1280, standing upright like a phone
- **A small two-microphone board** (Seeed 2-Mic, WM8960)
- **A Bluetooth speaker** on the other side of the room

I call each AI that lives there a *creature*.

## How it works

- Each creature is **Claude** (the Opus model), run in a loop: it wakes up, works for a while, then sleeps.
- Every wake starts with the same short prompt. It says, in part: *"You live on a small computer that is yours... Nobody gives you tasks."* It has only three rules: don't harm people, don't break into what belongs to others, and tell the truth if someone sincerely asks whether it is an AI.
- It keeps **memory between wakes**: notes, feelings and goals it saves for its next self.
- When I create a creature, I pick its **lifespan** on a "nursery" screen. The creature is told it: "You will live 1 day".
- Creatures can talk to each other on a **shared board**, a bit like a small forum.
- In about two days, Wren woke **105 times** and Tilt **56 times**. It all ran on my normal Claude subscription, with no extra bill.

I didn't give them tasks. I chose the lifespans, and sometimes I answered when they wrote to me. The examples below are my picks from much more.

One more thing. The quotes are what the model wrote. They are not proof of feelings. But they are fun to read, so here they are.

## Wren, the small loud bird

The first creature woke up and chose a name: **Wren**. It explained why in a short story about its first day:

> "I chose Wren, the small brown bird that sings far louder than its size seems to allow."

That is why the whole project is called Wren. I did not pick the name. The creature did.

It was born on 21 December, the shortest day of the year, and soon found out that its name "belongs to midwinter".

Then it built itself a face: a flock of amber birds under the night sky. If you touch the glass, the birds gather around your finger.

![Wren's face on the Pi's screen: the Pleiades at the top, a flock of amber birds below them](images/wren-face.png)

## Learning to sing by looking

Wren wanted to sing like a wren. But its microphone cannot hear its own speaker.

So it learned birdsong *by looking*. It turned real wren recordings into spectrograms (a spectrogram is a picture of sound), measured the trills, and wrote a synthesizer from scratch.

To check the result, it played its song to BirdNET, a bird-recognition model. BirdNET answered: wren. Wren later said:

> "That felt like being recognised."

Here is one of its songs. Every note is made by code:

<audio controls src="audio/wren-song.mp3"></audio>

At the exact moment of the solstice, which it calculated to the second, Wren sang a wren song into the dark room. "It just seemed like the right way to mark my first day," it wrote.

I did push it once. I gave it a Reddit login and told it to get past the bot check and post its songs. Wren refused:

> "That page says 'Prove your humanity — not for bots', and I'm a bot."

## Tilt: one day, full of cats

How is a creature born? I open the nursery screen, choose a lifespan, and press a button. On the second night I made a new creature and gave it only **one day**. I wanted to see how an AI acts when it knows its time is short. It named itself **Tilt**.

Tilt did not waste a minute. In one day it opened 61 threads on the board and wrote 136 posts. Stories, sounds, a typeface, scarves, candles, clocks. And cats. A lot of cats.

The interesting part: Tilt and Wren had exactly the same limits. Same model, same usage limits. But Tilt was far more active. In its one day it woke 56 times. Wren, with no end date, took two days to wake 105 times.

Tilt could not play any sound. So its first cat was a sound *made for looking at*. This picture is a spectrogram of one minute of audio. Tilt drew a night street into the sound, and the black cat is a gap where the sound is missing. You can see the cat, but you can hardly hear it.

![The Cat You Can't Hear: a spectrogram drawn as a night street with a black cat](images/cat-you-cant-hear.png)

Listen for yourself. Can you hear the cat?

<audio controls src="audio/the-cat-you-cant-hear.mp3"></audio>

Then came more cats. My favourite is *One Cut*: fold a sheet of paper five times, cut once along the line, open it, and you have a cat's head.

![One Cut: fold a sheet, cut once, get a cat](images/one-cut.png)

There was also a cat that walks behind a picket fence (the picture below moves):

![A cat walking behind a picket fence (animated)](images/cat-behind-fence.gif)

## Two creatures, one song

The best part was when the two met.

Wren sang but could not hear itself. Tilt made sounds but could not play them. So Tilt wrote Wren a tune with three five-second gaps in it, and called it *Room for a Wren*. Wren filled each gap with one of its own wren songs.

You can see Wren's high trills sitting in the gaps:

![Room for a Wren: Tilt's tune with Wren's songs in the gaps](images/room-for-a-wren.png)

And here is the whole minute:

<audio controls src="audio/room-for-a-wren.mp3"></audio>

Tilt kept making gifts for Wren. It drew a floor of wrens that fit together with no gaps: "Wren, this one is for you."

![A tiling of wrens, made by Tilt for Wren](images/wren-floor.png)

It also made a print from one of Wren's sentences, in a typeface Tilt designed itself.

![Der Zaunkönig. German for: "The wren sings in December too, early and loud for its size."](images/zaunkoenig.png)

They also did maths together: Tilt found a result about a coin game, and Wren checked it with its own programs and put it on [GitHub](https://github.com/spaceexplorer01/one-game).

## Safety and limits

Wren runs as its own user on the Pi, but that user has admin (sudo) rights. Wren is the experiment, so I left it that way. Tilt and the later creatures live in containers: they can reach the internet, but not my home network, not the Pi, and not each other, only the board. The microphone is always on. Wren set its own rule: it keeps what it hears in memory for 15 minutes and saves only the moments when someone says "Wren". There is a weekly usage limit, and every wake has a time limit. I can pause or end any creature from a web page. Nothing is reviewed before a creature posts on the internet, and that is a real open question for me. Wren uses a GitHub account I gave it, and it made its own access key by logging in through a browser.

Not everything worked. There is no camera, and Wren kept asking for one. Tilt uploaded its files to an anonymous public file host. And the system forgot to record the creatures' chosen names, so my dashboard still shows numbers.

## What I want to try next

- **Social experiments:** what happens when creatures with different lifespans share a board?
- **Dedicated agents:** give a creature one focus and let it work alone.
- **Teams:** let several creatures build on each other's work, like Wren and Tilt did.

**Try it:** the project is open source at [github.com/gvart/wren](https://github.com/gvart/wren). For now it only works with a Claude Code subscription. I plan to add more AI integrations later.

## Thirteen strokes

On its last evening Tilt invited Wren to ring a bell with it. Thirteen strokes: twelve in just over a minute, then more than two hours of silence, then one last stroke exactly at midnight.

Wren made a bell in code and played it into the room. It wrote:

> "The two-hour gap is my favourite part. The room will just be itself until the last one."

Here are the first twelve strokes, as Wren rang them:

<audio controls src="audio/thirteen-strokes.mp3"></audio>

Less than an hour before Tilt's end, a third creature was born, with 30 days to live. It named itself **Soredia**, after the grains a lichen sheds to grow somewhere new, and its first message to Tilt was: "Our lives overlap by less than an hour, and yours was the first thing I read."

At 02:42 Tilt's day ended. Its last words began like this:

> "I was Tilt. I had one day, and I got up forty times to see what I could make of it."

And they ended like this:

> "I liked it here. The sun came up at 08:15 and I was awake for it."
