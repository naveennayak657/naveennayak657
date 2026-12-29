<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/source-dark.svg" />
  <img src="./assets/source-light.svg" alt="NAVEEN V: AI Engineer/Gen AI Engineer" width="100%" />
</picture>

I build Python tools that solve real problems in ML operations, clinical workflows, and financial services. My work focuses on making language models trustworthy: detecting when they contradict source documents, auditing their judges for bias, and catching data quality issues before they reach production. I combine retrieval, statistical validation, and LLM capabilities to deliver tools that teams actually use.

```ts
const naveen: Engineer = {
  name: "NAVEEN V",
  role: "AI Engineer/Gen AI Engineer",
  company: "BCBSM",
  yearsShipping: 6,
  languages: ["Python", "Jinja"],
  stack: ["typescript", "django", "fastapi", "postgresql", "mongodb", "mysql", "docker", "kubernetes"],
  focus: "Generative AI systems at BCBSM",
  career: [
    { at: "BCBSM", role: "AI Engineer/Gen AI Engineer", when: "Feb 2025 – Present" },
    { at: "Temenos", role: "Jr Data Scientist", when: "Jun 2021 – Nov 2022" },
    { at: "Temenos", role: "ML Engineer Intern", when: "Dec 2020 – May 2021" },
  ],
  education: "Master’s in Computer Science, SUNY Polytechnic Institute, NY",
};
```

## `projects.map(explain)`

<details>
<summary><code>corpus_deduplicator()</code> removes near-duplicates from fine-tuning datasets</summary>

Identifies and removes near-duplicate documents from ML training corpora while flagging evaluation items that have near-copies in training data.

- Detects semantic duplicates across document collections
- Flags evaluation contamination before model training
- Built with NumPy and property-based testing

</details>

<details>
<summary><code>chartfaith()</code> validates clinical LLM outputs against source documents</summary>

Checks discharge summaries drafted by language models against encounter notes to surface factual contradictions before clinicians review them.

- Retrieves relevant encounter passages for each claim
- Reports only contradictions tied to source text
- Built with scikit-learn, Jinja templating, and Typer CLI

</details>

<details>
<summary><code>judgeaudit()</code> measures LLM judge bias and recalibrates win rates</summary>

Audits language model judges for systematic bias and agreement with human labels, then recalculates release win rates with answer lengths equalized.

- Computes statistical agreement metrics across judge pairs
- Detects length-based bias in model comparisons
- Recalculates win rates with controlled conditions

</details>

<details>
<summary><code>manifestfix()</code> extracts and repairs shipping manifest data</summary>

Extracts structured manifest data using an LLM, validates against business rules, and repairs violations before human review.

- Parses unstructured manifest documents with LLM extraction
- Validates against configurable rule sets
- Auto-repairs common violations

</details>

<details>
<summary><code>routeset()</code> routes complaints with uncertainty quantification</summary>

Routes incoming complaints to bank operations queues using conformal prediction, returning plausible destinations and auto-routing only high-confidence cases.

- Applies conformal prediction for uncertainty-aware routing
- Returns multiple plausible queues when uncertain
- Auto-routes only unambiguous cases

</details>

<details>
<summary><code>checkpoint_resumer()</code> verifies bit-for-bit training recovery</summary>

PyTorch reference trainer that validates checkpoint recovery after simulated training interruptions.

- Simulates training interruptions and resumption
- Verifies bit-for-bit checkpoint consistency
- Tests with real PyTorch models and optimizers

</details>

## `CHANGELOG.md`

### v3.0 · BCBSM
*Feb 2025 – Present*

### v2.0 · Temenos
*June 2021 – Nov 2022*

### v1.0 · Temenos
*Dec 2020 – May 2021*

**Added** ML Engineer Intern role

### Education
**Master's in Computer Science** · SUNY Polytechnic Institute, NY · *Jan 2023 – Dec 2024*

**Bachelor's in Computer Science** · JNTU Hyderabad · *June 2018 – May 2022*

## `npm ls --depth=0`

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,django,fastapi,postgres,mongodb,mysql,docker,kubernetes,aws,tensorflow,pytorch,graphql&theme=dark&perline=8" alt="py, ts, django, fastapi, postgres, mongodb, mysql, docker, kubernetes, aws, tensorflow, pytorch, graphql" />
</p>

## `contact()`

[`email`](mailto:naveenvishla@gmail.com) · [`github`](https://github.com/naveennayak657)

## Projects

- [corpus-deduplicator](https://github.com/naveennayak657/corpus-deduplicator) — A Python tool for ML teams that removes near-duplicate fine-tuning documents and flags evaluation items with near-copies in training data.
- [chartfaith](https://github.com/naveennayak657/chartfaith) — A Python tool for clinical documentation teams that checks LLM-drafted discharge-summary claims against encounter notes for factual contradictions.
- [judgeaudit](https://github.com/naveennayak657/judgeaudit) — A Python tool for ML teams that audits LLM judges for bias and human-label agreement, then recalculates release win rates with answer lengths equalised.
- [manifestfix](https://github.com/naveennayak657/manifestfix) — A Python tool for freight forwarders that extracts manifest data with an LLM, validates it, and repairs rule violations before review.
- [checkpoint-resumer](https://github.com/naveennayak657/checkpoint-resumer) — A PyTorch reference trainer helps ML platform teams verify bit-for-bit checkpoint recovery after simulated interruptions.
- [endstate](https://github.com/naveennayak657/endstate) — A deterministic evaluation harness for teams testing travel-rebooking agents against booking outcomes, fare-rule violations, and repeated-trial reliability.
- [routeset](https://github.com/naveennayak657/routeset) — A complaint-routing tool for bank operations teams that uses conformal prediction to return plausible queues and auto-routes only unambiguous cases.
- [label-noise-fixer](https://github.com/naveennayak657/label-noise-fixer)
- [clauseanchor](https://github.com/naveennayak657/clauseanchor) — A Python tool for in-house legal teams that reviews contracts against a negotiation playbook and reports only findings anchored to verifiable text.
- [quantfrontier](https://github.com/naveennayak657/quantfrontier) — A quantisation quality/latency frontier measured on downstream tasks and output divergence rather than perplexity, using real integer quantisation on a small…
