---
title: "Confidence-Aware Retrieval-Augmented Generation with Abstention for Cyber Threat Intelligence"
collection: publications
category: conferences
permalink: /publication/2026-confidence-aware-rag-cti
excerpt: 'A retrieval-only abstention gate for CVE search. Over 30,932 NVD records it abstains on 16% of queries and raises precision on answered queries to 75.6%, against 70.0% for BM25-only RAG, reaching 85.0% at 20% coverage.'
date: 2026-09-23
venue: '2026 12th International Conference on Sustainable Technology and Engineering (i-COSTE), IEEE'
status_label: 'Accepted at'
badges: ["First author"]
citation: 'Md. Latifur Rahman Rafi, F. N. Nur, M. M. Islam, M. H. Dipu, N. N. Moon, and A. H. M. S. Islam. (2026). &quot;Confidence-Aware Retrieval-Augmented Generation with Abstention for Cyber Threat Intelligence.&quot; <i>2026 12th International Conference on Sustainable Technology and Engineering (i-COSTE), IEEE</i>.'
---

Standard retrieval-augmented generation (RAG) answers every question, even when the retrieved evidence does not support an answer. In cyber threat intelligence (CTI), that can mislead an analyst with invented vulnerability details. This paper proposes a confidence-aware RAG pipeline for CVE search that decides, before generation, whether to answer at all. Hybrid retrieval (BM25 and dense search, merged with reciprocal rank fusion) feeds a retrieval-stage confidence score that combines the similarity of the best-matching record with its margin over the runner-up. When the score falls below a threshold, the system abstains without calling the language model, and the method needs no access to the model internals.

On 200 keyword queries over the 2023 National Vulnerability Database (30,932 CVE records), the gate abstains on 16% of queries and raises precision on answered queries to 75.6%, against 70.0% for BM25-only RAG and 73.7% for the same hybrid pipeline without the gate. The queries it rejects are genuinely hard: the ungated system answers only 31.3% of them correctly. Raising the threshold trades coverage for precision, up to 85.0% at 20% coverage. The analysis also shows that the score ranks answers by reliability (AUROC 0.70) but is not a calibrated probability, and that its strongest component is agreement between the lexical and dense retrievers.

Code, queries, and per-query results: [github.com/latifurrafi/CTI-RAG](https://github.com/latifurrafi/CTI-RAG)

*Accepted at the 2026 12th International Conference on Sustainable Technology and Engineering (i-COSTE), IEEE.*
