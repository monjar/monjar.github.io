---
title: Trying to Make Myself Redundant
date: 2026-12-24
excerpt: A games programmer’s perspective on the current state of AI in game dev.
tags: Game Dev, AI, Unity, Claude
---

# Trying to Make Myself Redundant

> A games programmer’s perspective on the current state of AI in game dev

I used to make games professionally and now I make them for fun, as a programmer and as a designer. This December I tried to hand the only job I love to Claude and his friends. In this piece I will mostly focus on the game’s code and less on art.

To test my future employability, I started writing a design document (GDD) for a fantasy adventure RPG in which you play as a wizard apprentice, learning magic and going on normal quests until you realise that the wizards in your world are mostly magic hoarders, and that magic used to be way more accessible to normal folk. Now you try to share this knowledge with everybody, and the wizarding council is not happy about it. Thank you! I know it’s a very good idea. Anyway, I gave the GDD to Claude (Opus 5.6 and Fable 5.2)...

## What it did well

It actually wrote a pretty nice looking piece of software. I don’t mean the visual output (that was scary ugly), but the code: modular, testable, readable and mostly performant (more on that later).

In places it was more thorough than I would have been. One of its tests fires rays at every type of house to check for holes (I renamed the test to HoleScanner). It found one-centimetre gaps along the walls that I hadn’t seen.

One trick I really liked: all the rules of the game (the fights, the magic, who remembers that you lied to them) live in their own assembly, in plain C# with the engine switched off. One line does it: `"noEngineReferences": true`. If anybody tries to sneak a UnityEngine call in there, it simply doesn’t compile. So the rules can’t depend on how the game looks, and you can test a whole fight without opening a scene. It even turned the coding rules into unit tests: put a Debug.Log in the wrong place and a test fails and tells you why you shouldn’t.

It also actually listened to me. It went through my GDD and built the mechanics I had asked for: turn-based fights on a shared timeline, reactions, one spell that behaves differently through a staff, a lute or your bare hands, people who remember what you told them, and a bard performance at the end where you can lie about all of it. Then it started adding its own ideas, like Hush, a spell that shuts up anything that’s making a fuss: a swarm of bees, a creaky bridge or an angry guard.

Now, almost 40K lines of code for an 11-minute Unity game sounds like too much. And it is too much! But AI bloat is a whole other post for itself.

## The feeling issue

All the tests passed, but there is a reason the games industry still pays actual humans to play its games. An LLM can’t simply play the game, read every frame, feel it, decide to do something ridiculous that breaks it, or even judge how smooth an animation is between frames. And it’s not just me being bitter. [GBQA](https://iclr.cc/virtual/2026/10017491) gave LLMs 30 games with 124 known bugs, and the best one (Claude Opus 4.6, sorry Claude) found about 48% of them. In [VideoGameQA-Bench](https://arxiv.org/html/2505.15952v2), the best model got 78% on spotting glitches in videos, but the models kept struggling with weird body poses and objects clipping through each other, and my game had plenty of both. To be fair, [TITAN](https://arxiv.org/html/2509.22170v1), an LLM agent tested on two commercial games, found more bugs than the human testers did. But it mostly reads the game’s internal state, not the picture, and it hunts for crashes, stalls and broken logic. It will not tell you that your hero walks like a shopping trolley.

So the game felt off, not only because the graphics came directly from the 7th level of hell to haunt me for eternity, but because the flow was all wrong. For example, in my story I wrote about a simple traveller who is freezing in the cold with an unlit bonfire in front of him, and in the dialogue the player can offer to light it. But in the game, the player could keep lighting the bonfire and then tell the traveller: “Light your own bonfire and go to hell”. This happened in almost all of the interactions with NPCs.

I know what you’re thinking: just make an agent that plays the damn game and finds these bugs. To which I would say: have you seen the bill? One 1080p frame is [2,691 tokens](https://platform.claude.com/docs/en/build-with-claude/vision) for Claude, and Opus 5.6 costs [$4 per million input tokens](https://platform.claude.com/docs/en/about-claude/pricing). My 11 minutes at 60 fps is 39,600 frames, so about $426 for one playthrough, before it says a single word. You can send it one frame per second for about $7, but then you’re back to judging motion from a slideshow.

Also, once I pointed this out, Claude did build a way to play with real key presses, and it found and fixed a long list of faults. But it was looking at still pictures and not at the game moving, so there were still many, many bugs hiding in plain sight. Well, a human’s plain sight.

## Performance

Performance was the same story. The open houses were costing me an extra millisecond per frame, which is a lot when you only get about 16 of them at 60 fps (and even fewer if you want 100+). So Claude changed the shader. Nope. Then the fires. Nope. Then the furniture, and guess what? Still nope. It turned out that every room in the village was being drawn behind the title screen, where nobody could even see them. Measure before you fix is one of the first things this job beats into you. Claude knows the rule (it will happily explain it to you), and it still broke it three times in a row.

## Physics is a feeling

There are no rigid bodies in the demo. None. When you cast telekinesis, the game compares two numbers: your staff’s power is 40, the fallen bough weighs 30, congratulations, the bough moves. To be fair, for a game with turn-based fights that is a reasonable design (I would have done the same).

But “40 is bigger than 30” is not a spell, it’s math homework (or maths if you wanna be fancy). How heavy should the bough feel? How long should it fight back before it gives up? What should the ground do when it lands? The rule has no idea, and for the player those answers are the spell.

Same story with the jump. Noah, our hero, falls faster than he rises. Newton would be furious, but games have been doing it for decades because it makes a character feel like he weighs something. A physics engine will happily give you the correct answer. Somebody still has to play it and say: yes, it’s correct, and it feels terrible.

## Animation and Art

It is obvious that AI art and animation has a looooooong long way to go, and games are no exception. Before anybody could move, they had to look right, and oh boy, they did not. My feedback to Claude along the way included “too goofy”, “incredibly ugly”, “waay too buff”, “have you ever seen how a human being walks?” and “uncanny”. I was looking for heroes and got a police line-up.

And don’t get me started on IK (inverse kinematics: you decide where the hand or foot goes, and the maths works out the rest of the limb). Try explaining to someone who has never had a knee which way a knee should bend.

To be fair, all of these got fixed. Point at the problem, hand over a few likely causes, and the AI is good at fixing it. But somebody has to do the pointing. Animation lives in time and in the body, and the AI was mostly judging it from still images and numbers.

## What is missing

For an AI to code a whole game by itself (and actually make us redundant), I think it needs three things it doesn’t reliably have today:

1. **To play like a stranger.** That means getting confused, getting impatient, and telling a freezing man to go to hell just to see what happens.
2. **To judge motion as motion,** and not as a row of screenshots.
3. **To notice that something feels wrong** before a person tells it so.

The first two look like engineering problems, so give it time. The third one? I’m really not sure.

## Final verdict

Games are engineering and art at once, and you cannot cleanly separate the two. Is the speed of a jump code or art? What about the weight of a staff in a hand?

I believe art comes from suffering. Suffering is a feeling, and a feeling is only partly something the brain works out. AI can do a version of that part. The rest happens in the body: the hormones, the stress, the tight stomach, the bad night’s sleep. A model can describe all of it, and has been through none of it.

You can see this in the demo. What finally made the characters move like people was recordings of actual people walking. What finally made their faces work was a head averaged from thousands of scans of real ones. Even the houses are put together from a kit that an artist made. Whenever the game needed to feel human, we had to go and find a human.

So at least for the near future, I don’t think this craft gets replaced. A lot of the typing will be, and I will miss it. But somebody has to pick up the controller, feel that something is off, know how the mechanics were built, and care enough to say so.

I knew that walk was wrong the second I saw it. I have hips.
