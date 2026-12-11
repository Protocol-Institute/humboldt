# Where Decisions End and Generation Begins: Discriminative Decision Primitives for Medical Agents

**Source:** cs.MA updates on arXiv.org
**URL:** https://arxiv.org/abs/2612.11744
**Date:** 2026-12-09
**Relevance:** Directly addresses L-012 (Intervention-Layer Displacement) and L-016 (Normative Intervention Algorithmic Retraining Effect) by examining how decision primitives vs. generative processes create different intervention surfaces and training dynamics in autonomous medical agents.

## Summary

arXiv:2612.11744v1 Announce Type: cross 
Abstract: Agents built on large language models (LLMs) handle almost every intermediate step by generating text, even when the step only requires a choice among a few options, such as which tool to call, whether the evidence suffices, or whether a drafted action is safe. Each such step pays for the generation and then parses the text back into a choice. We argue that steps of this kind are low-entropy decisions that one model can serve by scoring a list of options supplied at call time and returning a probability for each. We test this in medicine, wher
