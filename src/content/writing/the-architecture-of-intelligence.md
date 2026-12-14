---
title: "The architecture of intelligence"
description: "How different machine learning models are built, from decision trees to transformers, and the invisible architecture behind how we see the world."
date: 2026-12-13
arm: ai-ml
series: existential-debugging
type: essay
lang: en
---

Not every intelligent machine is built the same way. Some models try to understand the world through mathematical equations. Some build decision trees. Some remember what came before. Some learn which information deserves attention. That last ability would be welcome in people too, especially in me.

So this is not about what a model learns, but about how its internal structure is built to learn it.

### Classical models

Machine learning existed long before deep learning became popular. Linear regression, logistic regression, decision trees, support vector machines and k-nearest neighbours are all classical approaches.

Linear regression predicts from a mathematical relationship. A decision tree decides through a sequence of conditions. A random forest combines the predictions of many trees. K-nearest neighbours predicts by looking at nearby data points, a bit like someone who checks what five people around them are doing before deciding. Machine learning at least has a mathematical method for choosing the neighbours. Then the brain got borrowed.

### Artificial neural networks

Neural networks are loosely inspired by biological nervous systems. They have interconnected artificial neurons that process information through mathematical operations, usually arranged as an input layer, hidden layers and an output layer. During training the network adjusts its weights to reduce prediction error. Using many layers to learn complex representations is where deep learning comes from.

We started building a kind of intelligence inspired by the brain before fully understanding the brain. Classic human behaviour. One of the first things it learned to do was look.

### CNNs: spatial patterns

A convolutional neural network is especially good at spatial patterns. It uses small learnable filters to extract features from different parts of an image. Early layers can detect edges and textures, and later layers learn shapes and objects. CNNs are widely used in image classification, object detection and medical imaging.

When we look at a picture we say "beautiful". A CNN turns it into feature maps. Romance was never part of the architecture. But pictures are only one kind of data. Some data needs what came before.

### RNNs: sequence

Some data cannot be understood from the present alone; you need what came before. Language, time series and music are examples. A recurrent neural network carries a representation of earlier steps into the next one. A plain RNN can struggle with long-range dependencies, which led to LSTM and GRU, designed with mechanisms to control what to keep and what to discard.

It would be nice if humans had that feature too, particularly at three in the morning when an embarrassing moment from ten years ago comes back. Remembering is one thing. Knowing what deserves attention is another.

### Transformers: what deserves attention

The Transformer's key mechanism is attention. It works out how relevant each part of a sequence is to the part being processed. The meaning of a word in a sentence often depends on the other words around it, and attention lets the model learn those relationships. GPT, BERT and many modern large language models are built on this architecture.

It is one of the most important ideas behind modern AI. Meanwhile many of us feel that holding our own attention has become harder. We are engineering the very thing we feel we are losing. And the family keeps growing.

### Other specialised architectures

Graph neural networks work with connected entities and their relationships. Autoencoders learn a compressed representation of data and try to reconstruct it. In a generative adversarial network, or GAN, a generator creates samples while a discriminator tries to tell real from generated ones, and the two improve by competing. One builds something, the other looks for faults: much like a developer and a QA engineer. With this many options, how do you choose?

### Choosing for the problem

For an ML engineer the important question is not which model is most powerful, but which architecture suits this problem.

- Tabular data: gradient-boosted trees such as XGBoost are often a strong starting point.
- Images: a CNN or a vision transformer.
- Sequences: RNN, LSTM or Transformer.
- Relationships between things: a graph neural network.

Using the biggest network for every problem is not engineering. It is computationally expensive enthusiasm. And none of these is a box of its own.

### Not one list, four views

An AI system can be described in several ways at once. A GPT-style language model is generative AI by function, trained with self-supervised learning, a generative model by approach, and a Transformer by architecture. These are not competing categories; they describe different aspects of the same system.

A note on terms: strictly, GANs and diffusion models are generative frameworks, not single architectures. They can be built with CNNs, Transformers and other parts. Underneath all of them sits one idea.

### The architecture we do not inspect

A model's capacity to learn is shaped by its structure. A CNN suits spatial structure, an RNN sequence, a GNN relationships, a Transformer context. In machine learning this is called inductive bias: every model arrives with built-in assumptions about what to look for.

The same may be true of us. Our upbringing, education, culture and experiences build an invisible architecture for how we think. One world looks like patterns to a mathematician, problems and opportunities to an entrepreneur, and emotions and possibilities to an artist. The world is the same. The architecture for interpreting it differs.

This is an analogy, not a claim that the mind works exactly like a computing system. But in machine learning we can inspect a model's architecture, test its limits and change it. Our own, we probably experiment with least.

Perhaps we do not perceive reality exactly as it is. Perhaps we perceive it through the architecture of our own intelligence.

Anyway, back to building.
