# etymlens

# The Abnihilisation of the Etym 

### Individuation, superposition and concealment in Wake-trained language models

> *"two thinks at a time"* — Finnegans Wake

**Draft:** v2, 2026-10-14 |
**Repo:** `etymlens`
**Depends on:** the wake2vec model lineup. **Requires no new training.**

1.	Reference: Hu, J., Lepori, M. A., & Franke, M. (2025). Signatures of human-like processing in Transformer forward passes. arXiv preprint arXiv:2504.14107. Retrieved from https://arxiv.org/abs/2504.14107

---

## 1. The question

Every word in the Wake lexicon exists twice inside a wake2vec model:

- an **etymological reading**: the base tokenizer's decomposition into roots it already knew;
- an **injected reading**: a whole-form row created *ab nihilo* by spherical initialisation and trained in P1.

These are competing hypotheses about the same string, resident in one model. The dissertation asks what competition does to them, and whether the model's output tells you.

Joyce names the outcomes. *"The abnihilisation of the etym"* is collapse onto the whole form. **Suspension** — meaning held recoverable rather than abolished — is the maintained alternative. *"A collideorscape!"* is the case where the ordering keeps changing.

---

## 2. What the layer trace can see that the output cannot

**Four internal outcomes.**

| | description |
|---|---|
| **collapse to etym** | subword reading dominates throughout; the injected row never enters computation |
| **collapse to injected** | abnihilisation proper |
| **maintained superposition** | both stay live across depth; neither is suppressed |
| **displacement** | neither; the representation leaves the span of both readings |

**Three output modes**, which do not map onto those one-to-one.

| output | layer signature |
|---|---|
| **settled** | emitted token's rank climbs steadily with depth; margin widens |
| **compromise** | both candidates elevated mid-stack; output lands between them or on the more frequent one. Readout averaged what computation held |
| **concealment** | **the emitted token has no history** — low rank throughout, appearing only in the final layer or two |

The third is the important one and gives its own measure: **readout escape**, the rank trajectory of the token actually emitted. A computed answer climbs through the stack. A confabulated one materialises at readout, because the head had to produce something from a state that had not resolved.

The canonical instance already exists in the project record. Llama 3.2-1B, given the Wake's opening clause, attributed it to "William Butler Yearduff" and continued in Victorian elegy — fluent, confident, and concealing that nothing had resolved. Two-thirds of a real poet's name with the surname collapsed into a portmanteau. The output is almost uninformative about the internal state.



A model trained on Wakean portmanteaux might have two routes available for the same string: the decomposition inherited from its base tokenizer and the injected whole-form representation. If one route dominated, the result could be described as a collapse. If both remained active, perhaps the model was maintaining a kind of superposition. And if the generated token appeared only at the final stages of the forward pass, with no convincing history in the preceding layers, the output might conceal the fact that the internal competition had never resolved cleanly.

The emitted token has no history.

v1 asked *which reading wins, and at what depth*. It defined `abnihilisation depth` as the layer where the injected whole-form reading overtakes the etymological one, and treated non-resolution as a null.

That framing assumes resolution is the outcome of interest. For Joyce it is the opposite. A portmanteau asks the reader to entertain several possibilities at once, **sometimes without permitting a settlement**. If the competition is the point, then holding is the phenomenon and collapse is the failure — in either direction. Collapsing onto the injected row is not success; it is a different way of settling.

**Two further points reshaped v2.**

The model is nonetheless *under pressure to settle*, because it must emit a token. So the output is a lossy and actively misleading readout: it can present as settled while the internals held, present a compromise, or present fluent nonsense that conceals that nothing resolved. The output cannot be used as evidence about the internal state, which is the argument for the method rather than an inconvenience to it.

And the deepest reframing: **does interference destroy the etym, or is interference what makes it visible in the first place?** In an uncontested context the subword reading is not a reading at all; it is simply the processing, invisible as such. It may become separable — an *etym*, a thing that could have been otherwise — only when something contests it. v2 takes this as RQ1 rather than as a remark.
