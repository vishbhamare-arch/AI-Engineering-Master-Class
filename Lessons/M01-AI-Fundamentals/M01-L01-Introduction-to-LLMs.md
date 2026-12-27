# M01-L01 — How Large Language Models Actually Work

Status: completed. This guide covers the introductory text-generation loop, factual grounding and basic retrieval. Prerequisite: familiarity with text and basic software concepts.

## Learning objectives

- Describe next-token prediction and distinguish inference from training.
- Explain why decoding settings do not guarantee factual accuracy.
- Budget a simple context window and explain the role of retrieval.

## Intuition

Think of a writing assistant continuing a sentence one small unit at a time. At each step a trained autoregressive model scores possible next tokens using the available prefix. A decoding method chooses one, which becomes part of the prefix for the next step. The model can stop at an end token or a configured limit. A token can be a word, a word part or punctuation.

![Prediction and feedback loop](assets/llm-generation-loop.png)

## Technical explanation

During training, the model adjusts its parameters to improve predictions on training examples. During ordinary inference, those parameters remain fixed. The input and generated tokens form a changing context. The model computes scores, often called logits, which can be converted into probabilities. Decoding chooses a token using those scores.

Temperature changes the distribution used for sampling. Top-k and top-p restrict candidate tokens by rank or cumulative probability. Temperature zero often corresponds to greedy selection, subject to the serving implementation. None of these methods checks the truth of a claim.

## Worked example

Given “The capital of France is”, a model may select a token representing “Paris”. The next prediction uses the updated prefix “The capital of France is Paris”. The model does not load a list of all capitals into its context. Learned parameters influence the prediction.

Suppose a model is asked for the price of a product absent from its context and learned knowledge. A plausible number can be wrong even with greedy decoding. An application can retrieve a current price from an authorized product database and show the source.

## Context and retrieval

A simplified combined limit of 8,000 tokens with 6,500 input tokens leaves 1,500 for output, provided there is no tighter output cap or other overhead. Token counts can differ for equal word counts because tokenizers split text differently.

For a long contract, an application can split it into passages, embed them and index their vectors with source references. Embed the question, then use vector search to select candidate passages. The LLM receives the question and selected text to generate an answer. Retrieval can miss the relevant clause, so check the source and measure retrieval quality.

## Practical exercise

Run this dependency-free Python example with Python 3. It models a budget calculation, not a tokenizer.

~~~python
def output_budget(context_limit, input_tokens, output_limit):
    return max(0, min(context_limit - input_tokens, output_limit))

print(output_budget(8000, 6500, 2000))
~~~

Expected output is 1500. Try increasing the input to 7,500 and predict the result first. Real services may count system messages and other overhead and may reject an oversized input.

## Production considerations

Use deterministic database lookups for exact current values when possible. For generated answers, supply relevant evidence, cite sources and evaluate factual accuracy on representative questions. Track input/output tokens, latency and cost. Restrict retrieval to documents the user is authorized to access.

## Common mistakes and trade-offs

- Fluent text can be false. Lower temperature reduces sampling variability and does not establish truth.
- Retrieved passages are candidates and can be irrelevant or incomplete. Exact keyword lookup can help for identifiers or clauses.
- Larger context budgets allow more input but may increase cost and latency. Select relevant information before sending it.

## Interview practice

- What changes between training and inference?
- Why can a model be confidently wrong at temperature zero?
- Where does top-k passage selection happen in a basic retrieval pipeline?

## Revision summary

Remember the generation loop as predict, select, append and repeat. The model's weights influence predictions while context grows. Retrieval supplies external evidence, and the application must still verify answers.

<details>
<summary>Original lesson and assessment record</summary>

# M01-L01 — How Large Language Models Actually Work

Status: completed. Prerequisites: basic familiarity with text and software; prior knowledge to be assessed.

## Objective

Explain how a text-generating language model produces a response one token at a time.

## Intuition

A language model learns statistical patterns from training data. At inference time, a typical autoregressive model predicts a distribution over possible next tokens from the available context. A decoding method selects a token, which is appended to the context for the next step. Tokens can be words, word pieces or other text units.

![LLM generation cycle: context, prediction, selection, append and repeat](assets/llm-generation-loop.svg)

The selected token becomes part of the context for the next prediction. The cycle continues until a stopping condition is met.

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

## Recall feedback

The learner identified learned weights and decoding settings. Clarify that weights normally remain fixed during inference, and each selected token is added to the context before predicting the next. Streaming can display tokens as they arrive.

Temperature, top-k and top-p influence token selection. They do not verify facts or rank complete answers for correctness. A model can produce a plausible continuation when the context lacks evidence.

### Reassessment

If a model is asked for the price of a fictional product whose price it has never seen, would setting temperature to zero guarantee the correct price? Explain why.

### Reassessment feedback

The learner correctly explained that missing information prevents a guarantee of the correct price. Temperature zero commonly selects the highest-scoring token at each step. It does not make the model verify facts. Exact reproducibility can also depend on the serving implementation.

Next recall check: after selecting a token, what context does the model use to predict the following token?

## Context versus learned knowledge

The next prediction uses the available token sequence, including the prompt and previously generated tokens. In the example it includes “The capital of France is Paris”. The model's learned weights influence predictions but do not insert a list of all countries and capitals into the context.

Embeddings and internal representations can encode semantic relationships. France and Paris may have related representations, but physical closeness in a particular vector space is not guaranteed. Contextual representations also depend on surrounding tokens.

### Recall check

After “The capital of France is Paris”, must the context contain a list of other countries and capitals? Explain what is actually available as input.

### Prefix clarification

For the supplied prefix “The capital of France is Paris, which”, all those words are already in the context. The next token is predicted after “which”. It could be part of a continuation such as “is”, but it is not guaranteed. The model works with token IDs, whose boundaries depend on the tokenizer.

Practice: Given the prefix “The sky is blue”, identify the existing context and describe what remains to be predicted.

## Token boundaries

A tokenizer converts text into token IDs. A token may represent a word, part of a word, punctuation, or whitespace combined with text. The exact split depends on the tokenizer. For example, an illustrative split of “unhappiness” could be “un” + “happi” + “ness”; actual tokenizers may split it differently.

The model generates token IDs, which are decoded into text for display. The number of words therefore need not equal the number of tokens.

### Practice

Why might a sentence with five words have more than five tokens? Explain without assuming a particular tokenizer.

### Assessment evidence

The learner correctly identified “The sky is” as the existing context and “The sky is blue” as the context after appending “blue”. The learner also explained the missing-evidence limitation of temperature zero.

### Token boundaries assessment

The learner correctly explained that a tokenizer can split a word into multiple subword tokens. Punctuation and whitespace may also affect token counts.

### Why token counts matter

Models have finite context windows measured in tokens. Input and generated output consume context capacity, subject to model and serving limits. Many hosted APIs charge by input and output tokens, with rates that may differ. Count tokens using the model's tokenizer or provider tooling when budgeting.

Practice: Two documents have the same number of words. Must they have the same token count and processing cost? Explain.

### Cost and capacity feedback

The learner correctly identified model-dependent context limits and token pricing. With the same model, different words, punctuation and formatting can still produce different token counts. Equal word counts do not guarantee equal input cost. Total API cost also depends on output tokens and applicable rates, including any caching rules.

Reassessment: One 1,000-word document is ordinary prose and another contains long identifiers and punctuation. Using the same model, what could cause their input token counts and costs to differ?

### Token-count assessment

The learner correctly noted that technical text may require more tokens than ordinary prose. Symbols are not always separate tokens: tokenizers can merge symbols or combine them with adjacent text. Measure rather than assume the count.

### Context-window budgeting

For a simplified model with a 10,000-token combined context limit, a 7,000-token input leaves at most 3,000 tokens for output, assuming no other overhead and no tighter output limit. System instructions and tool messages may also consume capacity. Actual limits depend on the model and service.

Practice: With a combined limit of 8,000 tokens and 6,500 input tokens, how much room remains for output under the same assumptions?

### Budgeting assessment

The learner correctly calculated 8,000 − 6,500 = 1,500 available output tokens under the stated assumptions.

### When input is too large

An application can select relevant passages before sending a document to the model. For large collections, retrieval can find passages relevant to the question. Selection can miss necessary evidence, so evaluate retrieval quality and preserve source references. Reserve room for the response and instructions.

Practice: A document exceeds the model's context budget. How could you answer a specific question about it without sending the whole document?

### Retrieval assessment

The learner proposed embedding contract content, searching with the query and passing relevant context to the LLM. In practice, split the contract into passages, embed and index them with source metadata. Embed the query using the compatible embedding model and retrieve similar passages, often the top k. The LLM then generates an answer from the question and selected passages. Retrieval can miss exact clauses, so test recall and include source citations. Optional reranking can reorder candidates.

Recall: In this basic pipeline, which component selects the top k passages, and what does the LLM do with them?

### Retrieval component clarification

The embedding model converts text to vectors. A retriever or vector search index compares the query vector with stored passage vectors and selects the top k candidates. The LLM receives the question and retrieved text and generates an answer. Embedding and retrieval may be exposed through one application interface, but they perform different jobs.

Check: If the embedding model has produced a query vector, what component compares it with stored vectors to select passages?

## Completion

The learner correctly identified vector search as the component that compares the query vector with stored vectors and selects passages. Concept checks for this introductory lesson are demonstrated. Continue with tokenization and context windows in M01-L02.

Anki cards: [M01-L01-Anki-Cards.csv](../../Flashcards/M01-L01-Anki-Cards.csv). Import as Basic with columns mapped to Front, Back and Tags.

</details>
