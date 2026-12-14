<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" alt="Awesome Agentic Algorithm Discovery" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://img.shields.io/badge/awesome-Algorithm%20Discovery-0F766E?style=flat-square&labelColor=111827" alt="Awesome Agentic Algorithm Discovery"></a>
  <a href="#papers"><img src="https://img.shields.io/badge/papers-18-0F766E?style=flat-square&labelColor=111827" alt="Papers"></a>
  <a href="#open-source-repositories"><img src="https://img.shields.io/badge/repos-18-0F766E?style=flat-square&labelColor=111827" alt="Open-Source Repositories"></a>
  <a href="#updates"><img src="https://img.shields.io/badge/updated-2026--12--14-0F766E?style=flat-square&labelColor=111827" alt="Last Updated"></a>
  <a href="https://github.com/selimfirat/awesome-agentic-algorithm-discovery/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/selimfirat/awesome-agentic-algorithm-discovery/ci.yml?branch=main&label=checks&style=flat-square&color=0F766E&labelColor=111827" alt="Repo Integrity Checks"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-0F766E?style=flat-square&labelColor=111827" alt="License: CC0-1.0"></a>
</p>

Curated list of papers, benchmarks, and repositories on **Algorithm Discovery**.

## Contents

- [Papers](#papers)
  - [Evolutionary Program Search & Coding Agents](#evolutionary-program-search-coding-agents) (5)
  - [LLM-Driven Heuristic & Metaheuristic Design](#llm-driven-heuristic-metaheuristic-design) (8)
  - [Self-Improving Agent Architectures & Surveys](#self-improving-agent-architectures-surveys) (5)
- [Open-Source Repositories](#open-source-repositories) (18)
  - [Open-Source Discovery Engines](#open-source-discovery-engines)
  - [Paper Implementations](#paper-implementations)
- [Datasets & Benchmarks](#datasets--benchmarks) (2)
- [Scope and Inclusion Criteria](#scope-and-inclusion-criteria)
- [FAQ](#faq)
- [Data Files & AI Agents](#data-files--ai-agents)
- [Updates](#updates)
- [Contributing](#contributing)

## Papers

### Evolutionary Program Search & Coding Agents

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Mathematical discoveries from program search with large language models**](https://doi.org/10.1038/s41586-023-06924-6) | Nature | Pairs a pretrained LLM with an island-based evolutionary program database and deterministic evaluator to discover new cap-set and bin-packing constructions. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1038/s41586-023-06924-6) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/google-deepmind/funsearch) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/2.6k-0F766E?style=flat-square" alt="2.6k"></a> |
| [**AlphaEvolve: A coding agent for scientific and algorithmic discovery**](https://arxiv.org/abs/2506.13131) | arXiv | Evolves full multi-file codebases via LLM diffs and automated evaluators to improve matrix multiplication, scheduling, and kernel optimization. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2506.13131) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2506.13131) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/google-deepmind/alphaevolve_results) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/1.9k-0F766E?style=flat-square" alt="1.9k"></a> |
| [**GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning**](https://arxiv.org/abs/2507.19457) | ICLR | Uses natural-language reflection over execution traces to evolve compound AI system prompts with fewer rollouts than RL baselines. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2507.19457) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2507.19457) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/gepa-ai/gepa) | <a><img src="https://img.shields.io/badge/2026-111827?style=flat-square" alt="2026"></a> | <a><img src="https://img.shields.io/badge/896-0F766E?style=flat-square" alt="896"></a> |
| [**Scientific Algorithm Discovery by Augmenting AlphaEvolve with Deep Research**](https://arxiv.org/abs/2510.06056) | arXiv | Augments evolutionary coding agents with targeted literature retrieval to seed and guide scientific algorithm discovery. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.06056) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2510.06056) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/liugangcode/deepevolve) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/33-0F766E?style=flat-square" alt="33"></a> |
| [**Improving the matrix multiplication exponent with modern optimization and AlphaEvolve**](https://arxiv.org/abs/2608.16884) | arXiv | Combines modern continuous optimization with AlphaEvolve program search to tighten upper bounds on the matrix multiplication exponent. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.16884) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2608.16884) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/olliepro/LeanMMBound) | <a><img src="https://img.shields.io/badge/2026-111827?style=flat-square" alt="2026"></a> | <a><img src="https://img.shields.io/badge/26-0F766E?style=flat-square" alt="26"></a> |

### LLM-Driven Heuristic & Metaheuristic Design

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Evolution of Heuristics: Towards Efficient Automatic Algorithm Design Using Large Language Model**](https://arxiv.org/abs/2401.02051) | ICML | Co-evolves natural-language algorithm thoughts and executable code simultaneously to synthesize combinatorial optimization heuristics. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2401.02051) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2401.02051) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/FeiLiu36/EoH) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/639-0F766E?style=flat-square" alt="639"></a> |
| [**ReEvo: Large Language Models as Hyper-Heuristics with Reflective Evolution**](https://doi.org/10.52202/079017-1381) | NeurIPS | Introduces short- and long-term verbal reflection inside an evolutionary hyper-heuristic loop for combinatorial optimization. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.52202/079017-1381) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2402.01145) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2402.01145) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ai4co/reevo) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/609-0F766E?style=flat-square" alt="609"></a> |
| [**LLaMEA: A Large Language Model Evolutionary Algorithm for Automatically Generating Metaheuristics**](https://doi.org/10.1109/tevc.2024.3497793) | IEEE TEVC | Generates and iteratively mutates complete black-box optimization metaheuristics evaluated on BBOB benchmarks. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/tevc.2024.3497793) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2405.20132) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2405.20132) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/XAI-liacs/LLaMEA) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/323-0F766E?style=flat-square" alt="323"></a> |
| [**Monte Carlo Tree Search for Comprehensive Exploration in LLM-Based Automatic Heuristic Design**](https://arxiv.org/abs/2501.08603) | ICML | Replaces population-only selection with Monte Carlo Tree Search to preserve and explore diverse heuristic lineages. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2501.08603) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2501.08603) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/zz1358m/MCTS-AHD-master) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/175-0F766E?style=flat-square" alt="175"></a> |
| [**Multi-Objective Evolution of Heuristic Using Large Language Model**](https://doi.org/10.1609/aaai.v39i25.34922) | AAAI | Extends evolutionary heuristic search with dominance-dissimilarity selection to discover Pareto-optimal heuristics across accuracy and runtime. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1609/aaai.v39i25.34922) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2409.16867) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2409.16867) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/Optima-CityU/LLM4AD) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/140-0F766E?style=flat-square" alt="140"></a> |
| [**Understanding the Importance of Evolutionary Search in Automated Heuristic Design with Large Language Models**](https://doi.org/10.1007/978-3-031-70068-2_12) | Science | Ablates population management, mutation operators, and evolutionary selection in LLM-driven heuristic generation on combinatorial tasks. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1007/978-3-031-70068-2_12) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2407.10873) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2407.10873) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/zhichao-lu/llm-eps) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/77-0F766E?style=flat-square" alt="77"></a> |
| [**FunBO: Discovering Acquisition Functions for Bayesian Optimization with FunSearch**](https://arxiv.org/abs/2406.04824) | ICML | Applies FunSearch evolutionary program search to discover acquisition functions tailored to Bayesian optimization benchmarks. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2406.04824) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2406.04824) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/37-0F766E?style=flat-square" alt="37"></a> |
| [**Planning of Heuristics: Strategic Planning on Large Language Models with Monte Carlo Tree Search for Automating Heuristic Optimization**](https://arxiv.org/abs/2502.11422) | arXiv | Replaces uniform evolutionary mutation with Monte Carlo tree search over high-level heuristic refinement plans. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2502.11422) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2502.11422) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/hacklesequine-0a/spine) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/19-0F766E?style=flat-square" alt="19"></a> |

### Self-Improving Agent Architectures & Surveys

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery**](https://arxiv.org/abs/2408.06292) | arXiv | Automates hypothesis generation, experiment coding, empirical execution, and manuscript review in an end-to-end LLM research loop. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2408.06292) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2408.06292) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/SakanaAI/AI-Scientist) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/2.1k-0F766E?style=flat-square" alt="2.1k"></a> |
| [**Automated Design of Agentic Systems**](https://arxiv.org/abs/2408.08435) | ICLR | Uses a meta-agent search loop to invent and archive executable agent architectures in code. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2408.08435) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2408.08435) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ShengranHu/ADAS) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/964-0F766E?style=flat-square" alt="964"></a> |
| [**Agent Laboratory: Using LLM Agents as Research Assistants**](https://doi.org/10.18653/v1/2025.findings-emnlp.320) | ACL | Coordinates specialized literature, experimentation, and report-writing LLM agents to execute iterative machine learning workflows. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.18653/v1/2025.findings-emnlp.320) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2501.04227) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2501.04227) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/SamuelSchmidgall/AgentLaboratory) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/808-0F766E?style=flat-square" alt="808"></a> |
| [**Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents**](https://doi.org/10.70777/si.v2i3.15063) | arXiv | Maintains an open-ended archive of self-modifying coding agents validated empirically on software engineering benchmarks. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.70777/si.v2i3.15063) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.22954) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2505.22954) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/jennyzzt/dgm) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/585-0F766E?style=flat-square" alt="585"></a> |
| [**A Systematic Survey on Large Language Models for Algorithm Design**](https://doi.org/10.1145/3787585) | ACM CSUR | Reviews LLM-assisted heuristic design, evolutionary program search, and automated algorithm synthesis across optimization domains. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1145/3787585) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2410.14716) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2410.14716) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/FeiLiu36/LLM4AlgorithmDesign) | <a><img src="https://img.shields.io/badge/2026-111827?style=flat-square" alt="2026"></a> | <a><img src="https://img.shields.io/badge/187-0F766E?style=flat-square" alt="187"></a> |

## Open-Source Repositories

Official paper implementations and core open-source libraries ordered by GitHub stars within each subsection.

### Open-Source Discovery Engines

| Repository | Description | Stars |
| :--- | :--- | :---: |
| [**algorithmicsuperintelligence/openevolve**](https://github.com/algorithmicsuperintelligence/openevolve) | Open-source implementation of AlphaEvolve for evolutionary code and algorithm discovery. | <a><img src="https://img.shields.io/badge/%E2%98%85-8k-0F766E?style=flat-square&labelColor=111827" alt="★ 8k"></a> |

### Paper Implementations

| Repository | Paper | Focus | Stars |
| :--- | :--- | :--- | :---: |
| [**SakanaAI/AI-Scientist**](https://github.com/SakanaAI/AI-Scientist) | [The AI Scientist](https://arxiv.org/abs/2408.06292) | Automates hypothesis generation, experiment coding, empirical execution, and manuscript review in an end-to-end LLM research loop. | <a><img src="https://img.shields.io/badge/%E2%98%85-15.1k-0F766E?style=flat-square&labelColor=111827" alt="★ 15.1k"></a> |
| [**gepa-ai/gepa**](https://github.com/gepa-ai/gepa) | [GEPA](https://arxiv.org/abs/2507.19457) | Uses natural-language reflection over execution traces to evolve compound AI system prompts with fewer rollouts than RL baselines. | <a><img src="https://img.shields.io/badge/%E2%98%85-7.8k-0F766E?style=flat-square&labelColor=111827" alt="★ 7.8k"></a> |
| [**SamuelSchmidgall/AgentLaboratory**](https://github.com/SamuelSchmidgall/AgentLaboratory) | [Agent Laboratory](https://arxiv.org/abs/2501.04227) | Coordinates specialized literature, experimentation, and report-writing LLM agents to execute iterative machine learning workflows. | <a><img src="https://img.shields.io/badge/%E2%98%85-6k-0F766E?style=flat-square&labelColor=111827" alt="★ 6k"></a> |
| [**jennyzzt/dgm**](https://github.com/jennyzzt/dgm) | [DGM](https://arxiv.org/abs/2505.22954) | Official implementation of the Darwin Godel Machine for open-ended self-improving coding agents. | <a><img src="https://img.shields.io/badge/%E2%98%85-2.6k-0F766E?style=flat-square&labelColor=111827" alt="★ 2.6k"></a> |
| [**ShengranHu/ADAS**](https://github.com/ShengranHu/ADAS) | [ADAS](https://arxiv.org/abs/2408.08435) | Official implementation of Automated Design of Agentic Systems (ICLR 2025). | <a><img src="https://img.shields.io/badge/%E2%98%85-1.7k-0F766E?style=flat-square&labelColor=111827" alt="★ 1.7k"></a> |
| [**google-deepmind/funsearch**](https://github.com/google-deepmind/funsearch) | [FunSearch](https://doi.org/10.1038/s41586-023-06924-6) | Official reference repository for FunSearch mathematical discoveries via LLM program search. | <a><img src="https://img.shields.io/badge/%E2%98%85-1.2k-0F766E?style=flat-square&labelColor=111827" alt="★ 1.2k"></a> |
| [**Optima-CityU/LLM4AD**](https://github.com/Optima-CityU/LLM4AD) | [MEoH](https://arxiv.org/abs/2409.16867) | Extends evolutionary heuristic search with dominance-dissimilarity selection to discover Pareto-optimal heuristics across accuracy and runtime. | <a><img src="https://img.shields.io/badge/%E2%98%85-815-0F766E?style=flat-square&labelColor=111827" alt="★ 815"></a> |
| [**FeiLiu36/LLM4AlgorithmDesign**](https://github.com/FeiLiu36/LLM4AlgorithmDesign) | [LLM4AD Survey](https://arxiv.org/abs/2410.14716) | Reviews LLM-assisted heuristic design, evolutionary program search, and automated algorithm synthesis across optimization domains. | <a><img src="https://img.shields.io/badge/%E2%98%85-415-0F766E?style=flat-square&labelColor=111827" alt="★ 415"></a> |
| [**FeiLiu36/EoH**](https://github.com/FeiLiu36/EoH) | [EoH](https://arxiv.org/abs/2401.02051) | Official implementation of Evolution of Heuristics (ICML 2024) for LLM-based algorithm design. | <a><img src="https://img.shields.io/badge/%E2%98%85-385-0F766E?style=flat-square&labelColor=111827" alt="★ 385"></a> |
| [**ai4co/reevo**](https://github.com/ai4co/reevo) | [ReEvo](https://arxiv.org/abs/2402.01145) | Official implementation of ReEvo (NeurIPS 2024) reflective evolutionary hyper-heuristics. | <a><img src="https://img.shields.io/badge/%E2%98%85-313-0F766E?style=flat-square&labelColor=111827" alt="★ 313"></a> |
| [**google-deepmind/alphaevolve_results**](https://github.com/google-deepmind/alphaevolve_results) | [AlphaEvolve](https://arxiv.org/abs/2506.13131) | Evolves full multi-file codebases via LLM diffs and automated evaluators to improve matrix multiplication, scheduling, and kernel optimization. | <a><img src="https://img.shields.io/badge/%E2%98%85-312-0F766E?style=flat-square&labelColor=111827" alt="★ 312"></a> |
| [**liugangcode/deepevolve**](https://github.com/liugangcode/deepevolve) | [AlphaEvolve + Deep Research](https://arxiv.org/abs/2510.06056) | Augments evolutionary coding agents with targeted literature retrieval to seed and guide scientific algorithm discovery. | <a><img src="https://img.shields.io/badge/%E2%98%85-147-0F766E?style=flat-square&labelColor=111827" alt="★ 147"></a> |
| [**XAI-liacs/LLaMEA**](https://github.com/XAI-liacs/LLaMEA) | [LLaMEA](https://arxiv.org/abs/2405.20132) | Official implementation of LLaMEA for automatically generating black-box optimization metaheuristics. | <a><img src="https://img.shields.io/badge/%E2%98%85-138-0F766E?style=flat-square&labelColor=111827" alt="★ 138"></a> |
| [**zz1358m/MCTS-AHD-master**](https://github.com/zz1358m/MCTS-AHD-master) | [MCTS-AHD](https://arxiv.org/abs/2501.08603) | Replaces population-only selection with Monte Carlo Tree Search to preserve and explore diverse heuristic lineages. | <a><img src="https://img.shields.io/badge/%E2%98%85-92-0F766E?style=flat-square&labelColor=111827" alt="★ 92"></a> |
| [**zhichao-lu/llm-eps**](https://github.com/zhichao-lu/llm-eps) | [Evolutionary Search in AHD](https://arxiv.org/abs/2407.10873) | Ablates population management, mutation operators, and evolutionary selection in LLM-driven heuristic generation on combinatorial tasks. | <a><img src="https://img.shields.io/badge/%E2%98%85-13-0F766E?style=flat-square&labelColor=111827" alt="★ 13"></a> |
| [**olliepro/LeanMMBound**](https://github.com/olliepro/LeanMMBound) | [AlphaEvolve-MM](https://arxiv.org/abs/2608.16884) | Combines modern continuous optimization with AlphaEvolve program search to tighten upper bounds on the matrix multiplication exponent. | <a><img src="https://img.shields.io/badge/%E2%98%85-1-0F766E?style=flat-square&labelColor=111827" alt="★ 1"></a> |
| [**hacklesequine-0a/spine**](https://github.com/hacklesequine-0a/spine) | [PoH](https://arxiv.org/abs/2502.11422) | Replaces uniform evolutionary mutation with Monte Carlo tree search over high-level heuristic refinement plans. | <a><img src="https://img.shields.io/badge/%E2%98%85-0-0F766E?style=flat-square&labelColor=111827" alt="★ 0"></a> |

## Datasets & Benchmarks

| Benchmark | Type | Focus |
| :--- | :--- | :--- |
| [**COCO / BBOB**](https://github.com/numbbo/coco) | Continuous Optimization Benchmark | Standardized black-box optimization testbed widely used to evaluate LLM-discovered evolutionary and continuous heuristics. |
| [**LLM4AD**](https://github.com/Optima-CityU/LLM4AD) | Algorithm Design Platform | Unified benchmark and evaluation platform covering combinatorial optimization, scheduling, and scientific algorithm discovery tasks. |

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
