# Your RAG Bot Answers Confidently from the Wrong Document. How Do You Debug It?

A confident tone does not prove that retrieval found the right evidence. Treat this as a pipeline-debugging problem, and inspect what happened at every stage rather than changing the generation prompt first.

## Trace one failing query

Capture the exact query and follow it through:

1. **Query construction:** Was conversation history included? Did rewriting change the user’s meaning or remove a key entity, date, or product name?
2. **Candidate retrieval:** Which document chunks were returned by lexical and vector search? Record document IDs, text, scores, and metadata.
3. **Filtering and ranking:** Did a metadata filter exclude the correct document? Did the reranker promote a semantically similar but wrong document?
4. **Context assembly:** Did chunking omit a heading, qualifier, or neighboring paragraph that distinguishes the correct answer? Did stale and current versions appear together?
5. **Generation:** Does the answer actually follow the supplied context, or does it rely on prior model knowledge? Are citations linked to the passages that support each claim?

## Common causes and targeted fixes

| Symptom | Likely cause | What to inspect or change |
|---|---|---|
| Similar topic, wrong product | Embeddings match broad meaning but miss entity identity | Add product/tenant metadata filters; test hybrid lexical + vector retrieval |
| Old answer beats current policy | Duplicate or stale documents | Add version/effective-date metadata and exclude superseded sources |
| Correct document is found but key detail is missing | Chunk boundary or weak context assembly | Preserve headings and section structure; adjust chunk size/overlap; retrieve adjacent chunks |
| Correct passage ranks below irrelevant passages | Retrieval or reranking weakness | Compare top-k results; tune candidate count and reranker against labeled queries |
| Answer adds unsupported details | Generation not constrained to evidence | Require claim-level citations and abstention when support is absent |

## A disciplined repair loop

- Build a small labeled set of real queries with the expected source passages.
- Measure **retrieval recall** (does the supporting passage appear in top-k?) separately from answer correctness.
- If retrieval fails, fix ingestion, query handling, filters, chunking, or ranking. If retrieval succeeds but the answer is wrong, inspect context formatting and generation behavior.
- Change one component at a time and rerun the same cases plus regression tests.
- Review failures by source, document version, query type, and user/tenant boundary. Never relax access filters to improve recall.

A reranker or a more elaborate prompt cannot compensate for missing, stale, or inaccessible source content. First identify the stage where the correct evidence disappears—or where unsupported claims enter.

## Practice

For five wrong answers, produce a trace containing the rewritten query, top retrieved chunks, final context, cited passages, and answer. Label each failure as ingestion, retrieval, ranking, context assembly, or generation.
