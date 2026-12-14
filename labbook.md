# Lab Book – E-Commerce Product Search

**Assignment 2 – Project Plan**  
**Date:** 12 December 2026  
**Team Data Dragons:** Milla Aurelia Meertz, Neele Mundt, Isabell Wallerath  
**Course:** DIS17 Suchmaschinentechnologie, WS 2026/27

This lab book documents our plan, experiments and decisions and is updated throughout the project. Everything below is planned; no results have been measured yet.

## 1. Use case and objectives

An online retailer has observed that customers often fail to find relevant products, potentially leading to lost sales. As consultants, we will investigate why and develop two search systems that aim to improve on the course baseline.

The course project page reports a baseline with NDCG@100 of 0.2603, Recall@100 of 0.3243 and Reciprocal Rank of 0.3966. These are supplied reference values. Direct comparison requires matching data and evaluation settings; otherwise, our reproduced baseline will be the main reference.

Shoppers describe a need in a short query. A relevant product should match the product type and key requirements such as brand, colour, size or compatibility.

Product search presents several information retrieval challenges:

- **Vocabulary mismatch:** customers and sellers may use different words, such as `couch` and `sofa`.
- **Word forms and identifiers:** queries may contain `shirts`, `65in`, `usb-c` or model numbers.
- **Sparse or noisy text:** titles may be short and descriptions may be empty or contain unrelated advertising (Tsagkias et al., 2020).
- **Graded relevance:** products can be exact matches, substitutes, complements or irrelevant. The label depends on the query and relevance guidelines, not simply on whether one requirement is missing (Reddy et al., 2022).

These challenges make product search a good test case for this course: each one maps to a building block discussed in class – the analysis pipeline (word forms, identifiers), the retrieval model (short documents), query expansion (vocabulary mismatch), document enrichment (sparse text) and re-ranking (graded relevance).

The reported Recall@100 suggests limited coverage of judged relevant products within the first 100 results. We will investigate whether relevant products are missing from the candidate set or ranked too low. Re-ranking alone cannot recover products outside its candidate set.

**Approach in brief.** System 1 strengthens lexical retrieval step by step: metadata enrichment, an improved analysis pipeline, field weighting, a comparison of retrieval models (BM25, LM Dirichlet) and controlled query expansion. System 2 adds semantic retrieval on top of the selected System 1: a dense bi-encoder, Reciprocal Rank Fusion of both result lists and cross-encoder re-ranking of the top 100. Comparing the two systems shows whether neural components are worth their cost.

### Objectives

1. Investigate common search failures.
2. Develop an improved lexical system and a hybrid system to examine whether neural methods provide useful additional benefits.
3. Compare configurations under consistent evaluation conditions, using NDCG@100 as the main measure and Recall@100 and Reciprocal Rank as secondary measures.
4. Explain gains, losses and unsuccessful experiments and recommend a system, considering response time and implementation effort.

## 2. Available resources

| Resource | Planned use |
| --- | --- |
| `collection.trec`, TREC 2024 product collection | Searchable collection with product ID, title and description. The published collection contains 1,661,907 products; we will verify the course files and unique IDs. |
| Additional product catalogue provided in the course | Enrichment with available bullet points, brand, colour and category. Use is permitted by the lecturer as long as original IDs are preserved. The mapping through `trecid` will be checked. |
| TREC 2024 queries, including `qid2query.tsv`, and development Qrels | Tuning, validation and run-file generation. Qrels provide relevance judgments. |
| ESCI Shopping Queries, English training split | Synonym candidates and optional re-ranker training. Overlap with evaluation queries will be checked and excluded. |
| Course template, FastAPI and Elasticsearch | Fixed API and implementation structure for both systems. |
| Extended Qrels and Stella logs | Later offline evaluation and online interleaving analysis, following the course schedule. |

Metadata coverage, missing values and ID matching will be checked before enrichment.

## 3. Problem analysis and baseline

Before tuning, we will inspect up to 30 of the worst baseline queries from the tuning set and a small random sample from the same set. We will label failures to guide our experiments. Failure shares in the worst-performing sample will not be treated as representative of all queries.

In the corpus, we will check missing fields, duplicate IDs, text lengths, advertising text and examples involving brands, units, multiple requirements or negation.

| ID | Failure type | Example | Planned response |
| --- | --- | --- | --- |
| F1 | Vocabulary mismatch | `couch` versus `sofa` | Controlled synonyms in System 1; dense retrieval in System 2; optional RM3 |
| F2 | Word forms, units and model numbers | `shirts`, `65in`, `usb-c` | Light stemming; optional identifier splitting and unit normalisation |
| F3 | Sparse or noisy product text | Empty or advertising-heavy descriptions | Metadata enrichment and title weighting |
| F4 | Attribute requirements ignored | `nike running shoes red size 8` | Brand, colour and category fields with documented weighting |
| F5 | Relevant products ranked too low | A less suitable product ranks above a closer match | Cross-encoder re-ranking |
| F6 | Relevant products missed for task-oriented queries | `birthday party essentials` does not retrieve suitable party supplies | Dense retrieval; optional LLM reformulation |

Lexical matching can struggle with vocabulary differences and word variants (Nigam et al., 2019). Task-oriented queries are also a focus of the TREC 2025 Product Search task. We will examine whether these problems occur in our query set.

**Baseline B0:** standard analyzer, `title` and `description`, BM25 with default parameters, equal field weighting and no expansion. The exact query construction will be recorded.

The baseline is only our comparison point, not one of our two improved approaches.

The TREC 2023 overview reports that traditional retrieval systems often outperformed general-purpose pretrained embeddings (Campos et al., 2023). We will therefore strengthen lexical retrieval first and test neural additions separately.

## 4. System 1: enriched lexical retrieval

### Research question

How far can metadata, text analysis, retrieval model choice, field weighting and controlled query expansion improve lexical product search?

### Hypotheses

- **H1:** Metadata improves coverage of relevant products.
- **H2:** Light stemming improves matching between word forms.
- **H3:** Title and attribute weighting reduces the influence of unrelated description text.
- **H4:** Controlled expansion improves recall for affected queries while maintaining ranking quality.
- **H5:** Product texts differ strongly in length, from short titles to long, advertising-heavy descriptions, so BM25's default length normalisation is unlikely to fit them well. We expect tuned BM25 (adjusted `b` and `k1`) or LM Dirichlet, whose smoothing handles sparse term statistics in short texts, to achieve a higher NDCG@100 than BM25 with default parameters (Robertson and Zaragoza, 2009; Zhai and Lafferty, 2004). Tested in E5.

### S1.1 Metadata

Available bullet points, brand, colour and category will be added as separate fields through the verified `trecid` mapping. Original product IDs will be preserved.

We will document field coverage, mappings and the query used to search the additional fields.

### S1.2 Analysis pipelines

- **P0:** standard analyzer, used by the baseline.
- **P1:** lowercasing, ASCII folding, English stopword removal with negations retained, and light English stemming.
- **Optional P2:** P1 plus identifier splitting and selected unit normalisation, such as `65in` to `65 inch`.

An analyzer turns text into searchable terms. We will inspect its output for brands, hyphenated expressions, model numbers and units before full indexing. Query and document processing will be compatible.

P2 will only be implemented where the observed failures justify it. The actual behaviour of `word_delimiter_graph` and any normalisation rules will be checked.

### S1.3 Field weighting

We will compare title-to-description weights of `1:1`, `2:1` and `3:1`, keeping other settings fixed.

Where metadata is available, we may test one additional brand/category weighting configuration. Descriptions remain searchable because important information may be absent from titles.

### S1.4 Retrieval models

We will compare:

- BM25 with default parameters.
- BM25 with a small, documented parameter search.
- LM Dirichlet with a small, documented parameter search (Zhai and Lafferty, 2004).

The fields, analyzer and field weights will remain fixed during this comparison. DFR is an optional additional model (Amati and van Rijsbergen, 2002).

The query construction must support the compared models. Elasticsearch's `combined_fields` supports only BM25 and requires the same search analyzer across its fields. It will therefore not be used for the LM Dirichlet or DFR comparisons.
Instead, the model comparison will use a `multi_match` query, which works with every similarity.

### S1.5 Controlled query expansion

We will create versioned synonym rules, each with a source and reason, reviewed by the group.

Original terms will have weight `1.0`; alternative expressions will initially have weights of `0.25` or `0.5`. Alternatives per rule will be limited. Multiword expressions will be handled explicitly.

Substitute products and accessories will not automatically be treated as synonyms. Rules will use only permitted development resources and will be frozen before validation.

**Optional RM3:** expansion based on initially retrieved products (Abdul-Jaleel et al., 2004). It will first be compared separately with the same lexical reference, rather than automatically combined with synonyms.

**Optional attribute detection:** identify brand or colour expressions and boost matching fields.

### Experiment plan

| Experiment | Comparison | Purpose |
| --- | --- | --- |
| E1 | B0 versus metadata enrichment only | Isolate the metadata effect |
| E2 | B0 versus P1 on title and description only | Isolate the analyzer effect |
| E3 | Combine supported metadata and analyzer changes | Test their combination |
| E4 | Compare field weights on one fixed configuration | Isolate the weighting effect |
| E5 | Compare retrieval models with other settings fixed | Isolate the model effect |
| E6 | Selected lexical configuration with and without synonyms | Isolate the expansion effect |

We will not test every possible combination. Where practical, important components will also be removed individually from the selected system to check whether they still contribute.

### Risks and selection

Stemming can merge distinct terms, metadata can add noise, strong title weighting can hide description-only information, and broad expansion can cause query drift.

Settings will be chosen on tuning queries using NDCG@100, with Recall@100, Reciprocal Rank, response time and query-level failures considered alongside it. Components will be retained only where their benefits justify their costs and trade-offs.

## 5. System 2: hybrid retrieval with re-ranking

### Research question

Do semantic retrieval and neural re-ranking add enough quality over System 1 to justify their computational cost?

### Hypotheses

- **H6:** Fusion improves coverage by combining complementary lexical and dense results.
- **H7:** Re-ranking improves NDCG@100 and Reciprocal Rank within a fixed candidate set.

### S2.1 Dense retrieval

We will select one small pretrained bi-encoder, such as `intfloat/e5-small-v2` or `BAAI/bge-small-en-v1.5`.

A bi-encoder represents queries and products as vectors, allowing retrieval through semantic similarity rather than word overlap alone.

The initial product input will contain title and available brand/category information. Input formatting, missing-field handling and model instructions will be recorded. Differences from the lexical input will be considered when interpreting results.

We will use an Elasticsearch `dense_vector` field and k-nearest-neighbour search. A sample-based feasibility check will estimate indexing time, storage and query time before processing the full collection.

**Fallback:** if full-corpus dense retrieval is too costly, we may semantically score the top 1,000 System 1 candidates. This will be reported as candidate re-ranking, not independent dense retrieval.

### S2.2 Fusion

System 1 and independent dense results will be combined using Reciprocal Rank Fusion, RRF (Cormack et al., 2009):

    RRF score(document) = sum of 1 / (60 + rank)

RRF combines ranking positions without requiring scores from the two models to share a scale.

The initial constant will be `60`. Input ranking depths will be fixed and recorded. The fallback candidate-scoring experiment will not be presented as equivalent to independent retrieval and fusion.

### S2.3 Re-ranking

We will use one pretrained cross-encoder, initially `cross-encoder/ms-marco-MiniLM-L6-v2`, to re-rank the fused top 100.

A cross-encoder reads the query and product text together. We will use title and description and document text shortening, model version, candidate depth and hardware.

The comparison before and after re-ranking will use the same candidates. Reordering the same 100 products cannot change Recall@100, although NDCG@100 and Reciprocal Rank can change.

If feasible, one larger candidate depth will be tested to allow products below rank 100 to enter the evaluated top 100.

### Main comparisons

| Run | Configuration | Purpose |
| --- | --- | --- |
| S1-selected | Selected lexical system | Reference |
| S2-dense | Dense retrieval alone | Examine independent semantic retrieval |
| S2-rrf | Lexical and dense retrieval with RRF | Measure fusion |
| S2-rerank | The same fused candidates with cross-encoder re-ranking | Measure re-ranking |

Direct re-ranking of System 1 candidates may be added to test whether the cross-encoder helps without dense retrieval.

### Optional extensions and risks

Optional extensions are cross-encoder fine-tuning on permitted English ESCI pairs and automatic LLM reformulation for task-oriented queries, such as Query2doc (Wang, Yang and Wei, 2023).

They will only be attempted after the main comparisons. Test queries will not be manually rewritten.

Risks include CPU response time, embedding storage, Docker image size and weak performance on product text without additional training. Response time will be measured from the first working neural configuration.

## 6. Implementation in the course template

**Each system will be implemented in a separate repository** based on the provided FastAPI and Elasticsearch template.

Endpoints, parameters and response formats will remain unchanged.

- `/health` retains the service health check.
- `/index` builds or rebuilds the required index, analyzers, fields, retrieval-model settings and vectors.
- `/ranking` contains retrieval, weighting, expansion, fusion and re-ranking.
- Both response modes controlled by `b_online` will be preserved.
- `create_run_file.py` will generate the required TREC-format files.
- Existing response models in `models.py` will be respected.

Configuration will use `ELASTICSEARCH_URL`, `INDEX_NAME` and `COLLECTION_PATH` plus an additional variable `CATALOGUE_PATH` for the product catalogue. Additional dependencies will be documented. Models will be loaded once where practical.

The supplied tests will be run with `pytest test/`. The run-file tests should pass once `write_run_file` has been implemented. Retrieval quality will be evaluated separately.

The system used for Stella online evaluation will be selected after development, considering NDCG@100 and response time.

## 7. Evaluation and reproducibility

### Data separation

We will follow the course-defined splits where available. Otherwise, development queries will be split with a fixed seed into:

- **30% tuning:** failure analysis, settings and expansion rules.
- **70% validation:** the planned comparison of selected configurations.

Duplicate query texts will remain together. Rules and settings will be frozen before validation. Further adaptation after inspecting validation results will be documented as additional development.

The final held-out set will not be used to select methods or parameters. External resources will be checked for overlapping query IDs or texts.

### Measures and analysis

NDCG@100 is the main measure; Recall@100 and Reciprocal Rank are secondary measures. These will be computed with `trec_eval` or the required course tool. Response time will be measured separately.

Grade mapping, relevance thresholds, evaluation cutoffs and treatment of unjudged products will be recorded. Missing judgments do not prove irrelevance, but their treatment in score calculation follows the evaluation protocol.

We will report average and per-query results, including results for expanded queries. Candidate coverage and ranking changes will be distinguished.

If a paired statistical test is used, its assumptions and handling of multiple comparisons will be stated. It will support, not decide, the recommendation.

### Run files

Run files will use the TREC format:

    <query_id> Q0 <doc_id> <rank> <score> <run_tag>

Output depth will follow the course requirements. We plan to output the top 100 where required, while internal retrieval and re-ranking may use larger candidate sets.

Directly compared runs will use the same output depth. Reciprocal Rank will be interpreted with the corresponding cutoff.

Products will have original IDs, unique entries per query and sequential ranks starting at 1. Scores will be strictly decreasing within a query, because trec_eval sorts by score and breaks ties arbitrarily.

Intermediate runs will have individual tags. Final tags are planned as:

- `datadragons-sys1`
- `datadragons-sys2`

### Records and later data

Each experiment will record its question, configuration, reason, data split, software/model versions, run tag, results, decision and next step. Changes will be versioned in git.

Extended Qrels and Stella interleaving logs, planned for 11 and 18 January 2027, will be used according to the course protocol. Any later system revisions will be recorded separately from the earlier tuning process.

## 8. Work plan and decision log

We will work together on methodological decisions and interpretation. Responsibilities will be agreed as the project progresses and contributions will be recorded in the lab book. No individual allocation is fixed at this stage.

| Phase | Planned dates | Output |
| --- | --- | --- |
| Resource check, baseline and failure analysis | 14–20 Dec 2026 | Verified resources, baseline and failure examples |
| System 1 | 21 Dec 2026–2 Jan 2027 | Lexical experiments and selected configuration |
| System 2 | 21 Dec 2026–2 Jan 2027 | Feasibility check, dense retrieval, fusion and re-ranking |
| Assignment 3 | 4 Jan 2027 | Two repositories, run files and updated lab book |
| Offline / online evaluation | 11 / 18 Jan 2027 | Evaluation results and logs |
| Final presentation | 1 Feb 2027 | Findings, limitations and recommendations |

Dates will be checked against the course schedule.

### Priorities and scope

The main plan covers the baseline, metadata and analyzer experiments, limited field-weight and retrieval-model comparisons, controlled synonyms, dense retrieval with a feasibility check, RRF and cross-encoder re-ranking.

Lower-priority extensions are P2, DFR, RM3, additional attribute detection, additional neural models, fine-tuning and LLM reformulation.

We may omit or postpone further experiments if earlier development runs already show a clear improvement or if the additional effort becomes disproportionate. Decisions will be made before final evaluation and documented with their reasons and limitations. Unperformed experiments will not be reported as unsuccessful.

### Decision log – 12 December 2026

We retain two contrasting systems in two separate repositories: enriched lexical retrieval and hybrid retrieval with neural re-ranking.

Experiments first isolate individual changes before testing selected combinations. We do not assume that recall is the only bottleneck or that neural methods will outperform lexical search.

Optional methods will be attempted after the main comparisons, where time and resources permit. Catalogue enrichment will preserve original product IDs and use a verified mapping.

## References

- Abdul-Jaleel, N. et al. (2004). *UMass at TREC 2004: Novelty and HARD.* TREC 2004.
- Amati, G. and van Rijsbergen, C. J. (2002). *Probabilistic models of information retrieval based on measuring the divergence from randomness.* ACM TOIS, 20(4).
- Campos, D. et al. (2023). *Overview of the TREC 2023 Product Product Search Track.* https://arxiv.org/abs/2311.07861
- Cormack, G. V., Clarke, C. L. A. and Büttcher, S. (2009). *Reciprocal rank fusion outperforms Condorcet and individual rank learning methods.* SIGIR 2009.
- Nigam, P. et al. (2019). *Semantic product search.* KDD 2019. https://arxiv.org/abs/1907.00937
- Nogueira, R. and Cho, K. (2019). *Passage re-ranking with BERT.* https://arxiv.org/abs/1901.04085
- Reddy, C. K. et al. (2022). *Shopping Queries Dataset: A Large-Scale ESCI Benchmark for Improving Product Search.* https://arxiv.org/abs/2206.06588
- Robertson, S. and Zaragoza, H. (2009). *The probabilistic relevance framework: BM25 and beyond.* Foundations and Trends in Information Retrieval, 3(4).
- TREC Product Search. *Previous editions and task instructions.* https://trec-product-search.github.io/
- Tsagkias, M. et al. (2020). *Challenges and research opportunities in eCommerce search and recommendations.* SIGIR Forum, 54(1). https://doi.org/10.1145/3451964.3451966
- Wang, L. et al. (2022). *Text embeddings by weakly-supervised contrastive pretraining.* https://arxiv.org/abs/2212.03533
- Wang, L., Yang, N. and Wei, F. (2023). *Query2doc: Query expansion with large language models.* https://arxiv.org/abs/2303.07678
- Zhai, C. and Lafferty, J. (2004). *A study of smoothing methods for language models applied to information retrieval.* ACM TOIS, 22(2).

- DIS17 lectures, project description and assignment instructions.