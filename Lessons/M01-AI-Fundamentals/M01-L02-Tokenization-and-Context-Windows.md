# M01-L02 — Tokenization and Context Windows

Status: completed. Prerequisite: M01-L01. This guide explains how text becomes model input and how applications manage finite context.

## Learning objectives

- Explain encoding, decoding and token IDs.
- Distinguish token lookup, contextualization and pooling.
- Calculate an output budget and choose a safe way to reduce oversized input.

## Tokenization intuition

A tokenizer is software that maps text into vocabulary IDs. A token may include a word, part of a word, punctuation or whitespace. Different tokenizers can split the same sentence differently. IDs identify entries in a vocabulary and numerical closeness does not imply semantic similarity.

![Text encoded into illustrative token IDs](assets/tokenization-encoding.png)

Encoding maps text to IDs. Decoding maps IDs back to text. The diagram uses illustrative IDs and boundaries. Use the tokenizer compatible with the model when counting tokens.

## From token IDs to text representations

![Embedding lookup, transformer layers and pooling](assets/embedding-three-stages.png)

1. **Embedding layer** looks up a learned vector for each ID in a weight matrix. The same ID selects the same initial row in that matrix.
2. **Transformer layers** use attention and other operations to compute contextualized representations. The surrounding tokens influence the result, within the model's attention rules.
3. **Pooling** combines token representations into a text-level vector in many text embedding models. Mean pooling averages selected token vectors. Some models use a designated token representation instead.

For example, “I deposited money at the bank” and “I sat beside the river bank” contain the same word. The financial and geographical surroundings can produce different contextualized representations. These vectors are computed for the current input. An application may store the final text vector for retrieval.

A generative LLM usually predicts the next token from contextual representations and need not pool them into a single text vector.

![Tokenizer and embedding layer responsibilities](assets/tokenizer-embedding-layer.png)

## Context windows and budgeting

A context window limits the token sequence a model can consider. For a simplified service with a combined input/output limit, subtract all input tokens from the combined limit, then apply the separate output cap if one exists. System instructions and message formatting can count as input. Actual model and service limits vary.

Worked example: with a 16,000-token combined limit, 13,000 input tokens and a 2,000-token output cap, the remaining combined budget is 3,000. The maximum output is min(3000, 2000) = 2,000 tokens.

## Practical exercise

This dependency-free Python example calculates the simplified output budget. Run it with Python 3.

~~~python
def available_output(context_limit, input_tokens, output_cap):
    return max(0, min(context_limit - input_tokens, output_cap))

print(available_output(16000, 13000, 2000))
~~~

Expected output is 2000. Change the input to 15,000 and predict the result. A real service may reject oversized input instead of accepting a zero output budget.

## Handling oversized input

For a long support conversation, retain the current issue and recent messages, summarize important earlier facts and preserve critical instructions. Update summaries when facts change. For documents, retrieve relevant passages with source references. Summaries and retrieval can omit important details, so validate critical facts against the original record.

## Production considerations and trade-offs

Tokenization affects capacity, latency and often API cost. Count actual tokens using compatible tooling. A larger window can fit more material, but processing it may cost more. Summarization saves space while risking omissions. Retrieval can target relevant material while risking missed evidence. Protect sensitive conversation data and avoid sending unnecessary records.

## Common mistakes

- A word is not always one token.
- Token IDs are vocabulary indices, not semantic vectors.
- The embedding layer looks up initial vectors. Transformer layers contextualize them.
- A larger model does not automatically have a larger context window.

## Interview practice

- Why can two tokenizers produce different counts for identical text?
- How does a contextualized vector differ from an initial embedding?
- How would you preserve important details when a conversation exceeds the context budget?

## Revision summary

Encode text into IDs, look up initial vectors, contextualize with transformer layers and pool when a text-level vector is needed. Budget input and output against the applicable limits. Keep evidence and recent facts when reducing context.

<details>
<summary>Original lesson and assessment record</summary>

# M01-L02 — Tokenization and Context Windows

Status: completed. Prerequisite: M01-L01 completed.

## Objective

Explain how a tokenizer encodes text into token IDs and decodes IDs back into text. Later in this lesson, apply token counts to context-window budgeting.

## Concept 1 — Encoding and decoding

A tokenizer maps text into units from a vocabulary and represents them as integer IDs. A token can include a word, word part, punctuation or whitespace. IDs identify vocabulary entries and are not measures of meaning. The model processes the IDs through learned representations.

![Text is encoded by a tokenizer into numeric token IDs](assets/tokenization-encoding.png)

The diagram uses invented IDs and an illustrative split. Real token boundaries and IDs depend on the tokenizer. Decoding converts a sequence of IDs back to text.

## Why this matters

An application should use the tokenizer associated with its model when estimating input length. Different tokenizers may split the same text differently.

## Recall check

If two tokenizers split the same sentence differently, can they produce different token counts? Explain why.

## Revision summary

Encoding maps text to IDs. Decoding maps IDs to text. Token boundaries depend on the tokenizer.

Further concepts and assessment are pending.

## Concept 1 assessment

The learner correctly explained that different tokenizers can split the same text differently, producing different token counts. Encoding and token-count understanding is demonstrated.

Next: context-window budgeting.

## Tokenizer versus embedding layer

A tokenizer is software that encodes text into vocabulary IDs using its vocabulary and tokenization rules. It is usually distributed with the model and used as preprocessing. Some libraries bundle both in one interface.

The **embedding layer** maps each token ID to a learned vector by looking up a row in a learned weight matrix. Later model layers process these vectors in context. A **text embedding model** can additionally pool or otherwise transform token representations into a vector for an entire passage. The exact architecture varies.

![Text, tokenizer IDs, embedding lookup and contextual model layers](assets/tokenizer-embedding-layer.png)

For illustration, IDs [101, 204] could select rows 101 and 204 of an embedding matrix. The IDs themselves are indices, and their numeric proximity has no semantic significance. The vectors are learned during training.

### Check

Which component assigns vocabulary IDs, and which component looks up learned vectors?

## Contextualization and pooling

In a transformer-based text embedding model, attention and other transformer operations compute contextualized token vectors from the available surrounding tokens. For example, “bank” in “I deposited money at the bank” can have a different contextualized vector from “bank” in “I sat beside the river bank.” The model computes these representations during inference. An application may choose to store the final passage vector for retrieval.

Pooling can combine token representations into a single text vector. The pooling method and the available context depend on the model.

Assessment: The learner correctly connected the meaning of “bank” to surrounding financial or river-related words. Clarified that contextualized vectors are computed for the current input and need not be stored.

## Mental model — Three stages of text embedding

![Three stages: embedding lookup, transformer contextualization and pooling](assets/embedding-three-stages.png)

1. **Embedding layer** — Looks up an initial learned vector for each token ID. The same ID uses the same lookup row.
2. **Transformer layers** — Use attention and other operations to compute contextualized token vectors. “Bank” can take on different contextual representations in financial and river sentences.
3. **Pooling** — Combines token representations into a text-level vector. Mean pooling and selecting a designated token representation are common approaches. The model determines the method.

This is a simplified text embedding architecture. A generative LLM need not pool tokens into a single text vector to generate its next token. IDs in the diagram are illustrative.

Interview practice: Why can the same token have different contextualized vectors in two sentences?

## Concept 2 — Context-window budgeting

A context window limits the tokens a model can consider in a sequence. For a simplified service with a combined input/output limit, input and generated tokens share the budget. System instructions and other messages can count toward input. A service may also impose a separate output limit.

For example, with a 16,000-token combined limit and 11,000 total input tokens, at most 5,000 tokens remain for output before any separate output cap.

Practice: With a combined limit of 16,000 tokens, 13,000 input tokens and a separate output cap of 2,000 tokens, what is the maximum output length?

### Context-window feedback

The learner recognized that model design and training influence context capacity. Supported lengths also depend on positional mechanisms and serving configuration. Parameter count or general performance alone does not determine the context window. The exercise remains open: apply both the remaining combined budget and the separate output cap, taking the smaller value.

### Budgeting assessment

The learner correctly answered 2,000 tokens. The remaining combined budget is 16,000 − 13,000 = 3,000, and the separate output cap limits generation to 2,000.

## Concept 3 — When input is too long

An application can shorten history, summarize material or retrieve relevant passages before sending input. Each choice can lose important information. Keep instructions and evidence needed for the task, and reserve output capacity.

Practice: A support conversation is too long for the model's context window. How could the application reduce input while preserving the customer's current issue?

## Completion and revision

The learner proposed retaining key conversation facts and passing a summary with the current prompt. Keep recent messages and critical instructions available, update the summary as facts change, and verify important details against the original record when needed. Summaries can omit or distort information.

The learner demonstrated context budgeting and the main tokenization concepts. Continue to M01-L03 for attention and transformers.

Anki: [M01-L02-Anki-Cards.csv](../../Flashcards/M01-L02-Anki-Cards.csv). Import as Basic with columns mapped to Front, Back and Tags.

</details>
