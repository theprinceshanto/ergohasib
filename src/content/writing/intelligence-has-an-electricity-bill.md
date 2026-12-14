---
title: "Intelligence has an electricity bill"
description: "What actually powers AI: chips, data, software, deployment and a very physical layer underneath, and what that says about our own intelligence."
date: 2026-12-09
arm: ai-ml
series: existential-debugging
type: note
lang: en
---

We keep artificial intelligence in "the cloud". It is a poetic name for something rather industrial: minerals pulled from the ground, enormous data centres, power stations and systems to keep the machines cool. All of that together is called AI infrastructure. Start with the machinery.

### Compute: the machinery

Training a model means performing a vast number of mathematical operations. GPUs, TPUs and other specialised accelerators are built to do many of them at the same time.

Which means we turned sand into silicon, silicon into chips, and we now use those chips to ask how to turn sand into silicon. Human civilisation is fascinating. But chips alone know nothing.

### Data: the raw material

Powerful hardware does not make a system intelligent on its own. It needs data worth learning from, and that data has to be collected, stored, cleaned, processed and delivered to the model.

Training an advanced model on bad data is like teaching the world's brightest student from the wrong textbook. They will become very good at giving wrong answers. And a pile of chips and data still has to be made to cooperate.

### Software: the coordination

CUDA, PyTorch, TensorFlow, distributed computing systems and orchestration tools sit between the hardware and the model. Thousands of GPUs are useless unless they can be made to work together. Anyone who has done a group project knows how hard that coordination problem is. Then the answers have to arrive somewhere.

### Deployment: keeping it running

Training a model is not the end. It has to be deployed, answer requests, keep latency low, be monitored and have its running costs controlled. That is the territory of model serving, inference infrastructure and MLOps.

A model can be brilliant in the laboratory, but if an answer takes three minutes in production, the user may have started thinking for themselves by then. Terrifying. And all of it runs on something physical.

### The physical layer

Underneath everything: data centres, networking, electricity and cooling. We talk about AI as though it were a purely abstract, digital thing. It depends on electricity, minerals, machinery, human labour and, in many data centres, water.

Intelligence may be artificial. The electricity bill is entirely real. It is not only machines that need infrastructure.

### An observation about us

Human intelligence does not exist alone either. Behind our ability to think are food, sleep, education, language, a social environment and thousands of years of accumulated knowledge. We are proud of individual intelligence and rarely think about the infrastructure that makes it possible.

In trying to make machines intelligent, we are discovering how large a system intelligence needs. And in thinking of ourselves as intelligent, we forget the same system around us.

Perhaps intelligence is not just a property of an individual. Perhaps it is an achievement of an entire ecosystem.

Anyway, back to building.
