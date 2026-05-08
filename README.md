# Memory-Literature-Digest--skill-
A Codex skill for fetching and summarizing recent memory research papers, focused on animal neurobiology, neural circuits, and experimental neuroscience.

**English | [中文](#中文)**

Memory Literature Digest is a Codex skill for tracking recent memory research papers and generating concise Markdown briefings. It is designed for neuroscience and neurobiology researchers who want to periodically catch up on new literature without running a fixed daily job.

The skill keeps a local `last_run` state. Each time the user asks for an update, it searches for papers published since the previous successful run, filters and deduplicates results, prioritizes papers relevant to animal neurobiology and neural circuit research, and writes one Markdown report.

## Features

- Fetches recent literature since the previous successful run.
- Searches across PubMed, bioRxiv, medRxiv, OpenAlex, and Crossref.
- Prioritizes memory research related to hippocampus, engrams, synaptic plasticity, consolidation, reconsolidation, retrieval, forgetting, and fear memory.
- Boosts papers using animal models and experimental methods such as patch clamp, two-photon imaging, calcium imaging, in vivo electrophysiology, optogenetics, chemogenetics, photometry, and miniscope.
- Excludes irrelevant meanings of "memory", including immune memory, computer memory, AI/LLM memory, continual learning, retrieval-augmented generation, and shape-memory materials.
- Applies a conservative journal-quality filter for published papers.
- Keeps highly relevant bioRxiv/medRxiv preprints even though preprints do not have impact factors.
- Generates Markdown and JSON outputs.

## Output

Each Markdown report includes:

- Search range
- Total records retrieved
- Topic-filtered count
- Quality-filtered count
- High-relevance paper count
- For each selected paper:
  - Title
  - Journal or source
  - Publication date
  - Corresponding author, using the last listed author by default
  - 2-4 sentence Chinese summary
  - Main finding
  - Innovation
  - Relevance to the user's research direction
  - Limitations
  - Possible follow-up directions or unresolved scientific questions

If no paper passes the filters, the skill writes a short no-hit report documenting the search range, sources, and active filters.

## Usage

Run from the skill directory:

```powershell
python scripts/fetch_memory_literature.py --state state/last_run.json
```

By default, the script writes:

```text
reports/YYYY-MM-DD_memory_paper.md
reports/YYYY-MM-DD_memory_paper.json
```

Examples:

```powershell
# Fetch papers from a specific date range without updating state
python scripts/fetch_memory_literature.py --since 2026-05-01 --until 2026-05-08 --no-update-state

# Fetch the previous 24 hours without updating state
python scripts/fetch_memory_literature.py --days 1 --no-update-state

# Use a custom journal allowlist
python scripts/fetch_memory_literature.py --journal-allowlist references/journal_allowlist.csv

# Disable the journal-quality filter
python scripts/fetch_memory_literature.py --no-quality-filter
```

## Journal Quality Filter

Published papers are filtered through a conservative high-quality journal allowlist. This is not a live impact-factor database, because PubMed, Crossref, and OpenAlex usually do not provide reliable current Journal Impact Factor data.

To customize the filter, add one journal name per line to:

```text
references/journal_allowlist.csv
```

Preprints from bioRxiv and medRxiv are not filtered by impact factor, but they still need to pass the topic and relevance filters.

## Files

```text
memory-literature-digest/
  SKILL.md
  README.md
  agents/openai.yaml
  scripts/fetch_memory_literature.py
  references/search_profile.md
  references/journal_allowlist.csv
  state/
```

## Limitations

- Corresponding author is approximated as the last listed author unless source metadata provides a more explicit field.
- Impact factor filtering relies on a conservative allowlist, not real-time JCR data.
- Source APIs can have indexing delays, so very recent papers may appear later.
- Abstract-only summaries are conservative and should not be treated as full-text reviews.
- The generated Markdown is intended for rapid literature scanning, not formal systematic review.

## 中文

Memory Literature Digest 是一个用于 Codex 的记忆研究文献追踪 skill，面向神经科学和神经生物学研究者。它不是固定每天自动运行，而是在用户每次请求时，检索“上次成功抓取之后到当前时间”发表的新文献，并生成 Markdown 格式的中文略读报告。

该 skill 特别适合想快速了解领域新进展、寻找科研方向、筛选高相关文献的研究者。

## 功能特点

- 记录上次成功抓取时间，下次自动从该时间继续检索。
- 支持 PubMed、bioRxiv、medRxiv、OpenAlex、Crossref。
- 重点关注 hippocampus、engram、synaptic plasticity、memory consolidation、reconsolidation、retrieval、forgetting、fear memory 等记忆研究主题。
- 优先保留动物实验和神经环路方向文献。
- 提高膜片钳、双光子成像、钙成像、在体电生理、光遗传、化学遗传、photometry、miniscope 等实验手段相关文献的优先级。
- 排除免疫记忆、计算机 memory、AI/LLM memory、continual learning、RAG、shape-memory materials 等无关结果。
- 对已发表论文使用保守的高质量期刊白名单过滤。
- 对 bioRxiv/medRxiv 预印本不使用影响因子过滤，但仍要求主题高度相关。
- 同时生成 Markdown 和 JSON 文件。

## 报告内容

每次生成的 Markdown 报告包括：

- 检索范围
- 总检索记录数
- 主题过滤后数量
- 质量过滤后数量
- 高相关文献数
- 每篇入选文献：
  - 标题
  - 期刊或来源
  - 发表日期
  - 通讯作者，默认取作者列表最后一位
  - 2-4 句中文摘要
  - 主要研究结论
  - 创新性
  - 与用户研究方向的关联
  - 简要局限性
  - 后续可探究方向或尚未解决的科学问题

如果没有文献通过筛选，skill 会生成一份简短的 no-hit 报告，记录检索范围、数据源和当前过滤条件。

## 使用方法

在 skill 目录下运行：

```powershell
python scripts/fetch_memory_literature.py --state state/last_run.json
```

默认输出：

```text
reports/YYYY-MM-DD_memory_paper.md
reports/YYYY-MM-DD_memory_paper.json
```

示例：

```powershell
# 指定日期范围，不更新抓取状态
python scripts/fetch_memory_literature.py --since 2026-05-01 --until 2026-05-08 --no-update-state

# 抓取过去 24 小时，不更新抓取状态
python scripts/fetch_memory_literature.py --days 1 --no-update-state

# 使用自定义期刊白名单
python scripts/fetch_memory_literature.py --journal-allowlist references/journal_allowlist.csv

# 关闭期刊质量过滤
python scripts/fetch_memory_literature.py --no-quality-filter
```

## 期刊质量过滤

对于已发表论文，脚本默认使用一个保守的高质量期刊白名单。它不是实时影响因子数据库，因为 PubMed、Crossref 和 OpenAlex 通常不提供可靠的实时 Journal Impact Factor。

如需自定义，可在下面文件中每行添加一个期刊名称：

```text
references/journal_allowlist.csv
```

bioRxiv 和 medRxiv 预印本没有影响因子，因此不按 IF 过滤，但仍需要通过主题相关性筛选。

## 文件结构

```text
memory-literature-digest/
  SKILL.md
  README.md
  agents/openai.yaml
  scripts/fetch_memory_literature.py
  references/search_profile.md
  references/journal_allowlist.csv
  state/
```

## 局限性

- 通讯作者默认近似为作者列表最后一位，除非数据源提供更明确的通讯作者字段。
- 影响因子过滤依赖期刊白名单，不是实时 JCR 查询。
- 数据源可能存在索引延迟，刚发表的文献可能晚一些才被检索到。
- 基于摘要和元数据生成的总结较为保守，不能替代全文精读。
- 该工具适合快速略读和发现方向，不等同于系统综述。
