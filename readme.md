<div align="center">
  <h1>Awesome AI Virtual Tumor <a href="https://github.com/Webioinfo01/aweskill"><img src="https://raw.githubusercontent.com/Webioinfo01/aweskill/main/logo/aweskill-badge2.svg" alt="aweskill companion"></a></h1>
  <p><strong>A curated survey of AI systems for virtual tumor modeling and simulation.</strong></p>
  <p>Paper discovery, annotation, and filtering powered by <a href="https://github.com/Webioinfo01/awescholar">awescholar</a>. Skill management via <a href="https://aweskill.webioinfo.top/">aweskill</a>.</p>
  <p>
    <strong>English</strong> ·
    <a href="./README.zh-CN.md">简体中文</a> ·
    <a href="http://awesomeaivt.webioinfo.top/">Website</a> ·
    <a href="https://we.webioinfo.top/">Webioinfo</a>
  </p>
  <p>
    <a href="http://awesomeaivt.webioinfo.top/"><img src="https://img.shields.io/website?url=http%3A//awesomeaivt.webioinfo.top/&style=flat-square" alt="Website"></a>
    <a href="https://github.com/Webioinfo01/Awesome-AI-Virtual-Tumor"><img src="https://img.shields.io/github/stars/Webioinfo01/Awesome-AI-Virtual-Tumor?style=social" alt="GitHub Stars"></a>
    <a href="https://github.com/Webioinfo01/Awesome-AI-Virtual-Tumor"><img src="https://visitor-badge.laobi.icu/badge?page_id=Webioinfo01.Awesome-AI-Virtual-Tumor" alt="Visitors"></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/license-MPL--2.0-22C55E?style=flat-square" alt="License">
    <img src="https://img.shields.io/badge/categories-14-7C3AED?style=flat-square" alt="Categories">
    <img src="https://img.shields.io/badge/papers-107-0EA5E9?style=flat-square" alt="Papers">
    <img src="https://img.shields.io/badge/updated-2026.09-334155?style=flat-square" alt="Last updated">
  </p>
</div>

> Visit the official website at: http://awesomeaivt.webioinfo.top/

This project is collaboratively maintained by our self-developed AI agent and human experts in a human-in-the-loop workflow, combining automated discovery with expert curation to provide a comprehensive survey of AI systems for virtual tumor modeling and simulation. Paper discovery, annotation, and filtering are powered by [awescholar](https://github.com/Webioinfo01/awescholar) — an AI-agent-operable scientific literature curator. Skill management is handled via [aweskill](https://aweskill.webioinfo.top/).

This repository organizes AI applications for virtual tumor research into fourteen main categories: "Static Models", "Dynamic Models", "Sequence Models", "Drug Models", "Other Models", "AI Agents", "Databases", "Tools & Infrastructure", "Benchmarks", "Evaluation Frameworks", "Methodology", "Reviews", "Other Domain Foundation Models", and "Paper Before 2024".

## 📋 Table of Contents
- [🌐 Browse the Collection](#browse-the-collection)
- [🔗 Other Awesome Projects](#other-awesome-projects)
- [Contributing](#contributing)
- [Citation](#citation)

## 🌐 Browse the Collection

All 107 papers live on the [website](http://awesomeaivt.webioinfo.top/) — with instant search across papers, teams, domains and venues, category tabs, and per-year statistics:

**→ http://awesomeaivt.webioinfo.top/**

- 📊 [Static Models](http://awesomeaivt.webioinfo.top/#static-models) — 5 papers. Static representation models (e.g., scGPT, bulkformer) that do not incorporate perturbation data: fixed properties of biological systems such as protein interaction network topology, gene expression snapshots, or cell states at specific time points.
- 🌊 [Dynamic Models](http://awesomeaivt.webioinfo.top/#dynamic-models) — 6 papers. Models incorporating perturbation data and temporal differences, simulating or predicting how biological processes respond to perturbations (e.g., environmental changes, drug treatments).
- 🧬 [Sequence Models](http://awesomeaivt.webioinfo.top/#sequence-models) — 13 papers. Sequence-based models that process sequential biological data (e.g., DNA, RNA, protein sequences).
- 💊 [Drug Models](http://awesomeaivt.webioinfo.top/#drug-models) — 2 papers. Drug models for molecule design and drug discovery (e.g., SketchMol, GeminiMol).
- 🔧 [Other Models](http://awesomeaivt.webioinfo.top/#other-models) — 11 papers. Other representative machine learning models that contribute to virtual tumor modeling.
- 🤖 [AI Agents](http://awesomeaivt.webioinfo.top/#ai-agents) — 8 papers. AI agents and systems for automated virtual tumor analysis.
- 💾 [Databases](http://awesomeaivt.webioinfo.top/#databases) — 18 papers. Databases and data repositories related to sequences and single-cell data for virtual tumor research.
- 🔧 [Tools & Infrastructure](http://awesomeaivt.webioinfo.top/#tools-infrastructure) — 8 papers. Tools and infrastructure for virtual tumor research, including annotation frameworks, simulation tools, and standardization utilities.
- 📈 [Benchmarks](http://awesomeaivt.webioinfo.top/#benchmarks) — 3 papers. Benchmark datasets and evaluation standards for virtual tumor prediction.
- ⚖️ [Evaluation Frameworks](http://awesomeaivt.webioinfo.top/#evaluation-frameworks) — 2 papers. Novel evaluation frameworks and metrics (e.g., Systema).
- 🔬 [Methodology](http://awesomeaivt.webioinfo.top/#methodology) — 7 papers. Methodological approaches and frameworks (e.g., Monod).
- 📚 [Reviews](http://awesomeaivt.webioinfo.top/#reviews) — 15 papers. Review papers and surveys on AI virtual tumor research.
- 🌐 [Other Domain Foundation Models](http://awesomeaivt.webioinfo.top/#other-domain-foundation-models) — 2 papers. Foundation models from other domains (e.g., cognitive science) that can be applied to virtual tumor modeling.
- 📜 [Paper Before 2024](http://awesomeaivt.webioinfo.top/#paper-before-2024) — 7 papers. Historical papers published before 2024.

Machine-readable data: [`docs/data.json`](docs/data.json) — 107 entries with full metadata (team, affiliation, venue, code links).

## Other Awesome Projects
- [**Awesome AI Meets Biology**](https://github.com/Webioinfo01/Awesome-AI-Meets-Biology) ![GitHub Stars](https://img.shields.io/github/stars/Webioinfo01/Awesome-AI-Meets-Biology)
- [**Awesome-LLMs-meet-genomes**](https://github.com/ychuest/Awesome-LLMs-meet-genomes) ![GitHub Stars](https://img.shields.io/github/stars/ychuest/Awesome-LLMs-meet-genomes)
- [**Awesome-Virtual-Cell**](https://github.com/Boom5426/Awesome-Virtual-Cell) ![GitHub Stars](https://img.shields.io/github/stars/Boom5426/Awesome-Virtual-Cell)
- [**Awesome-Phenotypic-Drug-Discovery**](https://github.com/Boom5426/Awesome-Phenotypic-Drug-Discovery) ![GitHub Stars](https://img.shields.io/github/stars/Boom5426/Awesome-Phenotypic-Drug-Discovery)
- [**Awesome-LLM-Scientific-Discovery**](https://github.com/HKUST-KnowComp/Awesome-LLM-Scientific-Discovery) ![GitHub Stars](https://img.shields.io/github/stars/HKUST-KnowComp/Awesome-LLM-Scientific-Discovery)
- [**Awesome bioagent papers**](https://github.com/aristoteleo/awesome-bioagent-papers) ![GitHub Stars](https://img.shields.io/github/stars/aristoteleo/awesome-bioagent-papers)
- [**Awesome LLM Agents for Scientific Discovery**](https://github.com/zhoujieli/Awesome-LLM-Agents-Scientific-Discovery) ![GitHub Stars](https://img.shields.io/github/stars/zhoujieli/Awesome-LLM-Agents-Scientific-Discovery)
- [**Awesome Papers on Agents for Science**](https://github.com/OSU-NLP-Group/awesome-agents4science) ![GitHub Stars](https://img.shields.io/github/stars/OSU-NLP-Group/awesome-agents4science)
- [**awesome-single-cell**](https://github.com/seandavi/awesome-single-cell) ![GitHub Stars](https://img.shields.io/github/stars/seandavi/awesome-single-cell)
- [**Awesome-Bioinformatics**](https://github.com/danielecook/Awesome-Bioinformatics) ![GitHub Stars](https://img.shields.io/github/stars/danielecook/Awesome-Bioinformatics)
- [**awesome**](https://github.com/sindresorhus/awesome) ![GitHub Stars](https://img.shields.io/github/stars/sindresorhus/awesome)

## Supported by

This project is powered by:

- **[awescholar](https://github.com/Webioinfo01/awescholar)** — AI-agent-operable scientific literature discovery and curation. Handles automated paper search, annotation, and filtering for this repository.
- **[aweskill](https://github.com/Webioinfo01/aweskill)** — A CLI-first skill package manager that AI agents can operate themselves. Manages skill installation, updates, and projection across 47+ coding agents.

## Awesome Ecosystem

Awesome AI Virtual Tumor is part of a growing family of "awesome" tools built around AI coding agents — local-first and agent-operable.

### CLI Tools

- **[aweskill](https://aweskill.webioinfo.top/)** — CLI-first skill package manager supporting 47+ AI coding agents.
- **[aweswitch](https://github.com/Webioinfo01/aweswitch)** — Agent profile switcher for Claude Code, Codex, and OpenCode.
- **[awerouter](https://github.com/mugpeng/awerouter)** — Smart router that splits requests between Flash and Pro models using structural signals, cutting unnecessary model spend.
- **[aweshelf](https://github.com/Webioinfo01/aweshelf)** — Bookmark, categorize, and restore AI coding sessions; pairs with aweswitch to save profiles and launch with one command.
- **[aweshare](https://github.com/wehuman01/aweshare)** — Share local Ollama/vLLM backends, domestic coding plans, or authorized OpenAI/Anthropic subscriptions through a self-hosted hub — a sharing economy for tokens.
- **[awewarm](https://github.com/wehuman01/awewarm)** — Subscription window warmer that keeps AI coding-plan windows active, for local setups and through a remote hub server.
- **[awescholar](https://github.com/Webioinfo01/awescholar)** — AI-agent-operable scientific literature discovery and curation.
- **[ReMynd](https://remyndai.com)** — Desktop app that gives your computer local photographic memory for you and your AI agents. Works with Claude Code, Codex, or any MCP agent on the free plan; local transcription and zero-retention cloud AI endpoints.

### Desktop Apps

- **[awedot](https://awedot.wehuman.top/)** — A floating orb at your screen edge keeps track of the current AI session: bookmark it in one click, resume anytime, and pair with aweswitch to pin the agent's config (e.g., relaunch with the GLM model).

### Project Collections

- **[Awesome AI Meets Biology](https://github.com/Webioinfo01/Awesome-AI-Meets-Biology)** — A curated survey of AI applications in biology, bioinformatics, and biomedical research. Powered by awescholar.
- **[Awesome AI Virtual Tumor](https://github.com/Webioinfo01/Awesome-AI-Virtual-Tumor)** — A curated collection of state-of-the-art AI systems for virtual tumor modeling and simulation: static models, dynamic models, agents, benchmarks, and reviews.

## Support

If Awesome AI Virtual Tumor saves you time, consider supporting it:

- ⭐ Star the repo — it helps others find it.
- ☕ [Ko-fi](https://ko-fi.com/mugpeng) — buy me a coffee.
- 💬 WeChat — scan the QR code below.

<p align="center">
  <img src="assets/images/wechat-pay.jpg" alt="WeChat Pay" width="240">
</p>

> Sponsors keep this project maintained — thank you.


## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](docs/CONTRIBUTING.md) for instructions on how to add new entries.

## License

This project is licensed under the Mozilla Public License 2.0 - see the [LICENSE](LICENSE) file for details.

## Citation

If you find this repository useful, please consider citing:

```bibtex
@misc{awesome-ai-virtual-tumor,
  title={Awesome AI Virtual Tumor},
  author={Webioinfo01},
  year={2025},
  url={https://github.com/Webioinfo01/Awesome-AI-Virtual-Tumor}
}
```
