---
title: "AI: from prediction to action"
description: "Predictive, generative and agentic AI, explained by what each one does, and the question none of them settles."
date: 2026-12-01
arm: ai-ml
series: existential-debugging
type: note
lang: en
---

First we taught machines to estimate what might happen. Then we taught them what could be made. Now we are teaching them how to get on and do things.

Humanity, meanwhile, has yet to decide what to eat for lunch on Friday.

One useful way to sort modern AI is by what it does: it predicts, it generates, or it acts. Start with the guess.

### Predictive AI: what is likely?

Predictive AI finds patterns in data and uses them to classify something, estimate a value or flag what looks unusual. A bank scores a transaction as suspicious or not. A streaming service estimates which film you might watch next.

In the common supervised case, a model is shown many past examples together with their outcomes, and adjusts itself until its estimates are close to those outcomes. Anomaly detection often works without labelled outcomes: it learns what usual looks like and measures the distance from it.

In short, it studies past behaviour to make a guess about future behaviour. Much like relatives, except that it looks at some data first.

The limit: the output is an estimate, not a fact. It can raise false alarms, miss real ones and get worse when the world stops resembling the data it learned from. A guess, however, makes nothing.

### Generative AI: what could be made?

Generative AI uses learned patterns to produce new content: text, images, code, music and video.

It has not left prediction behind. A large language model writes by repeatedly predicting a likely next token, a word or part of a word, given everything before it. Do that many times and you have a paragraph.

A predictive model might estimate whether your book will sell. A generative model can help you write it. Whether anyone reads it remains an existential crisis.

The limit: fluent is not the same as true. A generated answer can sound certain and be wrong, and generated code can look reasonable and fail. And both still wait for someone to ask.

### Agentic AI: what should be done next?

With an agentic system you can hand over an objective rather than ask a single question.

Suppose you want to build a software product. A generative model can write some of the code. A capable agentic system can break the work into tasks, use tools, write the code, run the tests, read the results and choose its next step.

The mechanism is a loop: decide on an action, carry it out with a tool, observe what happened, decide again. The loop ends when the goal appears to be met or a limit is reached. All of this happens within the capabilities, permissions and constraints the system has been given.

The limit: mistakes can build on each other across many steps, and passing a test shows only that the test passed. Permissions, checks and human review still matter.

### Not three separate boxes

These are not strict stages, and the newer kinds have not replaced the older one. Agentic systems commonly use a generative model to decide what to do, and may call a predictive model as one of their tools. Real products often combine all three. Which leaves a question none of them answers.

### The question left over

Predictive AI helps us understand what may happen. Generative AI helps us give form to what we imagine. Agentic AI helps us carry out what we intend.

None of that tells us what we ought to intend.

We are building machines that are increasingly good at working towards a goal, while spending a large part of our own lives trying to work out what the goal should be. Perhaps the hardest problem in intelligence is not achieving an objective. It is choosing one.

Anyway, back to building.
