---
title: "Discriminative vs. generative AI"
description: "Two ways a model can approach the same data, recognising what exists or learning how it could be made, and why intelligence probably needs both."
date: 2026-12-12
arm: ai-ml
series: existential-debugging
type: note
lang: en
---

There is an interesting way to think about machine intelligence. Some models learn which thing is which. Others learn how a thing could be made.

The first will look at a drawing and say it is a cat. The second will draw a cat itself. And if you draw as badly as I do, the first model may spend a while in an existential crisis.

Seen this way, machine learning models take broadly two approaches: discriminative and generative. Start with the one that judges.

### Discriminative models: learning to distinguish

A discriminative model mostly learns the relationship between an input and a target output. Suppose I build a spam filter. I have thousands of emails, each labelled spam or not spam. The model learns the patterns that separate the two kinds. It does not need to learn how emails are written. It only needs to know which category a given email belongs to.

In probability terms, many discriminative models try to learn P(Y|X): given an input X, how likely is output Y? Others learn a decision boundary directly, without estimating probabilities. Logistic regression, support vector machines, random forests and XGBoost are familiar examples, and an encoder such as BERT can be adapted for classification as well.

It is a little like a film critic. You do not have to be able to make a film to judge whether it is good. The world does not lack that particular kind of expertise. But judging is only half of it.

### Generative models: learning to create

A generative model takes a different approach. It does not only learn to tell categories apart. It tries to learn how the data is distributed, its underlying patterns and structure. Mathematically, it may work with P(X), with P(X,Y), or, for conditional generation, with P(X|Y).

Train one on countless pictures of cats and it learns their statistical patterns. It can then generate a new picture from the learned distribution: a cat that never existed. An animal with no parents, no childhood and no existential crisis. Just a probability distribution. What a life.

Large language models, diffusion models and variational autoencoders are well-known generative models. Same data, then, and two very different questions.

### Same data, different question

|  | Discriminative | Generative |
|---|---|---|
| Core objective | Predict or distinguish | Model the data distribution |
| Typical maths | P(Y\|X), or direct prediction | P(X), P(X,Y), P(X\|Y) |
| Learns | Input-to-output relationships | The structure of the data |
| Typical output | A class, score or number | New samples, or a distribution estimate |
| Example task | Detect fraudulent transactions | Generate synthetic transaction data |

Bayes' theorem links the two: P(Y|X) = P(X|Y)P(Y) / P(X). This is why a generative model that has learned the right distributions can also classify. So is the split even clean?

### Not a clean split

The line is about what a model models, not only what it outputs. Generative models can classify, and discriminative models can do regression. Not every discriminative model estimates probabilities: a standard SVM learns a boundary. And a model such as BERT is a self-supervised pretrained encoder that can be adapted to discriminative tasks, not a discriminative model in every use. Which one, then, for which job?

### Which one for which job

Say I am adding an AI feature to an online shop. To detect whether a customer review is positive or negative, a discriminative approach works. To write a personalised reply to that review, a generative approach does. One helps me understand what the customer said. The other helps me decide what to say back. Why a customer wrote "Excellent product" and gave one star out of five may need a few more years of research. Humans, usually, do both at once.

### Two sides of intelligence

Human intelligence has both abilities. We observe the world, find patterns, tell things apart and make decisions. We can also imagine things that do not yet exist: a new technology, a story, a product, a different future.

There is tension between them. If we could only analyse reality, we would understand the world well, but have little chance of changing it. If we only imagined without understanding reality, we would produce wonderful ideas with no connection to the world. Rather like some of the unfinished projects in my browser.

Imagination without discrimination is delusion. Discrimination without imagination is merely observation. Perhaps intelligence needs both.

Anyway, back to building.
