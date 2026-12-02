---
title: "Building a content machine that runs on one date"
description: "I automated everything between writing a script and posting it. A build log: Obsidian, Claude, Buffer, and what broke on the way."
date: 2026-12-03
arm: software
series: accidental-entrepreneur
type: log
lang: en
---

Writing a script is the interesting part. Turning it into an article, a carousel, a thread and four scheduled posts is the same chore wearing four hats. So I did what any reasonable person does with a small recurring chore: I spent two days building a system for it with Claude.

### The idea

My notes live in Obsidian, and Claude reaches them through a connector. I write a script in Bengali. An agent turns it into an English web note with the article, carousel slides and social captions, and lists anything doubtful as a check. I read it, tick the checks and set one date.

The rules live in one file, `AGENTS.md`, which Claude and Codex both follow. Two agents with two rulebooks is a committee, and nobody asked for a committee.

### What broke

The first carousel looked horrible, and I said so. The text was tiny. There was nothing to look at. Then text and diagrams were squeezed onto the same slide until neither could breathe. What finally held is almost embarrassingly plain: text slides carry the argument, and a picture slide follows only where seeing is faster than reading. Each slide has to survive at about a quarter of its size, because that is how it appears in a feed.

### Then the posting

Buffer needs a public web address for every file. My computer, it turns out, is not the internet. A temporary tunnel never became reachable and then rate limited me for trying. A Drive connector was not signed in. The working answer was less clever: put the files in a folder on my own website, create the posts, wait until every one has been sent, then delete the files.

Buffer's posting schedule could not be edited through the connector either, so the pipeline picks the times itself. The starting windows come from published best-time studies, not from my audience, which has not yet submitted its findings. They sit in a config file where I can change them: one post a day per channel, never more than five.

### Two dates became one

At first there was a date for publishing and another for posting. They were always tied, because the post needs the article to be live. Now one date approves both, and `post: skip` keeps a note on the website only.

The agents never set that date or tick a check. As of 2 December, 25 tests cover the rest. Videos are still made and posted by hand.

### What is left

Building this removed nearly every step between having an idea and publishing it. It did nothing about having the idea. That step has no connector, no config file and no test suite, and it was probably the real job all along.

Anyway, back to building.
