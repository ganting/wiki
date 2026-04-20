# Wiki 架构规范

## 领域
RAG（检索增强生成）研究 — 在利用检索知识为 LLM 输出提供基础的技术、架构、基准测试和开放问题。

## 命名与格式规范
- 文件名：小写、中划线、无空格（如 `graphrag.md`）
- 每个 wiki 页面以 YAML frontmatter 开头（见下方）
- 使用 `[[wikilinks]]` 建立页面间链接（每个页面至少 2 个出站链接）
- 更新页面时必须更新 `updated` 日期
- 每个新页面必须添加到 `index.md` 的正确分类下
- 每项操作必须追加到 `log.md`

## Frontmatter 模板
  ```yaml
  ---
  title: 页面标题
  created: YYYY-MM-DD
  updated: YYYY-MM-DD
  type: entity | concept | comparison | query | summary
  tags: [来自下方的标签体系]
  sources: [raw/articles/source-name.md]
  ---
  ```

## 标签体系
定义该领域 10-20 个顶级标签：

- **技术：** retrieval, indexing, embedding, chunking, reranking, hybrid-search, vector-search, bm25, dense, sparse, knowledge-graph
- **架构：** rag-pipeline, agentic-rag, multi-modal-rag, graph-rag, iterative-rag, chain-of-thought
- **评估：** benchmark, evaluation, metrics, recall, precision, hallucination, faithfulness
- **组件：** llm, vector-db, chunking-strategy, context-window, prompt-engineering
- **领域：** healthcare-rag, legal-rag, code-rag, enterprise-rag, domain-adaptation
- **元类：** comparison, timeline, controversy, survey, arxiv, paper, framework, tool

规则：页面上的每个标签必须在此标签体系中出现。如需新标签，请先在此处添加，再使用。

## 页面创建阈值
- **创建页面：** 当一个实体/概念出现在 2+ 个来源中，或在一个核心来源中处于中心地位
- **追加到现有页面：** 当来源提到已覆盖的内容时
- **不创建页面：** 仅为一次性提及、次要细节或超出领域范围的内容
- **拆分页面：** 超过约 200 行时 — 拆分为子主题并建立交叉链接
- **归档页面：** 内容完全过时 — 移至 `_archive/`，从索引中移除

## 实体页面规范
每个重要实体（人物、组织、产品、模型）一个页面，包含：
- 概述 / 是什么
- 关键事实和日期
- 与其他实体的关系（`[[wikilinks]]`）
- 来源引用

## 概念页面规范
每个概念或主题一个页面，包含：
- 定义 / 解释
- 当前认知状态
- 开放问题或争议
- 相关概念（`[[wikilinks]]`）

## 对比页面规范
并排分析，包含：
- 比较的内容及原因
- 比较维度（推荐表格格式）
- 结论或综合判断
- 来源

## 更新政策
当新信息与现有内容冲突时：
1. 检查日期 — 新来源通常覆盖旧来源
2. 确实矛盾时，记录双方立场、日期和来源
3. 在 frontmatter 中标记：`contradictions: [page-name]`
4. 在 lint 报告中标记，供用户审阅

## 核心论文 / 奠基性工作
- Lewis et al. 2020 — RAG 论文（Facebook AI）
- Karpukhin et al. 2020 — Dense Passage Retrieval
- Robertson & Zaragoza 2009 — BM25
- 基础模型：GPT-3.5/4、Claude、Gemini 作为 LLM 后端
