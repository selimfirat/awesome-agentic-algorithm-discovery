<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" alt="Awesome Agentic Algorithm Discovery" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://img.shields.io/badge/awesome-Algorithm%20Discovery-0F766E?style=flat-square&labelColor=111827" alt="Awesome Agentic Algorithm Discovery"></a>
  <a href="#papers"><img src="https://img.shields.io/badge/papers-12-0F766E?style=flat-square&labelColor=111827" alt="Papers"></a>
  <a href="#open-source-repositories"><img src="https://img.shields.io/badge/repos-13-0F766E?style=flat-square&labelColor=111827" alt="Open-Source Repositories"></a>
  <a href="#updates"><img src="https://img.shields.io/badge/updated-2026--12--14-0F766E?style=flat-square&labelColor=111827" alt="Last Updated"></a>
  <a href="https://github.com/selimfirat/awesome-agentic-algorithm-discovery/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/selimfirat/awesome-agentic-algorithm-discovery/ci.yml?branch=main&label=checks&style=flat-square&color=0F766E&labelColor=111827" alt="Repo Integrity Checks"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-0F766E?style=flat-square&labelColor=111827" alt="License: CC0-1.0"></a>
</p>

Curated list of papers, benchmarks, and repositories on **Algorithm Discovery**.

## Contents

- [Papers](#papers)
  - [Evolutionary Program Search & Coding Agents](#evolutionary-program-search-coding-agents) (4)
  - [LLM-Driven Heuristic & Metaheuristic Design](#llm-driven-heuristic-metaheuristic-design) (5)
  - [Self-Improving Agent Architectures & Surveys](#self-improving-agent-architectures-surveys) (3)
- [Open-Source Repositories](#open-source-repositories) (13)
  - [Open-Source Discovery Engines](#open-source-discovery-engines)
  - [Paper Implementations](#paper-implementations)
- [Scope and Inclusion Criteria](#scope-and-inclusion-criteria)
- [Data Files](#data-files)
- [Updates](#updates)
- [Contributing](#contributing)

## Papers

### Evolutionary Program Search & Coding Agents

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Mathematical discoveries from program search with large language models**](https://doi.org/10.1038/s41586-023-06924-6) | Nature | Pairs a pretrained LLM with an island-based evolutionary program database and deterministic evaluator to discover new cap-set and bin-packing constructions. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1038/s41586-023-06924-6) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/google-deepmind/funsearch) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/2.6k-0F766E?style=flat-square" alt="2.6k"></a> |
| [**AlphaEvolve: A coding agent for scientific and algorithmic discovery**](https://arxiv.org/abs/2506.13131) | arXiv | Evolves full multi-file codebases via LLM diffs and automated evaluators to improve matrix multiplication, scheduling, and kernel optimization. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2506.13131) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2506.13131) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/google-deepmind/alphaevolve_results) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/1.9k-0F766E?style=flat-square" alt="1.9k"></a> |
| [**Scientific Algorithm Discovery by Augmenting AlphaEvolve with Deep Research**](https://arxiv.org/abs/2510.06056) | arXiv | Augments evolutionary coding agents with targeted literature retrieval to seed and guide scientific algorithm discovery. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.06056) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2510.06056) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/liugangcode/deepevolve) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/33-0F766E?style=flat-square" alt="33"></a> |
| [**Improving the matrix multiplication exponent with modern optimization and AlphaEvolve**](https://arxiv.org/abs/2608.16884) | arXiv | Combines modern continuous optimization with AlphaEvolve program search to tighten upper bounds on the matrix multiplication exponent. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.16884) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2608.16884) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/olliepro/LeanMMBound) | <a><img src="https://img.shields.io/badge/2026-111827?style=flat-square" alt="2026"></a> | <a><img src="https://img.shields.io/badge/26-0F766E?style=flat-square" alt="26"></a> |

### LLM-Driven Heuristic & Metaheuristic Design

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Evolution of Heuristics: Towards Efficient Automatic Algorithm Design Using Large Language Model**](https://arxiv.org/abs/2401.02051) | ICML | Co-evolves natural-language algorithm thoughts and executable code simultaneously to synthesize combinatorial optimization heuristics. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2401.02051) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2401.02051) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/FeiLiu36/EoH) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/639-0F766E?style=flat-square" alt="639"></a> |
| [**ReEvo: Large Language Models as Hyper-Heuristics with Reflective Evolution**](https://arxiv.org/abs/2402.01145) | NeurIPS | Introduces short- and long-term verbal reflection inside an evolutionary hyper-heuristic loop for combinatorial optimization. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2402.01145) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2402.01145) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ai4co/reevo) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/609-0F766E?style=flat-square" alt="609"></a> |
| [**LLaMEA: A Large Language Model Evolutionary Algorithm for Automatically Generating Metaheuristics**](https://arxiv.org/abs/2405.20132) | IEEE Transactions on Evolutionary Computation | Generates and iteratively mutates complete black-box optimization metaheuristics evaluated on BBOB benchmarks. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2405.20132) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2405.20132) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/XAI-liacs/LLaMEA) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/323-0F766E?style=flat-square" alt="323"></a> |
| [**Monte Carlo Tree Search for Comprehensive Exploration in LLM-Based Automatic Heuristic Design**](https://arxiv.org/abs/2501.08603) | ICML | Replaces population-only selection with Monte Carlo Tree Search to preserve and explore diverse heuristic lineages. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2501.08603) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2501.08603) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/XuzhaoLi/ro-arxiv-daily) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/175-0F766E?style=flat-square" alt="175"></a> |
| [**FunBO: Discovering Acquisition Functions for Bayesian Optimization with FunSearch**](https://arxiv.org/abs/2406.04824) | ICML | Applies FunSearch evolutionary program search to discover acquisition functions tailored to Bayesian optimization benchmarks. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2406.04824) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2406.04824) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/theneao/CV-SAR-Seg-arxiv-daily) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/37-0F766E?style=flat-square" alt="37"></a> |

### Self-Improving Agent Architectures & Surveys

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Automated Design of Agentic Systems**](https://arxiv.org/abs/2408.08435) | ICLR | Uses a meta-agent search loop to invent and archive executable agent architectures in code. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2408.08435) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2408.08435) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ShengranHu/ADAS) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/964-0F766E?style=flat-square" alt="964"></a> |
| [**Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents**](https://arxiv.org/abs/2505.22954) | SuperIntelligence - Robotics - Safety & Alignment | Maintains an open-ended archive of self-modifying coding agents validated empirically on software engineering benchmarks. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.22954) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2505.22954) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/jennyzzt/dgm) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/585-0F766E?style=flat-square" alt="585"></a> |
| [**A Systematic Survey on Large Language Models for Algorithm Design**](https://arxiv.org/abs/2410.14716) | ACM Computing Surveys | Reviews LLM-assisted heuristic design, evolutionary program search, and automated algorithm synthesis across optimization domains. | [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2410.14716) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2410.14716) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/FeiLiu36/LLM4AlgorithmDesign) | <a><img src="https://img.shields.io/badge/2026-111827?style=flat-square" alt="2026"></a> | <a><img src="https://img.shields.io/badge/187-0F766E?style=flat-square" alt="187"></a> |

## Open-Source Repositories

Official paper implementations and core open-source libraries ordered by GitHub stars within each subsection.

### Open-Source Discovery Engines

| Repository | Description | Stars |
| :--- | :--- | :---: |
| [**algorithmicsuperintelligence/openevolve**](https://github.com/algorithmicsuperintelligence/openevolve) | Open-source implementation of AlphaEvolve for evolutionary code and algorithm discovery. | <a><img src="https://img.shields.io/badge/%E2%98%85-8k-0F766E?style=flat-square&labelColor=111827" alt="★ 8k"></a> |

### Paper Implementations

| Repository | Paper | Focus | Stars |
| :--- | :--- | :--- | :---: |
| [**jennyzzt/dgm**](https://github.com/jennyzzt/dgm) | [DGM](https://arxiv.org/abs/2505.22954) | Maintains an open-ended archive of self-modifying coding agents validated empirically on software engineering benchmarks. | <a><img src="https://img.shields.io/badge/%E2%98%85-2.6k-0F766E?style=flat-square&labelColor=111827" alt="★ 2.6k"></a> |
| [**ShengranHu/ADAS**](https://github.com/ShengranHu/ADAS) | [ADAS](https://arxiv.org/abs/2408.08435) | Uses a meta-agent search loop to invent and archive executable agent architectures in code. | <a><img src="https://img.shields.io/badge/%E2%98%85-1.7k-0F766E?style=flat-square&labelColor=111827" alt="★ 1.7k"></a> |
| [**google-deepmind/funsearch**](https://github.com/google-deepmind/funsearch) | [FunSearch](https://doi.org/10.1038/s41586-023-06924-6) | Pairs a pretrained LLM with an island-based evolutionary program database and deterministic evaluator to discover new cap-set and bin-packing constructions. | <a><img src="https://img.shields.io/badge/%E2%98%85-1.2k-0F766E?style=flat-square&labelColor=111827" alt="★ 1.2k"></a> |
| [**FeiLiu36/LLM4AlgorithmDesign**](https://github.com/FeiLiu36/LLM4AlgorithmDesign) | [LLM4AD Survey](https://arxiv.org/abs/2410.14716) | Reviews LLM-assisted heuristic design, evolutionary program search, and automated algorithm synthesis across optimization domains. | <a><img src="https://img.shields.io/badge/%E2%98%85-415-0F766E?style=flat-square&labelColor=111827" alt="★ 415"></a> |
| [**FeiLiu36/EoH**](https://github.com/FeiLiu36/EoH) | [EoH](https://arxiv.org/abs/2401.02051) | Co-evolves natural-language algorithm thoughts and executable code simultaneously to synthesize combinatorial optimization heuristics. | <a><img src="https://img.shields.io/badge/%E2%98%85-385-0F766E?style=flat-square&labelColor=111827" alt="★ 385"></a> |
| [**ai4co/reevo**](https://github.com/ai4co/reevo) | [ReEvo](https://arxiv.org/abs/2402.01145) | Introduces short- and long-term verbal reflection inside an evolutionary hyper-heuristic loop for combinatorial optimization. | <a><img src="https://img.shields.io/badge/%E2%98%85-313-0F766E?style=flat-square&labelColor=111827" alt="★ 313"></a> |
| [**google-deepmind/alphaevolve_results**](https://github.com/google-deepmind/alphaevolve_results) | [AlphaEvolve](https://arxiv.org/abs/2506.13131) | Evolves full multi-file codebases via LLM diffs and automated evaluators to improve matrix multiplication, scheduling, and kernel optimization. | <a><img src="https://img.shields.io/badge/%E2%98%85-312-0F766E?style=flat-square&labelColor=111827" alt="★ 312"></a> |
| [**liugangcode/deepevolve**](https://github.com/liugangcode/deepevolve) | [AlphaEvolve + Deep Research](https://arxiv.org/abs/2510.06056) | Augments evolutionary coding agents with targeted literature retrieval to seed and guide scientific algorithm discovery. | <a><img src="https://img.shields.io/badge/%E2%98%85-147-0F766E?style=flat-square&labelColor=111827" alt="★ 147"></a> |
| [**XAI-liacs/LLaMEA**](https://github.com/XAI-liacs/LLaMEA) | [LLaMEA](https://arxiv.org/abs/2405.20132) | Generates and iteratively mutates complete black-box optimization metaheuristics evaluated on BBOB benchmarks. | <a><img src="https://img.shields.io/badge/%E2%98%85-138-0F766E?style=flat-square&labelColor=111827" alt="★ 138"></a> |
| [**XuzhaoLi/ro-arxiv-daily**](https://github.com/XuzhaoLi/ro-arxiv-daily) | [MCTS-AHD](https://arxiv.org/abs/2501.08603) | Replaces population-only selection with Monte Carlo Tree Search to preserve and explore diverse heuristic lineages. | <a><img src="https://img.shields.io/badge/%E2%98%85-36-0F766E?style=flat-square&labelColor=111827" alt="★ 36"></a> |
| [**theneao/CV-SAR-Seg-arxiv-daily**](https://github.com/theneao/CV-SAR-Seg-arxiv-daily) | [FunBO](https://arxiv.org/abs/2406.04824) | Applies FunSearch evolutionary program search to discover acquisition functions tailored to Bayesian optimization benchmarks. | <a><img src="https://img.shields.io/badge/%E2%98%85-4-0F766E?style=flat-square&labelColor=111827" alt="★ 4"></a> |
| [**olliepro/LeanMMBound**](https://github.com/olliepro/LeanMMBound) | [AlphaEvolve-MM](https://arxiv.org/abs/2608.16884) | Combines modern continuous optimization with AlphaEvolve program search to tighten upper bounds on the matrix multiplication exponent. | <a><img src="https://img.shields.io/badge/%E2%98%85-1-0F766E?style=flat-square&labelColor=111827" alt="★ 1"></a> |

## Scope and Inclusion Criteria

Included entries directly study at least one of the following areas:
- Evolutionary program search with LLMs guided by automated evaluators (FunSearch, AlphaEvolve, OpenEvolve)
- Automatic heuristic, metaheuristic, and optimization algorithm design via LLMs (EoH, ReEvo, LLaMEA, FunBO)
- Open-ended self-improving coding agents and automated agentic system design
- Surveys and benchmarks strictly focused on LLM-based algorithm and heuristic discovery

General-purpose chat agents, autonomous literature-review bots, and standard code-completion benchmarks without iterative algorithmic discovery are excluded.

## FAQ

**What is agentic algorithm discovery?**  
Agentic algorithm discovery pairs LLMs or coding agents with automated evaluators and evolutionary or tree-search loops to synthesize, mutate, and verify new algorithms, heuristics, and mathematical constructions.

**What open-source implementations exist for evolutionary algorithm discovery?**  
OpenEvolve (algorithmicsuperintelligence/openevolve), FunSearch (google-deepmind/funsearch), EoH (FeiLiu36/EoH), ReEvo (ai4co/reevo), LLaMEA (XAI-liacs/LLaMEA), and DGM (jennyzzt/dgm) provide runnable open-source frameworks.

**Where can AI agents and scripts access machine-readable data?**  
Use llms.txt for an agent index, llms-full.txt for a single-file badge-free Markdown digest, catalog.jsonld for Schema.org linked data, papers.json and repos.json for JSON arrays, or papers.bib for BibTeX.

## Data Files & AI Agents

- [`llms.txt`](./llms.txt): Concise index following the `llmstxt.org` specification for AI agents and RAG pipelines.
- [`llms-full.txt`](./llms-full.txt): Complete, badge-free single-file Markdown digest of every paper, repository, benchmark, and FAQ.
- [`catalog.jsonld`](./catalog.jsonld): Schema.org JSON-LD graph (`Dataset`, `ScholarlyArticle`, `SoftwareSourceCode`, `FAQPage`).
- [`papers.json`](./papers.json): Machine-readable metadata for all papers (title, authors, year, OpenAlex citation count, venue, arXiv ID, DOI, code URL, category, and summary).
- [`repos.json`](./repos.json): Machine-readable metadata for all open-source repositories (slug, URL, GitHub star count, category, and description).
- [`papers.bib`](./papers.bib): BibTeX entries ready for LaTeX, Zotero, or JabRef.

## Updates

Citation counts (OpenAlex), repository star counts (GitHub), and newly published implementations are refreshed automatically on a recurring schedule, with structural and link integrity verified via `scripts/validate_catalog.py`.

## Contributing

To suggest a missing paper, implementation, or correction, open an issue or pull request following [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

This repository is dedicated to the public domain under [CC0 1.0 Universal](./LICENSE).
