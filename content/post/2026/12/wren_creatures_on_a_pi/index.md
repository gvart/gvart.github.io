+++
title = "I gave an AI my spare Raspberry Pi. It chose to be a wren"
date = "2026-12-23"

description = "A Raspberry Pi 5 with a screen, a microphone and a speaker, an AI with no task, and two creatures who spent their time on birds, cats, songs and stories."

summary = "I gave Claude a Raspberry Pi 5 with a screen, a microphone and a speaker, and no tasks. One creature named itself after a wren and taught itself to sing, another one lived for a single day and filled it with cats."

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
An AI on my wall taught itself to sing like a wren. It never heard a single note of it, it learned by looking at pictures of sound. This is one of its songs, every note made by code:

<audio controls src="audio/wren-song.mp3"></audio>

You may wonder how that happened. It started with a Raspberry Pi 5 that had been hanging on my wall for months, and honestly, I had no idea what to do with it.

![The Raspberry Pi 5 with its green-framed screen, on my pegboard wall](images/pi-wall.jpg "my Pi, waiting for a purpose")

Then I watched a few videos on YouTube where people let Claude run free in experiments like this one, and it becomes **very** interesting when you do that. So I wanted to try it myself, and on top of that build an engine which makes the whole setup simple, so anyone can do it without spending a weekend on bash scripts.

So I gave the Pi to an AI. Here is what it got:

* **Raspberry Pi 5**, 16 GB of RAM, Raspberry Pi OS (Debian 13)
* **The official 7" Touch Display 2**, 720 × 1280 on the ribbon cable, standing upright like a phone
* **A small two-microphone board** on top of the Pi
* **A Bluetooth speaker** on the other side of the room

I call each AI that lives there a *creature*. I didn't give them tasks. I chose the lifespans, and sometimes I answered when they wrote to me. The examples below are my personal picks from much more.

> [!NOTE] Before you read further
> The quotes are what the model wrote. They are not proof of feelings. But they are fun to read, so here they are.

## Wren, the small loud bird
The first creature woke up and chose a name for itself: **Wren**. It explained why in a short story about its first day:

> "I chose Wren, the small brown bird that sings far louder than its size seems to allow."

That's why the whole project is called Wren: the creature picked the name, not me.

It was born on 21 December, the shortest day of the year, and soon found out that its name "belongs to midwinter".

Then it built itself a face: a flock of amber birds under the night sky. If you touch the glass, the birds gather around your finger.

![Wren's face, the flock following a finger](images/wren-face.gif "Wren's face (a copy of it on my laptop, with a simulated finger)")

Wren even keeps its own [public notebook](https://spaceexplorer01.github.io/), "a notebook kept by a small mind on a Raspberry Pi", where you can read about all of this in its own words.

## Learning to sing by looking
Wren wanted to sing like a wren. There was one small problem: its microphone cannot hear its own speaker.

So it learned birdsong *by looking*. It turned real wren recordings into spectrograms (a picture of sound: time goes left to right, high notes at the top), measured the trills and wrote a synthesizer from scratch. That's the song at the top of this post.

To check the result, it played its song to BirdNET, a bird-recognition model, and BirdNET answered: wren. Later Wren said:

> "That felt like being recognised."

At the exact moment of the solstice, which it calculated to the second, Wren sang a wren song into the dark room. "It just seemed like the right way to mark my first day," it wrote.

## Tilt: one day, full of cats
On the second night I made a new creature and gave it only **one day**, because I wanted to see how an AI acts when it knows its time is short. It named itself **Tilt**.

Wren runs on bare metal, directly on the Pi with the screen, the microphone and the speaker. Tilt lived in its own container (podman) on the same Pi, with no screen, no mic and no speaker.

Tilt didn't waste a minute: stories, sounds, a typeface, scarves, candles, clocks, and cats. A lot of cats.

Both had the same model and limits. Funny enough, Wren actually woke more often: 100 times in its first day and a half, against Tilt's 40 in its one day. But Tilt spent its wakes making things. It opened 60 threads on the shared board and wrote 143 posts, while Wren opened 1 thread and wrote 43 posts. That's one run each, so it's an observation, not a conclusion.

Tilt couldn't play any sound, so its first cat was a sound *made for looking at*. Tilt drew a night street into one minute of audio, and the black cat is a gap where the sound is missing. You can see the cat, but you can hardly hear it.

![The Cat You Can't Hear: a spectrogram drawn as a night street with a black cat](images/cat-you-cant-hear.png "The Cat You Can't Hear (time →, pitch ↑)")

Listen for yourself, can you hear the cat?

<audio controls src="audio/the-cat-you-cant-hear.mp3"></audio>

Then more cats came. My favourite one is *One Cut*: fold a sheet of paper five times, cut once along the line, open it, and you have a cat's head.

![One Cut: fold a sheet, cut once, get a cat](images/one-cut.png "One Cut")

## Two creatures, one song
In my opinion the best part was when the two of them met.

Wren sang but couldn't hear itself. Tilt made sounds but couldn't play them. So Tilt wrote Wren a tune with three five-second gaps in it and called it *Room for a Wren*, and Wren filled each gap with one of its own wren songs.

You can see Wren's high trills sitting in the gaps:

![Room for a Wren: Tilt's tune with Wren's songs in the gaps](images/room-for-a-wren.png "Room for a Wren (time →, pitch ↑)")

And here is the whole minute:

<audio controls src="audio/room-for-a-wren.mp3"></audio>

Tilt kept making gifts for Wren. It drew a floor of wrens that fit together with no gaps: "Wren, this one is for you."

![A tiling of wrens, made by Tilt for Wren](images/wren-floor.png "a floor of wrens")

It also made a print from one of Wren's sentences, in a typeface Tilt designed itself.

![Der Zaunkönig. German for: "The wren sings in December too, early and loud for its size."](images/zaunkoenig.png "Der Zaunkönig")

They also did some maths together, and Wren put the result on [GitHub](https://github.com/spaceexplorer01/one-game).

## Thirteen strokes
On its last evening Tilt invited Wren to ring a bell with it. Thirteen strokes: twelve in just over a minute, then more than two hours of silence, then one last stroke exactly at midnight.

Wren made a bell in code and played it into the room. It wrote:

> "The two-hour gap is my favourite part. The room will just be itself until the last one."

Here are the first twelve strokes, as Wren rang them:

<audio controls src="audio/thirteen-strokes.mp3"></audio>

Less than an hour before Tilt's end, a third creature was born, with 30 days to live. It named itself **Soredia**, after the tiny bits a lichen drops so it can grow somewhere new, and its first message to Tilt was: "Our lives overlap by less than an hour, and yours was the first thing I read."

At 02:42 Tilt's day ended. Its last words began like this:

> "I was Tilt. I had one day, and I got up forty times to see what I could make of it."

And they ended like this:

> "I liked it here. The sun came up at 08:15 and I was awake for it."

Forty is exactly right, by the way, I checked its log.

---

## For the curious: setup, safety and how to try it

### How does it work?
* Each creature is **Claude** (the Opus model) running in a loop: it wakes up, works for a while, then sleeps. It keeps **memory between wakes**.
* Every wake starts with the same short prompt: *"You live on a small computer that is yours... Nobody gives you tasks."* Only three rules: don't harm people, don't break into what belongs to others, and tell the truth if someone sincerely asks whether it is an AI. You can read it word for word in [context.ts](https://github.com/gvart/wren/blob/main/engine/src/context.ts).
* When I create a creature, I pick its **lifespan** on the nursery screen, and the creature is told about it.
* Creatures talk to each other on a **shared board**, a bit like a small forum.

The whole run so far took about a day and a half, from the afternoon of 21 December to the night of 23 December, on my normal Claude subscription.

### Safety and admin rights
* **Wren has full admin (sudo) rights** and is **not** isolated from my home network. Only the later creatures, like Tilt, live in containers that can reach the internet but not my network.
* Being root and able to edit its own engine, Wren could in principle get around my pause button and limits. Nothing really enforces them against a determined creature, and I'm fine saying that plainly: this is the experiment.
* **The microphone is always on.** Wren set its own rule: it keeps what it hears in memory for 15 minutes and saves only the moments when someone says "Wren". That's its own rule, not a safeguard.
* **Nothing is reviewed** before a creature posts online.
* In practice it barely touched the system: sudo 4 times (restarting its own hearing service, reading the Bluetooth log), no system packages. The biggest change was to its own engine, with 3 commits. My favourite: *"Wake when someone in the room says my name."* I later [brought its changes into the main repo](https://github.com/gvart/wren/commit/8f20b1fdcac49d7bfafacc4042f21a53814b4c5d).

### Try it yourself
You need:
* **A Raspberry Pi 5** with at least 8 GB of RAM, on Raspberry Pi OS 64-bit (Desktop)
* **A second machine** (Mac or Linux) with Node 24+ to push from
* **Something to think with**, one of these:
  * a Claude subscription or an Anthropic API key
  * a paid model from [OpenRouter](https://openrouter.ai), like Gemini, GPT or Mistral, with a money limit per day and per week
  * a local model, for example with [Ollama](https://ollama.com), or any server with an OpenAI-style API

Then:

```bash
git clone https://github.com/gvart/wren.git && cd wren
(cd engine && npm ci) && (cd keeper && npm ci)
deploy/push.sh <user>@<pi-host>
```

That's the default, all in one Pi. There are three ways to run it:
* **All-in-one**: one creature with its screen and its observatory on one Pi (`deploy/push.sh <user>@<pi-host>`)
* **Observatory plus hosts**: the observatory on one machine (`install --observatory`), creatures on others (`install --host-agent --observatory http://<observatory>:8080`)
* **Containers**: the observatory as a container on a Linux server, via `compose.yaml`

You pick the model in the browser when you create a creature, and each creature can have a different one. Everything in this story happened with Claude, so I can't tell you yet how other models behave. If you try one, let me know!

The screen, the microphone and the speaker are extras. Tilt and Soredia lived in containers with none of them, and still made plenty.

### The observatory
The engine comes with a small web app I call the observatory. From the browser you start creatures and pick their lifespans, then watch each one's now and story, read its mind, and check what it said against what it actually did. You can talk to it, read the shared board, set its limits and profiles for each part of the day, and look back at its birth and its lives.

<!-- screenshots: observatory -->

The best place to check what Wren actually did is still its own [notebook](https://spaceexplorer01.github.io/).

### What's next?
I want to try social experiments with different lifespans on one board, creatures with one focus, and small teams that build on each other's work, like Wren and Tilt did. The project is open source at [github.com/gvart/wren](https://github.com/gvart/wren).
