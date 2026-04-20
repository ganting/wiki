---
title: Global Community Summary Retriever
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [rag-pipeline, retrieval, graph-rag, community-detection, global-search]
sources: [raw/articles/graphrag-official-website.md, raw/articles/microsoft-graphrag-2024.md, raw/papers/graphrag-arxiv-2404.16130.md]
---

## 概述
全局社区摘要检索器是微软 GraphRAG 的核心检索器之一，专门用于回答"全局"问题——即针对整个数据集的查询，而非特定实体或片段。

## 别名
- Microsoft GraphRAG
- Global Retriever
- Query Focused Summarization

## 解决的问题
- "数据集中主要主题是什么？"
- "总结整个文档库的核心内容"
- "找出数据集中的 topic 结构"

这些问题本质上需要聚合整个数据集的信息，是 Query-Focused Summarization (QFS) 任务。

## 所需图形状
Lexical Graph with Extracted Entities and Community Summaries

## 工作原理

### 预处理阶段
1. 从源文档中提取实体和关系 → 构建实体知识图
2. 使用 Louvain 或 Leiden 算法进行层次化社区检测
3. 为每个社区生成 LLM 摘要（Community Summaries）

### 检索阶段
1. 给定用户问题
2. 获取指定级别的所有社区摘要（默认不使用向量搜索）
3. 将所有社区摘要（可分批）发送给 LLM
4. LLM 综合所有摘要生成最终答案

### 检索查询
```cypher
MATCH (c:__Community__)
WHERE c.level = $level
RETURN c.full_content AS output
```

## 变体

1. **与 Local Retriever 结合：** 先在实体嵌入上执行向量搜索找到相关实体，再遍历到相关社区
2. **社区摘要向量搜索：** 先在社区摘要嵌入上执行向量相似度搜索，识别相关子图，再从社区遍历到实体和块
3. **DRIFT 搜索：** 多阶段方法，先执行通用/基于向量的社区搜索，从结果生成额外问题进行本地搜索，所有结果重新排序后生成最终答案

## 优缺点

| 优点 | 缺点 |
|------|------|
| 能回答全局/聚合问题 | 预处理成本高（实体提取+社区检测+摘要生成）|
| 利用数据集整体语义结构 | 预处理步骤多，需要仔细考虑哪些由 LLM 完成 |
| 支持层次化粒度 | 社区级别选择影响结果质量 |

## 相关页面
- [[local-retriever]] — 局部检索（互补）
- [[graphrag]] — 微软 GraphRAG 系统
- [[community-detection]] — 社区检测技术
- [[query-focused-summarization]] — QFS 任务类型
- [[lexical-graph-extracted-entities-community-summaries]] — 对应图形状
