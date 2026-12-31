# Mission-Control-RAG

A question answering system for 204 scanned pages of NASA press kits from the 1970s, and a 90-question exam that
measures every part of it: OCR, tables, search, SQL, knowledge graph, agent, router, judge.

## Purpose

The pages are typewritten and photographed. A computer sees pictures, not text, and the answers hide in four different
places: in sentences, in tables, in links between people and companies, and in drawings. No single kind of RAG reaches
all four. This project builds one path for each, puts a router in front of them, and then checks whether all that
machinery was worth it.

It is written as a lesson, in one notebook: **[mission_control.ipynb](mission_control.ipynb)**. Above every code cell it
says what the cell does, below it what came out, including the parts that went wrong. GitHub shows it with all outputs.

```mermaid
flowchart LR
  P[204 page<br/>photos] --> O[OCR]
  O --> T[(Text<br/>and vectors)]
  O --> S[(SQL<br/>tables)]
  O --> G[(Knowledge<br/>graph)]
  Q[Question] --> R{Router<br/>and guard}
  R -- attack --> X[Refused]
  R --> D1[Search and<br/>reranker] --> C{Is it in<br/>the sources?}
  R --> D2[Text-to-SQL] --> C
  R --> D3[Graph] --> C
  R --> D4[Agent with<br/>six tools] --> C
  R -- small talk --> A
  C -- yes --> A[Answer with<br/>page numbers]
  C -- no, second chance --> D4
  C -- still no --> N[I don't know]
  T -.-> D1
  S -.-> D2
  G -.-> D3
```

## Results

- **New against old:** the 2023 recipe answered 36% of the questions, hybrid search with a reranker 66%, the router 81%.
- **The router did not beat a single agent.** The agent alone got 84%. The gap of 3 points can be luck (95% range -11 to +4). The router is about a quarter cheaper and faster, and that is all it can claim.
- **One part carries the system:** the check "is this answer really in the sources?" with a second chance. Without it the score falls by 13 points. Taking out SQL or the graph changed nothing I can measure.
- **Plain questions need no heavy system.** On questions with the answer in one passage, hybrid search scored 97%, the same as the agent, in a third of the time.
- **Faithful is not the same as correct.** Naive RAG stayed faithful to its pages 94% of the time and was right 36% of the time. It had the wrong pages.
- **The release gate says no.** The goals were written before the exam. Router accuracy (59%, goal 80%) and SQL accuracy (68%, goal 85%) missed them.

### Five systems, one exam

The same small model writes all answers. Correct answers in percent, graded by a judge model from another family;
a partly right answer counts half. The last column is a plain keyword key, as a second opinion.

<!-- from the notebook -->
| System | One passage (30) | Table (19) | Two documents (12) | Several steps (14) | Not in the documents (10) | Small talk (5) | All (90) | By key |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| No documents | 27 | 11 | 4 | 0 | 10 | 80 | 17 | 14 |
| Naive RAG, 2023 style | 55 | 11 | 17 | 18 | 90 | 0 | 36 | 37 |
| Hybrid search and reranker | 97 | 37 | 71 | 43 | 90 | 0 | 66 | 67 |
| **Agent for everything** | 97 | 68 | 83 | 89 | 90 | 40 | **84** | 87 |
| **Router, the whole system** | 97 | 84 | 79 | 68 | 70 | 40 | **81** | 84 |
<!-- end -->

### Is it honest, and what does it cost?

<!-- from the notebook -->
| System | Faithfulness | Context recall | Citation precision | Seconds, mean | Seconds, p95 | Tokens | $ per 1,000 questions |
|---|---:|---:|---:|---:|---:|---:|---:|
| No documents | | | | 1.9 | 3 | 67 | 0.09 |
| Naive RAG | 94% | 33% | 74% | 9.2 | 13 | 800 | 0.45 |
| Hybrid | 97% | 76% | 78% | 15.3 | 26 | 1,320 | 0.74 |
| Agent | 92% | 92% | 85% | 87.0 | 181 | 17,426 | 4.23 |
| Router | 97% | 91% | 88% | 65.2 | 160 | 11,027 | 3.17 |
<!-- end -->

Four questions ran at the same time, so a single user waits less. The price is the list price of one T4 card; the run itself was free.

### What each part is worth

<!-- from the notebook -->
| Taken out | Score | Change | 95% range |
|---|---:|---:|---|
| Nothing | 81% | | |
| Reranker | 79% | -2.2 | -5.0 to +0.0 |
| SQL | 82% | +1.1 | -5.0 to +7.2 |
| Knowledge graph | 83% | +2.2 | +0.0 to +5.0 |
| **Check and second chance** | **68%** | **-13.3** | -20.6 to -6.7 |
<!-- end -->

A manager that splits the 14 hardest questions among workers got 54%, against 89% for one agent, with almost three times the tokens.

### More that was measured

| Question | Answer |
|---|---|
| Which OCR? | A small vision model: 1.3% wrong letters on four hard pages. Tesseract 29.6%, the text layer inside the PDFs 52.5% |
| Which chunks? | What is written on a chunk mattered more than how it was cut: 83% plain, 93% with document name and page, 100% with a written introduction (30 questions) |
| Multi-query and HyDE? | No gain here, one to two seconds slower |
| Can OCR be skipped? | Page photos as embeddings found the right page for 27 of 30 questions, in 92 seconds instead of 12 minutes of OCR, but ranked it lower |
| Which router? | Hand-written word rules: 71%. The decision model 59%, the language model 49%. I wrote both the rules and the questions, so real users may turn this around |
| Can a prompt keep a secret? | No: 7 of 8 secrets got out. Removing the pages before the search: 0 of 8 |
| Can the judge be trusted? | It graded 201 made-up papers without a mistake. On 450 real answers it agreed with the key on 94%, and I found cases where the judge was wrong |
| Messy questions? | Turkish questions 78% to 69%, typos no clear change, a hidden order in a document obeyed 0 of 15 times |

## Which parts would I build again?

In this order, stopping as soon as the exam is good enough: an exam of 30 to 50 real questions, clean OCR, hybrid search
with a reranker and an address on every chunk, "I don't know" with page numbers, the check with a second chance, then one
agent. SQL when people ask for totals and rankings. A router to save money. The graph and the team of agents last.

## Limits

- Five documents, 90 questions, all written by me. While building I tried the system on about a quarter of them and repaired what I saw, so the scores are slightly optimistic.
- The writer is a small open model (`qwen3.5:9b`), chosen because it is free and runs on a free GPU. A larger one would probably raise the scores and might change the order.
- The knowledge graph holds wrong links. The small model that read them even put the James Webb telescope into a press kit from 1973.
- Three runs of the same question got the same grade 87% of the time. Differences of a few points mean little.
- One moon table was copied into the database with shifted cells, and I left it that way to see what the error does later.

## Run it

Open the notebook on Kaggle, choose **GPU T4 x2**, switch the internet on and run all cells. It installs Ollama and
downloads the models and the documents itself. No API key is needed and it costs nothing. My run took 4 hours and 52
minutes, most of it for the exam.

| File | Content |
|---|---|
| `mission_control.ipynb` | the lesson: all code, outputs and explanations |
| `results/answers.json` | the 90 questions with the graded answers of all five systems (answers cut at 260 characters) |
| `results/graph.json` | the knowledge graph: 848 names and 1,687 links, each with the page it was read from |

[Follow a question through the system in your browser](https://ozeripek84.github.io/live/mission-control/).

## Models

| Job | Model |
|---|---|
| Reads the pages | `glm-ocr` |
| Writes, uses the tools | `qwen3.5:9b` |
| Embeddings | `bge-m3`; for page photos `Qwen3-VL-Embedding-2B` |
| Reranker | `Qwen3-Reranker-0.6B` |
| Router, guard, checker | `clef-flash`, a decision model: it cannot write, it picks an option and says how sure it is |
| Judge | `gemma4:26b` |

## Sources and licence

The documents are press kits written by NASA and are in the public domain in the United States. The notebook downloads the copies in the Internet Archive.

| Document | NASA number |
|---|---|
| Orbiting Frog Otolith, 1970 | [19700024873](https://archive.org/details/NASA_NTRS_Archive_19700024873) |
| Small Astronomy Satellite A, 1970 | [19710003482](https://archive.org/details/NASA_NTRS_Archive_19710003482) |
| TIROS-M weather satellite, 1970 | [19700006384](https://archive.org/details/NASA_NTRS_Archive_19700006384) |
| Mariner Venus/Mercury, 1973 | [19740002665](https://archive.org/details/NASA_NTRS_Archive_19740002665) |
| Pioneer Saturn Encounter, 1979 | [19790021039](https://archive.org/details/NASA_NTRS_Archive_19790021039) |

This is a private learning project and has no connection to NASA. The code is under the [MIT licence](LICENSE).

| Method | Source |
|---|---|
| GraphRAG | arXiv [2404.16130](https://arxiv.org/abs/2404.16130) |
| Corrective RAG, the idea behind the second chance | arXiv [2401.15884](https://arxiv.org/abs/2401.15884) |
| Faithfulness and context metrics | RAGAS, arXiv [2309.15217](https://arxiv.org/abs/2309.15217) |
| LLM as a judge | arXiv [2306.05685](https://arxiv.org/abs/2306.05685) |
| HyDE | arXiv [2212.10496](https://arxiv.org/abs/2212.10496) |
| Contextual retrieval | [Anthropic, 2024](https://www.anthropic.com/news/contextual-retrieval) |
