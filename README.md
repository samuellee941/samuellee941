# Research Interests/Efforts

I’m motivated to understand the capability/expressivity a well-trained language model “guarantees” per their composition, through an understanding and application of tools from learning dynamics theory and mechanistic interpretability disciplines.

## Ongoing Projects

**Architecture Composition and Implied Specialisation in Toy Language Models**
- This experiment-stream is motivated by the intuition that different components enable different capabilities for a model’s expressivity (ie. based on what it inputs and what it “needs to output”, different components excel at different tasks) [Dong et al 2025], [Dissecting Attention and MLP Roles: A Study of Domain Specialisation in LLMs 2026]. I want to investigate how a component’s “comparative advantages”, in terms of capabilities, can be inferred by its structure (ie. feed forward vs. sparse MoE vs. MQA) and, thus, based on the expressive requirements of language modelling, the optimal composition of components.

**A Deep Dive into Applied Transformations to the Residual Stream**
- In light of recent progress in representations of the residual stream (deepseek’s mHC [Xie et al 2026]), I seek to understand what information the residual stream carries (and deposits to the logit weights), and how each transformer layer uses information from the residual stream at t-1, and contributes to the further progress of the residual stream. Specifically, I have three approaches in mind: first, to observe the similarities and differences in the directions of logit-weights vs transformer-layer weights. I hypothesise that similar directions will be next-token informative ones, while directions found only in the transformer-layer weights will be signalling directions. Second, I want to compare the progress of words through layers by pre-maturely outputting them through logit-weights. Uncertain about where to go from here. Third, I hypothesise that “causally invariant” words may initialise differently (different embeddings), but will result in similar pre-logit residual stream directions. I want to compare two “causally invariant” human words in-context (ie. fantastic vs amazing), and observe how transformer-contributions to the residual stream make little tweaks such that they converge to the same deposit directions. For all of these probes, it may also be worthwhile to observe networks of different depth, as I infer depth may affect which transformation capabilities are possible/worthwhile and thus demonstrated.

## Past Projects:

**A Transformer LM from Scratch**

## Other things I’m interested in pursuing in the future:

1. Applying a game theory framework to LM components (and inferable learning-"guaranteed" capabilities)
2. Kernel work
3. Post-training
4. Scaled experiments
<!--
**samuellee941/samuellee941** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
