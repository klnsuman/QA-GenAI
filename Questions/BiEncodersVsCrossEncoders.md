# Bi-Encoders vs. Cross-Encoders

## Question

What is the difference between bi-encoders and cross-encoders, and how are they used together for search and reranking?

## Short Answer

A **bi-encoder** embeds a query and each document independently, making it efficient to search a large collection. A **cross-encoder** reads a query and one candidate together and scores their relevance, usually producing a more context-aware ranking but requiring a separate inference for every pair. A common retrieval pipeline uses a bi-encoder to find candidates, then a cross-encoder to rerank a smaller candidate set.

## The Bi-Encoder: Fast Candidate Retrieval

A bi-encoder has two encoder inputs (often sharing the same model weights): one for the query and one for a document or chunk. It computes their vector representations independently, then compares them with a similarity function such as cosine similarity or a dot product.

Because document vectors can be computed and indexed ahead of time, a new query only needs to be embedded once. A vector index can then find nearby document vectors efficiently, even in a large collection.

![Bi-encoder retrieval illustration](images/bi-cros/image%20copy%203.png)

**Example:** For the query “How many vacation days can I carry forward?”, a bi-encoder quickly retrieves likely relevant chunks about annual leave, carry-forward rules, and leave approval.

**Strengths:** Efficient retrieval at scale; documents can be pre-embedded and indexed.

**Trade-offs:** Similarity between independently generated vectors is a useful candidate signal, not a guarantee that a passage answers the exact question. Semantically similar but non-answering passages can rank highly.

## The Cross-Encoder: Pairwise Relevance Scoring

A cross-encoder receives the query and a candidate passage together as one input. Its model can attend across both texts while estimating how relevant that particular passage is to that particular query. It returns a relevance score for the pair; that score is generally useful for ranking candidates from the same model and scoring setup, but should not automatically be interpreted as a calibrated probability.

![Cross-encoder reranking illustration](images/bi-cros/image%20copy%204.png)

**Example:** Given the same vacation-days query, the cross-encoder compares the query with each retrieved chunk and may rank an exact carry-forward policy above a passage that only discusses general leave eligibility.

**Strengths:** More query-specific interaction can improve the ordering of a candidate set.

**Trade-offs:** It must evaluate each query–passage pair, so it is more computationally expensive and usually slower than vector lookup across a large corpus. It is commonly applied only after an initial retrieval step.

## Typical Two-Stage Retrieval Pipeline

1. **Retrieve candidates:** Embed the query and use the bi-encoder's document index to retrieve a manageable set of candidates, such as the top 20–100 chunks. The right number depends on corpus size and latency budget.
2. **Rerank candidates:** Score each query–candidate pair with the cross-encoder and sort by its relevance score.
3. **Select evidence:** Pass the best few chunks to the answer-generation model, applying any needed filtering, deduplication, or source constraints.
4. **Evaluate:** Measure candidate recall and final ranking quality separately. A reranker cannot recover relevant evidence that the first-stage retriever did not retrieve.

![Retrieval finds candidates; reranking selects better evidence](images/bi-cros/image%20copy.png)

The first stage prioritizes **recall**—including relevant candidates—while staying fast. The reranking stage improves the ordering and prioritizes **precision** among those candidates. In retrieval-augmented generation, better evidence selection can improve answers, but it does not guarantee answer quality by itself.

## One-Line Difference

![Bi-encoder emphasizes speed; cross-encoder emphasizes precise ranking](images/bi-cros/image%20copy%202.png)

- **Bi-encoder:** Encode query and documents separately; fast retrieval across a large index.
- **Cross-encoder:** Encode each query–document pair together; stronger pairwise relevance scoring, usually over a smaller candidate set.

## When to Use Each

| Need | Consider |
|---|---|
| Search a large corpus with low latency | Bi-encoder retrieval |
| Improve ranking of a limited candidate list | Cross-encoder reranking |
| Balance scale and relevance in a RAG system | Bi-encoder first, cross-encoder second |
| Work with a tiny corpus or a small number of candidates | Direct cross-encoder scoring may be practical; measure latency and cost |

## Key Takeaway

Bi-encoders and cross-encoders solve different stages of the ranking problem. The bi-encoder efficiently finds plausible candidates; the cross-encoder spends more computation judging each candidate against the query. They are often complementary, and the complete pipeline should be evaluated on both retrieval coverage and final ranking quality.
