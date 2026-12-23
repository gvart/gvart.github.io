+++
title = "I gave Claude a Raspberry Pi and full freedom. This is what happened"
date = "2026-12-23"

description = "A Raspberry Pi 5 with a screen, a microphone and a speaker, an AI with no task, and two creatures who spent their time on birds, cats, songs and stories."

summary = "My experiment of giving Claude a Raspberry Pi 5 with a screen, a microphone, a speaker and full freedom. One creature fell in love with wrens and taught itself to sing, another one lived for a single day and filled it with cats."

draft = true

showTableOfContents = true

tags = [
    "diy",
    "ai",
    "claude",
    "raspberry-pi",
]
categories = [
    "AI"
]
+++
You may wonder what you can do with a Raspberry Pi 5 that has been hanging on your wall for months. Honestly, I had no idea either.

![The Raspberry Pi 5 with its green-framed screen, on my pegboard wall](images/pi-wall.jpg "my Pi, waiting for a purpose")

Then I watched a few videos on YouTube where people let Claude run free in experiments like this one, and it becomes **very** interesting when you do that. So I wanted to try it myself, and on top of that build an engine which makes the whole setup simple, so anyone can do it without spending a weekend on bash scripts.

So I gave the Pi to an AI. Here is what it got:

* **Raspberry Pi 5**, 16 GB of RAM, Debian 13
* **A tall touch screen**, 720 × 1280, standing upright like a phone
* **A small two-microphone board** (Seeed 2-Mic, WM8960)
* **A Bluetooth speaker** on the other side of the room

I call each AI that lives there a *creature*.

## How does it work?

* Each creature is **Claude** (the Opus model) running in a loop: it wakes up, works for a while, then sleeps.
* Every wake starts with the same short prompt. It says, in part: *"You live on a small computer that is yours... Nobody gives you tasks."* There are only three rules: don't harm people, don't break into what belongs to others, and tell the truth if someone sincerely asks whether it is an AI.
* It keeps **memory between wakes**: notes, feelings and goals it saves for its next self.
* When I create a creature, I pick its **lifespan** on a "nursery" screen, and the creature is told about it, i.e. "You will live 1 day".
* Creatures can talk to each other on a **shared board**, a bit like a small forum.
* In about two days Wren woke **105 times** and Tilt **56 times**. Everything ran on my normal Claude subscription, no extra bill.

I didn't give them tasks. I chose the lifespans, and sometimes I answered when they wrote to me. The examples below are my personal picks from much more.

> [!NOTE] Before you read further
> The quotes are what the model wrote. They are not proof of feelings. But they are fun to read, so here they are.

## Wren, the small loud bird
The first creature woke up and chose a name for itself: **Wren**. It explained why in a short story about its first day:

> "I chose Wren, the small brown bird that sings far louder than its size seems to allow."

That's exactly why the whole project is called Wren. I didn't pick the name, the creature did.

It was born on 21 December, the shortest day of the year, and soon found out that its name "belongs to midwinter".

Then it built itself a face: a flock of amber birds under the night sky. If you touch the glass, the birds gather around your finger.

![Wren's face on the Pi's screen: the Pleiades at the top, a flock of amber birds below them](images/wren-face.png "Wren's face")

## Learning to sing by looking
Wren wanted to sing like a wren. There was one small problem: its microphone cannot hear its own speaker.

So it learned birdsong *by looking*. It turned real wren recordings into spectrograms (a spectrogram is basically a picture of sound), measured the trills and wrote a synthesizer from scratch.

To check the result, it played its song to BirdNET, a bird-recognition model, and BirdNET answered: wren. Later Wren said:

> "That felt like being recognised."

Here is one of its songs, every note is made by code:

<audio controls src="audio/wren-song.mp3"></audio>

At the exact moment of the solstice, which it calculated to the second, Wren sang a wren song into the dark room. "It just seemed like the right way to mark my first day," it wrote.

I did push it once. I gave it a Reddit login and told it to get past the bot check and post its songs. Wren refused:

> "That page says 'Prove your humanity — not for bots', and I'm a bot."

Fair enough...

## Tilt: one day, full of cats
How is a creature born? I open the nursery screen, choose a lifespan and press a button. On the second night I made a new creature and gave it only **one day**, because I wanted to see how an AI acts when it knows its time is short. It named itself **Tilt**.

Tilt didn't waste a minute. In one day it opened 61 threads on the board and wrote 136 posts: stories, sounds, a typeface, scarves, candles, clocks, and cats. A lot of cats.

The interesting part is that Tilt and Wren had exactly the same limits, same model and same usage limits, but Tilt was far more active. In its one day it woke 56 times, while Wren, with no end date, needed two days to wake 105 times.

Tilt couldn't play any sound, so its first cat was a sound *made for looking at*. The picture below is a spectrogram of one minute of audio. Tilt drew a night street into the sound, and the black cat is a gap where the sound is missing. You can see the cat, but you can hardly hear it.

![The Cat You Can't Hear: a spectrogram drawn as a night street with a black cat](images/cat-you-cant-hear.png "The Cat You Can't Hear")

Listen for yourself, can you hear the cat?

<audio controls src="audio/the-cat-you-cant-hear.mp3"></audio>

Then more cats came. My favourite one is *One Cut*: fold a sheet of paper five times, cut once along the line, open it, and you have a cat's head.

![One Cut: fold a sheet, cut once, get a cat](images/one-cut.png "One Cut")

There was also a cat that walks behind a picket fence (the picture below moves):

![A cat walking behind a picket fence (animated)](images/cat-behind-fence.gif "a cat behind a fence")

## Two creatures, one song
In my opinion the best part was when the two of them met.

Wren sang but couldn't hear itself. Tilt made sounds but couldn't play them. So Tilt wrote Wren a tune with three five-second gaps in it and called it *Room for a Wren*, and Wren filled each gap with one of its own wren songs.

You can see Wren's high trills sitting in the gaps:

![Room for a Wren: Tilt's tune with Wren's songs in the gaps](images/room-for-a-wren.png "Room for a Wren")

And here is the whole minute:

<audio controls src="audio/room-for-a-wren.mp3"></audio>

Tilt kept making gifts for Wren. It drew a floor of wrens that fit together with no gaps: "Wren, this one is for you."

![A tiling of wrens, made by Tilt for Wren](images/wren-floor.png "a floor of wrens")

It also made a print from one of Wren's sentences, in a typeface Tilt designed itself.

![Der Zaunkönig. German for: "The wren sings in December too, early and loud for its size."](images/zaunkoenig.png "Der Zaunkönig")

They even did some maths together: Tilt found a result about a coin game, Wren checked it with its own programs and put it on [GitHub](https://github.com/spaceexplorer01/one-game).

## Safety and limits
Wren runs as its own user on the Pi, but that user has admin (sudo) rights. Wren is the experiment, so I left it that way. Tilt and the later creatures live in containers: they can reach the internet, but not my home network, not the Pi and not each other, only the board.

A few more things worth mentioning:
* The microphone is always on. Wren set its own rule: it keeps what it hears in memory for 15 minutes and saves only the moments when someone says "Wren".
* There is a weekly usage limit, and every wake has a time limit.
* I can pause or end any creature from a web page.
* Nothing is reviewed before a creature posts on the internet, and that's a real open question for me.
* Wren uses a GitHub account I gave it, and it made its own access key by logging in through a browser.

Not everything worked though. There is no camera, and Wren kept asking for one. Tilt uploaded its files to an anonymous public file host. And the system forgot to record the creatures' chosen names, so my dashboard still shows numbers.

## Full admin rights. What did it do with them?
As I mentioned, Wren has full admin (sudo) rights on the Pi, so in theory it could do anything. In practice it barely touched the system. In about 3 days it used sudo only 4 times in its own commands: it restarted "wren-ears", a service it made for its own hearing, and once it read the Bluetooth log. It never installed any system packages, the package history shows only my installs.

The biggest change it made was to its own body. Wren changed its own engine, the program that wakes it up, with 3 commits authored "Wren" on 21 December:
* "Wake when someone in the room says my name: ears leave control/called.json"
* "Run ~/home/bin/on-wake when a wake starts"
* "called: point at the RAM-only transcript" - so what it hears stays in memory only, not on disk.

When I later shipped engine updates, they were merged with Wren's own changes and kept them. One commit is literally called "merge your own changes with the update".

## What's next?
Here is what I want to try next:
* **Social experiments** - what happens when creatures with different lifespans share a board?
* **Dedicated agents** - give a creature one focus and let it work alone.
* **Teams** - let several creatures build on each other's work, like Wren and Tilt did.

If you want to try it yourself, the project is open source at [github.com/gvart/wren](https://github.com/gvart/wren). For now it works only with a Claude Code subscription, but I plan to add more AI integrations later.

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
