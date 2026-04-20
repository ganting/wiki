# Wiki 操作日志

> 所有 wiki 操作的按时间顺序记录。只追加，不修改。
> 格式：`## [YYYY-MM-DD] action | subject`
> 操作类型：ingest, update, query, lint, create, archive, delete
> 当条目超过 500 条时轮转：重命名为 log-YYYY.md，重新开始。

## [2026-04-20] create | Wiki 初始化
- 领域：RAG（检索增强生成）研究
- 使用 SCHEMA.md、index.md、log.md 建立结构

## [2026-04-20] ingest | 微软 GraphRAG 博客文章
- 来源：raw/articles/microsoft-graphrag-2024.md
- 新建实体：graphrag、microsoft-research、viina-dataset
- 新建概念：baseline-rag、knowledge-graph、private-datasets
- 更新：index.md、log.md

## [2026-04-20] rebuild | Wiki 重建为中文
- 所有页面 SCHEMA.md、index.md、log.md 及所有实体/概念页面全部中文重写

## [2026-04-20] ingest | GraphRAG 论文（arXiv 2404.16130）
- 来源：raw/papers/graphrag-arxiv-2404.16130.md
- 论文标题：From Local to Global: A Graph RAG Approach to Query-Focused Summarization
- 新建实体：darren-edge
- 新建概念：query-focused-summarization、community-detection
- 更新实体：graphrag（补充论文信息）
- 更新：index.md、log.md

## [2026-04-20] ingest | graphrag.com 官方文档站
- 来源：raw/articles/graphrag-official-website.md
- 新建实体：neo4j
- 新建概念：graphrag-patterns、lexical-graph-extracted-entities-community-summaries、chunking、hypothetical-question-retriever、global-community-summary-retriever、local-retriever、lexical-graph、drift-search、memory-graph
- 更新：index.md、log.md
