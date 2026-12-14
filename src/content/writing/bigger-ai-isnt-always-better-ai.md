---
title: "Bigger AI isn't always better AI"
description: "Modality, model scale and where a model runs, and why intelligence may be the art of knowing what is enough."
date: 2026-12-14
arm: ai-ml
series: existential-debugging
type: note
lang: en
---

Machines have sensory limits too. Some can read but not see. Some can see but not hear. Some can see, hear and process language all at once. We are slowly giving machines more ways to perceive the world, and then we use that sophisticated intelligence to ask for "an aesthetic caption for this picture". Human ambition is fascinating.

This time, two more ways of understanding a model: modality and deployment scale. One decides what kind of information a model can process. The other tells us where it can run and what computing resources it needs.

### Modality: unimodal models

In machine learning, modality is the type of information: text, image, audio, video or structured data. A model that works mainly with one modality is unimodal. A text model processes language, an image classifier analyses pictures, an audio classifier recognises sounds. Each has one window onto the world, like a specialist who is superb in their subject and an ordinary citizen outside their department. Now combine the windows.

### Multimodal models

A multimodal model can process several modalities and learn the relationships between them. Show it a picture and ask "what is happening here?" and it has to handle visual information and language together. Some models can listen to audio, watch video and follow a text instruction in the same response. The supported inputs and outputs depend on the model.

The challenge is connecting different kinds of information meaningfully. A picture of a cat, the sound of a cat and the word "cat" are three different representations that point at the same thing. That is natural for us. For a machine it is an engineering problem. Humans sometimes struggle to understand each other even in the same language, so whether multimodal intelligence solves that is not yet clear. The next question is how big all this has to be.

### Scale: large models

A large model can have a huge number of parameters and need a great deal of data, computing power and infrastructure to train. Many foundation models and large language models belong here. Their advantage is breadth: one model can handle many complex tasks. But capability comes with computational cost. Running a very large model can need powerful GPUs, plenty of memory and sometimes distributed infrastructure. A small industrial operation may be running behind one answer.

And the question being answered might be "what should I reply to my ex's story?" Somewhere, a GPU is questioning its existence. Which raises an awkward question: does it need to be this big?

### Small and specialised models

At the other end are small language models and lightweight, specialised models. They use fewer resources to do narrower work efficiently. You do not need a billion-parameter model for every problem. If a mobile app only needs to sort documents, a small specialised classifier may be enough. It does not need to know quantum mechanics, Shakespeare or the history of the Roman Empire. It only needs to tell an invoice from a receipt.

Sometimes the most useful thing an intelligence can do is not know what it does not need, or at least not spend electricity on it. Size is one question. Where the model runs is another.

### Where the model runs

- **Cloud:** the model runs on a remote server. The device sends a request and receives a response. You get powerful hardware and central management.
- **Edge:** the model runs close to the data source, on a nearby device or local system.
- **On-device:** the model runs directly on a phone, laptop, camera or embedded device. In many cases this reduces latency, improves privacy and works without an internet connection, within the limits of the device's memory, battery and processing power.

Techniques such as quantisation, pruning and knowledge distillation help a model fit those limits by keeping as much capability as possible while using fewer resources. Hybrid setups can combine local processing with cloud inference.

Engineering is largely about building effective solutions within constraints. Like life, except in engineering you can at least measure memory usage. Size and location are easy to confuse.

### Size and location are different questions

Model size and deployment environment are related but not interchangeable. Small models can run in the cloud, some large models can run locally, and a multimodal model does not have to be large. There is also no universally accepted parameter count that separates small from large. And a bigger model does not guarantee better performance on a specific task. So how does a builder actually choose?

### The builder's view

Suppose I am building an AI productivity app. I have to decide whether it only processes text or must also understand images and audio. Whether a general-purpose model is needed or a specialised one will do. Whether it runs in the cloud or on the user's device. Cloud flexibility, on-device privacy, inference cost, latency and accuracy all trade off against each other.

The biggest model is not automatically the best decision. If the user only wants to classify a document, there is no need to hire a digital philosopher. The goal is to solve the problem, not to impress the GPU. Which leaves a question about us.

### What we can take in, and what we can understand

Modality determines what kind of information a model can take in. Its computing resources limit how complex the processing can be. We, too, perceive the world through limited senses, experiences and cognitive abilities. We do not experience all of reality, only the part we are able to.

But does taking in more information mean understanding more? Does knowing more mean deciding better? I have several hundred PDFs on my laptop. The biggest bottleneck in my intellectual development right now is not storage capacity.

Perhaps the value of intelligence is not set only by how much information it can process or how large its computing capacity is, but by how much meaningful work it can do with limited resources. Perhaps intelligence is also the art of knowing what is enough.

Anyway, back to building.
