# M01-L01 — How Large Language Models Actually Work

Status: in progress. Prerequisites: basic familiarity with text and software; prior knowledge to be assessed.

## Objective

Explain how a text-generating language model produces a response one token at a time.

## Intuition

A language model learns statistical patterns from training data. At inference time, a typical autoregressive model predicts a distribution over possible next tokens from the available context. A decoding method selects a token, which is appended to the context for the next step. Tokens can be words, word pieces or other text units.

```text
Input context → next-token probabilities → select token
      ↑                                    |
      └──────── append selected token ─────┘
```

For example, given “The capital of France is”, a plausible next token represents “Paris”. The model can continue until a stopping condition or output limit is reached. Plausibility does not guarantee factual correctness.

## Key terms and common mistakes

- **Inference** means using a trained model to produce predictions.
- **Autoregressive** means generation conditions on earlier tokens.
- A token is not necessarily a whole word.
- A fluent answer can be incorrect. Verify important claims against trusted sources.

## Trade-off

A model can generate flexible language, but exact lookups or calculations may be better handled by deterministic code or a database.

## Recall

Explain what happens after the model selects one token. Why might a fluent response still be wrong?

## Revision summary

Context → predict → select → append → repeat. Further technical detail and exercises will follow after recall is assessed.
