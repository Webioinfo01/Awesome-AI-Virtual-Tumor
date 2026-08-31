# 如何更新

## 第一部分：更新数据（贡献者）

选择**任一**方法：

### 方法一：让 AI Agent 代劳

如果你在 Claude Code、Codex、Cursor 或其他 coding agent 中工作，告诉它：

```text
Read https://github.com/Webioinfo01/awescholar/blob/main/README.ai.md and follow it to install awescholar for this agent.
```

然后用自然语言下达指令，例如：

```text
用 awescholar skills，搜索最近的 perturbation prediction 论文并更新到项目。
```

```text
Using awescholar skills, search for recent perturbation prediction papers and update the project.
```

Agent 会自动执行以下步骤：

1. **合并**筛选后的论文到 `docs/data.json` —— 按 DOI 去重，新类别自动追加，已有条目保持不变
2. **重新生成** `docs/rss.xml` —— 保留频道元数据，仅更新条目

> 注意：README 是 website-first 的落地页，论文表格不再内嵌在 README 中 —— 网站（`docs/index.html` + `docs/data.json`）是正式的浏览入口。

### 方法二：直接编辑

按以下格式向 `docs/data.json` 添加条目：

```json
{
    "year": "2025.07",
    "title": "论文标题",
    "team": "团队名称",
    "team website": "https://...",
    "affiliation": "",
    "domain": "研究领域",
    "venue": "期刊/会议",
    "paperUrl": "https://...",
    "codeUrl": "https://github.com/...",
    "githubStars": "https://img.shields.io/github/stars/owner/repo",
    "doi": ""
}
```

### 方法三：交互模式

```bash
awescholar updater add --archive docs/data.json
```

### 方法四：从 Semantic Scholar 搜索

```bash
# 通过标题搜索并保存待审核
awescholar updater search --json-file papers.json --by title

# 通过 DOI 搜索
awescholar updater search --json-file papers.json --by doi

# 搜索后直接加入归档
awescholar updater search --archive docs/data.json --by title
```

> 更新数据后即可提交 Pull Request。

---

## 第二部分：合并与发布（仅维护者）

合并前，先人工审核一遍 `updater_filter.json` 中的内容是否合适。

### 步骤 1：将新数据合并到归档

```bash
awescholar updater update --direction new2old --input updater_filter.json --archive docs/data.json
```

### 步骤 2：刷新 README 计数

```bash
awescholar updater counts --archive docs/data.json
```

README 是 website-first 的（无内嵌表格）—— 该命令会根据归档刷新 papers 徽章和 "Browse the Collection" 各分类的计数。

### 步骤 3：生成 RSS 订阅

```bash
awescholar updater rss --archive docs/data.json
```

步骤 1 和 3 也可以在发现流水线结束后自动执行 —— 在 `config.json` 中设置 `merge_new_to_old: true` 和 `data_json_path: "docs/data.json"`，然后：

```bash
awescholar --config config.json crawler run
```

---

## 安装 awescholar

```bash
pip install awescholar
```

基于 skill 的 AI agent 集成见 [README.ai.md](https://github.com/Webioinfo01/awescholar/blob/main/README.ai.md)。

本地查看 `docs/index.html`（浏览器直接用 `file://` 打开会因 CORS 无法加载 `data.json`）见 [docs/README.md](docs/README.md)。
