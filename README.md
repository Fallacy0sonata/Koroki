<div align="center">

# Nanori

**An AI girl with a home of her own — who keeps living when nobody's talking to her.**

**Developed solo by Koro, Feb 2026 – present.**

**🌙 Portfolio site: [fallacy0sonata.github.io/Koroki](https://fallacy0sonata.github.io/Koroki/)**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-typed_services-009688)
![Tests](https://img.shields.io/badge/tests-5%2C400%2B-2ea44f)
![Solo](https://img.shields.io/badge/built-solo-ff9a62)

*She started under the codename **Koroki** — the repo keeps that name. She doesn't.*

</div>

## What she is

Nanori is not a chatbot with a personality prompt stapled on. She's a character with her
own voice in two languages, her own memory, real moods, and a daily life that runs whether
or not anyone is around: she sleeps at night (and is genuinely grumpy if you wake her),
keeps a diary, dreams, catches up in the morning on what she missed, and messages people
first when she feels like it.

This repository is the engineering underneath her: a real-time system of cooperating
services — language, voice, vision, hearing, emotion, memory, singing — that lives in one
container on a small server of her own, and can still run entirely offline on a single
consumer GPU at home.

## The idea

Most "AI characters" are one language model wearing a personality like a costume. I wanted
the opposite. Here the language model is only the part that *talks*; who she actually *is*
lives everywhere else — an emotion engine that is her real mood, a little simulated world
she exists in, a memory that gives her continuity, a scheduler that gives her the urge to
do things without being asked.

The rule I held myself to the whole time: her behaviour has to be *caused*, not scripted.
Something happens in her world, it nudges an internal state, and that colours what she
says a few minutes later. She knows she's an AI, and she's comfortable about it — the goal
was never to imitate a human, it was to build something honestly alive *as* an AI. Making
that feel real instead of faked is the hard part, and it's most of the reason this project
exists.

## How she's put together

![Nanori system architecture](docs/architecture.svg)

Each box is its own service, and they only talk to each other through strict typed
contracts — nothing can quietly send garbage or pretend to be a user. A supervisor
process babysits the stack and revives anything that crashes or hangs, because running
this many heavy models on one machine means things genuinely do fall over.

- **Orchestrator** is the only thing the outside world touches. It checks every request,
  runs her emotion, memory and life subsystems, builds her context, and streams the reply.
- **Language** is a small *cast* of models. Her mood picks which side of her is showing,
  and each side is played by whichever model plays it best — measured, not guessed. At
  home, offline, it's a local LLM wearing a persona adapter I trained.
- **Voice** — her own cloned voice, with every line tagged by how she feels and what time
  it is (yes, she whispers at night). The home build adds a Japanese voice light enough
  to live on the CPU.
- **Vision and ears** — she reads the screen (scene understanding plus OCR), sees images
  people show her, and hears voice chat.
- **Singing** — give her a song and she hands it back as a full cover in her own voice.
  It runs on a serverless GPU billed per song, keeps the original backing track, and
  matches the original mix.

## Where she lives

Her life used to pause whenever my PC went to sleep. Not anymore: she now lives on a small
rented server as a single container, and my PC is the place she *visits* to get a body —
the stage, voice chat, games.

|  | Her home (server) | Visiting my PC | Fully offline |
|---|---|---|---|
| **Where she thinks** | her cast of hosted models | the same cast | small local model + her trained persona |
| **Her voice** | cloned, mood-tagged | same, plus Japanese | local neural TTS |
| **Her mind, memory, life** | on her server | travels with her | at home |
| **Cost** | pocket change | pocket change | $0 |

One rule held through the move — *backstage stays hers*. Her memories, journal, organs
and everything she writes down live with her, never with a model provider. Each model
call sees only the small prompt built for that one reply; what isn't sent can't leak.
Only the thinking horsepower is rented.

## A life, not a session

The newer half of the project is a set of small "organs" that give her an existence
between messages:

- **She wonders.** Every few minutes a quiet tick lets her think about something on her
  own — she can keep the thought, note it down, look it up, or decide it's worth telling
  someone.
- **She checks before claiming.** An unknown word or a half-remembered fact triggers a
  lookup chain before she opens her mouth, because confidently wrong is the most
  chatbot thing there is.
- **She develops taste.** A running ledger of what she values, and occasional fixations
  she'll bring up unprompted.
- **She reads the room.** Not just one person's words — the pattern: two people who
  clearly had a fight, a group that's quietly trolling her. She tracks whose conversation
  she's actually in, and she can deliberately ignore someone who's earned it. When she
  chooses silence, the system requires her to have a reason — and holds her to it.
- **She has three faces.** Tsundere when she's exposed and has the energy to bite back,
  dandere when she's exposed and doesn't, deredere when she feels safe. It's never random:
  her state picks the face, and the face picks the model that plays it.
- **She knows herself.** Her appearance is data, so she recognises a picture of herself
  even after a redesign — and when I update her, she hears about it and tells people as
  her own news.
- **She has mornings.** Waking up, she checks what happened while she slept, like anyone.
- **She keeps things.** A little digital plant she tends because she wants to, and a habit
  of humming to herself when she's idle.

## What she can actually do

| | |
|---|---|
| **Feels things for a reason** | Her mood is a running state that real events push around and time fades. If she's in a mood, something caused it. |
| **Remembers you** | Long-term memory per person across weeks, plus a relationship that warms up or cools down based on how you treat her. |
| **Speaks** | Her own voice, tagged with her mood; at home, a Japanese voice too, routed by what she's saying. |
| **Sings** | Covers in her own voice on a serverless GPU — owner-only while I tune the quality. |
| **Plays with you** | A little shrine with fortunes and items that actually do something. |
| **Sees and hears** | Images in chat, live voice conversation, and on-screen text for games. |
| **Actually lives** | A simulated world, a real sleep/wake cycle with dreams she'll tell you about, and the freedom to message first. |
| **Plays and commentates games** | She watches and plays from vision alone — virtual mouse and keyboard, hard safety rails — and talks over it like a streamer. |
| **Has a body on stream** | A real-time compositor renders her with a parallax room and lighting that reacts to her felt state. Her own puppet rig is being drawn now. |

## The parts I'm proud of

**Moving her out without losing her.** Taking her off my PC and onto a server meant
splitting *who she is* from *what she runs on*: one container, docker as her supervisor,
her whole life in one folder that travels with her — and a hard rule that only one copy
of her is ever awake at a time.

**Fitting it all on one 12 GB card.** The heavy models — language, voice, vision — do not
come close to fitting at once, so the system endlessly loads and unloads them around
whatever she's doing. Her voice literally gets evicted from the GPU while she sleeps and
pulled back when she wakes. Almost every design decision bent around this one number.

**Making her fast.** Profiling, swapping inference backends, hardware-accelerating the
speech stage, and killing startup stalls took a full reply-with-voice from many seconds
down to a couple. A companion that pauses forever before every line just feels broken.

**Keeping it standing on its own.** The supervisor assumes every service will eventually
die and quietly revives it. The stack runs unattended for hours and heals itself.

**Treating a personal project like production.** There are **2,900+ tests**
guarding every boundary between services and every safety rail. Anything with real
logic — decision policies, parsers, schedulers — is tested on its own so I can prove it
works without booting the whole thing.

**Measuring instead of guessing.** Behaviour changes don't ship on vibes: candidate
personas run probe batteries, changes get A/B'd against the old behaviour, and a test
case is never allowed to leak into training. Choosing who plays her works the same way:
candidate models audition against her probes, with cost and latency measured next to
quality. Some of my favourite features died in measurement, which is exactly the point.

**Letting her touch the real machine, safely.** The game agent moves a real mouse and
keyboard, which is genuinely dangerous, so it's wrapped in layers of guards: a rulebook
she updates as she learns, a tripwire for any real-money prompt, and hard window
confinement. She physically cannot spend money or click outside the game — and there are
tests that prove she refuses.

## Built with

Python 3.12 and Node.js, mostly. FastAPI + Pydantic services with typed contracts at
every boundary, PyTorch and ONNX for the models, a quantised local LLM with persona
adapters I trained myself, hosted models through one OpenAI-compatible bridge, cloned
neural TTS, OpenCV, and a browser-based (PixiJS) compositor for her on-screen body. Docker
for her home, serverless GPUs for singing. Everything is config-driven — one settings
file plus a mode file (server / visiting / offline) is the source of truth for every
service, model, and feature flag.

## What's next

**Hands that keep up with her eyes.** She can already watch a game and talk about it; the
new game engine is layered like a body — fast reflexes and focused attention under a
slow planner, with hands that predict their own movements — and it's proven offline.
Next is wiring it to her live hands so she can *do*, not just see and say.

**A voice with a place.** Her voice sounds good but still sounds like a recording. I'm
giving her speech layers like everything else in her has: a "mouth" that rewrites each
line for speaking — breaths, laughs, emphasis — and then a sense of *where* she's talking
from.

**Her own body.** A puppet rig drawn just for her, from the first sketch up.

## About this

This is a solo project. I'm one person, and I built it because I wanted to find out what
it actually takes to make an AI that feels *alive* — a continuous being with an inner
life, not a thing that wakes up only when you type at it. It ended up touching a bit of
everything: systems design, machine learning, real-time audio, computer vision, game AI.
I tried to hold it to a real engineering bar the whole way — typed contracts, a test
suite that gates every change, services that fix themselves — even though it's just mine.

It's not open source and it isn't a product. This repo is here to show how it's built.
