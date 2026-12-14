---
title: "Four ways to teach a machine"
description: "Supervised, unsupervised, self-supervised and reinforcement learning, and what the incentives shaping a model say about the ones shaping us."
date: 2026-12-11
arm: ai-ml
series: existential-debugging
type: note
lang: en
---

The way we teach machines has odd similarities to the way we teach people. Sometimes you give the answer. Sometimes you let them work it out. Sometimes you make them set their own questions. And sometimes you tempt them with a reward. Humanity did not need artificial intelligence to discover that last one.

Here are four learning paradigms. Start with the teacher.

### Supervised learning: learning from examples

In supervised learning, the model gets data together with the expected output, called a label. To tell cats from dogs, you show it thousands of pictures and say which is which. The model predicts, compares its prediction with the right answer, and updates its parameters from the mistake. Eventually it can predict on pictures it has never seen.

It is used for classification, house price prediction, spam detection and more. Rather like formal education, with one difference: in machine learning we take care that the model does not simply memorise the answers to the exam. But what if nobody has the answers?

### Unsupervised learning: discovering structure

In unsupervised learning, the data comes with no labels. Say an online shop has purchasing data on thousands of customers, but nobody knows who is budget-conscious, who buys on impulse, and who leaves things in the basket and gets on with life. Methods such as clustering and dimensionality reduction can find similarity, groups and underlying structure.

It resembles arriving in a new social setting and watching how people behave. Nobody tells you how many kinds of people there are, so you find the patterns yourself. Though the patterns you find and reality are not always the same thing. What if the data could supply its own answers?

### Self-supervised learning: learning from the data itself

Here nobody has to label each data point. The learning signal comes from the data. Take the sentence "I stayed up late last night writing code…". Ask the model to predict the next token, a word or part of a word. The answer is already in the original text, so it can learn the patterns and representations of language by predicting across huge amounts of text. Many large language models are pretrained this way, using next-token prediction.

The question and the answer are in the book. Humanity spent thousands of years writing books, and we used a great deal of that text to build a machine we now ask for summaries, because there is no time to read the whole book. Civilisation is progressing. One way of learning is still missing: learning from what happens next.

### Reinforcement learning: learning from consequences

In reinforcement learning, an agent interacts with an environment. It takes actions, receives rewards as consequences, and learns a strategy, called a policy, that maximises its reward over the long run. A game-playing agent may be rewarded for good moves and penalised for bad ones. Nobody tells it what to do in every situation; it learns from interaction and feedback.

The catch is the reward function. If it is badly designed, the agent can learn behaviour that increases the reward without achieving what we actually wanted. If a social media system's only objective is engagement, keeping people on the screen can matter more than people doing well. Objective achieved. Humanity mildly inconvenienced. And the four do not stay in separate boxes.

### These are not separate boxes

The four paradigms overlap. Self-supervised learning is often seen as a form of unsupervised learning that builds its own training targets. Modern systems also combine several: self-supervised pretraining, supervised fine-tuning and reinforcement learning after training. The comparisons with human learning here are analogies, not claims that people learn exactly as algorithms do. Which makes one comparison hard to avoid.

### The question underneath

Humans learn in all four ways. From teachers. From observing patterns. From chasing their own questions. And from the consequences of their decisions.

Reinforcement learning bothers me a little more than the others, because people also grow up inside reward systems: good results, money, promotions, social approval, likes, followers. We gradually learn what the world rewards. But is the behaviour the world rewards always good for us? Economists have a name for a related idea, Goodhart's law: when a measure becomes a target, it can stop being a good measure.

What a model learns depends heavily on the learning signal it is given. Perhaps people are not so different. So it is worth asking: is what I am learning making me more intelligent, or just better optimised for the reward systems around me?

Perhaps learning is inevitable. But choosing what is worth learning is an entirely different kind of intelligence.

Anyway, back to building.
