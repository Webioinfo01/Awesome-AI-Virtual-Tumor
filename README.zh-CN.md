<div align="center">
  <h1>Awesome AI Virtual Tumor <a href="https://github.com/Webioinfo01/aweskill"><img src="https://raw.githubusercontent.com/Webioinfo01/aweskill/main/logo/aweskill-badge2.svg" alt="aweskill companion"></a></h1>
  <p><strong>面向虚拟肿瘤建模与仿真的 AI 系统精选综述。</strong></p>
  <p>论文发现、标注和筛选由 <a href="https://github.com/Webioinfo01/awescholar">awescholar</a> 驱动。技能管理通过 <a href="https://aweskill.webioinfo.top/">aweskill</a> 实现。</p>
  <p>
    <a href="./readme.md">English</a> ·
    <strong>简体中文</strong> ·
    <a href="http://awesomeaivt.webioinfo.top/">官网</a> ·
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
    <img src="https://img.shields.io/badge/updated-2026.08-334155?style=flat-square" alt="Last updated">
  </p>
</div>

> 访问官方网站：http://awesomeaivt.webioinfo.top/

本项目由我们自主研发的 AI agent 和人类专家以人机协同（human-in-the-loop）的方式共同维护，结合自动化发现与专家审核，提供面向虚拟肿瘤建模与仿真的 AI 系统全面综述。论文发现、标注和筛选由 [awescholar](https://github.com/Webioinfo01/awescholar) — 一个 AI agent 可操作的科学文献策展工具驱动。技能管理通过 [aweskill](https://aweskill.webioinfo.top/) 实现。

本仓库将虚拟肿瘤研究中的 AI 应用分为十四大类别："Static Models"、"Dynamic Models"、"Sequence Models"、"Drug Models"、"Other Models"、"AI Agents"、"Databases"、"Tools & Infrastructure"、"Benchmarks"、"Evaluation Frameworks"、"Methodology"、"Reviews"、"Other Domain Foundation Models" 和 "Paper Before 2024"。

## 📋 目录
- [🌐 浏览全部内容](#浏览全部内容)
- [🔗 其他 Awesome 项目](#其他-awesome-项目)
- [贡献指南](#贡献指南)
- [引用](#引用)

## 🌐 浏览全部内容

全部 107 篇论文都在[网站](http://awesomeaivt.webioinfo.top/)上 — 支持按论文、团队、领域、期刊即时搜索，分类切换和年度统计：

**→ http://awesomeaivt.webioinfo.top/**

- 📊 [静态模型（Static Models）](http://awesomeaivt.webioinfo.top/#static-models) — 5 篇。不含扰动数据的静态表示模型（如 scGPT、bulkformer）：刻画生物系统的固定属性，如蛋白互作网络拓扑、基因表达快照或特定时间点的细胞状态。
- 🌊 [动态模型（Dynamic Models）](http://awesomeaivt.webioinfo.top/#dynamic-models) — 6 篇。融合扰动数据与时间差异的模型，模拟或预测生物过程如何响应扰动（如环境变化、药物处理）。
- 🧬 [序列模型（Sequence Models）](http://awesomeaivt.webioinfo.top/#sequence-models) — 13 篇。处理序列生物学数据（如 DNA、RNA、蛋白质序列）的序列模型。
- 💊 [药物模型（Drug Models）](http://awesomeaivt.webioinfo.top/#drug-models) — 2 篇。面向分子设计与药物发现的药物模型（如 SketchMol、GeminiMol）。
- 🔧 [其他模型（Other Models）](http://awesomeaivt.webioinfo.top/#other-models) — 11 篇。对虚拟肿瘤建模有贡献的其他代表性机器学习模型。
- 🤖 [AI Agents（智能体）](http://awesomeaivt.webioinfo.top/#ai-agents) — 8 篇。面向自动化虚拟肿瘤分析的 AI agent 与系统。
- 💾 [数据库（Databases）](http://awesomeaivt.webioinfo.top/#databases) — 18 篇。与虚拟肿瘤研究相关的序列与单细胞数据数据库。
- 🔧 [工具与基础设施（Tools & Infrastructure）](http://awesomeaivt.webioinfo.top/#tools-infrastructure) — 8 篇。虚拟肿瘤研究工具与基础设施，包括注释框架、仿真工具和标准化组件。
- 📈 [基准测试（Benchmarks）](http://awesomeaivt.webioinfo.top/#benchmarks) — 3 篇。用于虚拟肿瘤预测的基准数据集与评估标准。
- ⚖️ [评估框架（Evaluation Frameworks）](http://awesomeaivt.webioinfo.top/#evaluation-frameworks) — 2 篇。新型评估框架与指标（如 Systema）。
- 🔬 [方法学（Methodology）](http://awesomeaivt.webioinfo.top/#methodology) — 7 篇。方法学方法与框架（如 Monod）。
- 📚 [综述（Reviews）](http://awesomeaivt.webioinfo.top/#reviews) — 15 篇。AI 虚拟肿瘤研究领域的综述文章。
- 🌐 [其他领域基础模型（Other Domain Foundation Models）](http://awesomeaivt.webioinfo.top/#other-domain-foundation-models) — 2 篇。可应用于虚拟肿瘤建模的其他领域基础模型（如认知科学）。
- 📜 [2024 年前文献（Paper Before 2024）](http://awesomeaivt.webioinfo.top/#paper-before-2024) — 7 篇。2024 年之前发表的历史文献。

机器可读数据：[`docs/data.json`](docs/data.json) — 107 条完整元数据（团队、机构、期刊、代码链接）。


## 其他 Awesome 项目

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

本项目由以下工具驱动：

- **[awescholar](https://github.com/Webioinfo01/awescholar)** — AI agent 可自主执行的科学文献发现与策展。负责本仓库的自动论文搜索、标注和筛选。
- **[aweskill](https://github.com/Webioinfo01/aweskill)** — 一个以 CLI 为核心的 Skill 包管理器，AI agent 也能自己调用和维护。负责 skill 的安装、更新和投影，支持 47+ 编程 agent。

## Awesome 软件生态

Awesome AI Virtual Tumor 是一个不断壮大的 "awesome" 工具家族中的一员 — 围绕 AI 编程 agent 打造，local-first、可被 agent 直接操作。

### CLI 工具

- **[aweskill](https://aweskill.webioinfo.top/)** — CLI 优先的技能包管理器，支持 47+ AI 编程 agent。
- **[aweswitch](https://github.com/Webioinfo01/aweswitch)** — Claude Code、Codex、OpenCode 的 agent 配置切换器。
- **[awerouter](https://github.com/mugpeng/awerouter)** — 智能路由器，用结构信号把请求分给 Flash 或 Pro 模型，减少不必要的模型开销。
- **[aweshelf](https://github.com/Webioinfo01/aweshelf)** — 收藏、分类、恢复 AI 编程会话，还能搭配 aweswitch 实现保存配置，一键启动。
- **[aweshare](https://github.com/wehuman01/aweshare)** — 通过自建 Hub 共享本地 Ollama/vLLM，或国产厂商 coding plan，或已授权的 OpenAI/Anthropic 帐号订阅，实现 token 的共享经济。
- **[awewarm](https://github.com/wehuman01/awewarm)** — 订阅窗口保持器，让 AI 编程套餐的窗口持续激活，无论是本地设置，还是通过远程连接的服务器。
- **[awescholar](https://github.com/Webioinfo01/awescholar)** — AI agent 可自主执行的科学文献发现与策展，搜索、标注、筛选和报告学术论文。

### 桌面应用

- **[awedot](https://awedot.wehuman.top/)** — 悬浮球驻留屏幕边缘，实时追踪当前 AI 会话；一键收藏、随时恢复，并可搭配 aweswitch 固定 agent 配置（比如用 GLM 模型启动）。

### Project Collections

- **[Awesome AI Meets Biology](https://github.com/Webioinfo01/Awesome-AI-Meets-Biology)** — AI 在生物学、生物信息学和生物医学研究中应用的精选综述。由 awescholar 驱动。
- **[Awesome AI Virtual Tumor](https://github.com/Webioinfo01/Awesome-AI-Virtual-Tumor)** — 面向虚拟肿瘤建模与仿真的前沿 AI 系统精选合集：静态模型、动态模型、agent、基准与综述。

## 赞助与支持

如果 Awesome AI Virtual Tumor 帮到了你，欢迎支持一下：

- ⭐ 给项目点个 Star — 让更多人看到它。
- ☕ [Ko-fi](https://ko-fi.com/mugpeng) — 请我喝杯咖啡。
- 💬 微信 — 扫描下方收款码。

<p align="center">
  <img src="assets/images/wechat-pay.jpg" alt="微信收款码" width="240">
</p>

> 你的支持让项目持续维护下去 — 谢谢。


## 贡献指南

欢迎贡献！请参阅 [CONTRIBUTING.md](docs/CONTRIBUTING.md) 了解如何添加新条目。

## 许可证

本项目采用 Mozilla Public License 2.0 许可证 - 详见 [LICENSE](LICENSE) 文件。

## 引用

如果您在研究中发现本仓库有用，请引用：

```bibtex
@misc{awesome-ai-virtual-tumor,
  title={Awesome AI Virtual Tumor},
  author={Webioinfo01},
  year={2025},
  url={https://github.com/Webioinfo01/Awesome-AI-Virtual-Tumor}
}
```
