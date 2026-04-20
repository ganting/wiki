---
title: Hypothetical Question Retriever
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [rag-pipeline, retrieval, embedding, hypothetical-questions]
sources: [raw/articles/graphrag-official-website.md]
---

## 概述
假设性问题检索器是一种高级检索模式，通过生成假设性问题来提高向量相似度搜索的效果，解决问题与答案文档语义不匹配的问题。

## 核心问题
问题的嵌入向量与适当答案或文本源的嵌入向量之间的相似度可能相当低，导致传统向量检索失败。

## 解决方案
1. **预处理阶段：** 使用 LLM 为每个 chunk 生成"假设性问题"（即该 chunk 能回答的问题）
2. **嵌入阶段：** 将假设性问题转换为嵌入向量
3. **检索阶段：** 用户问题与假设性问题进行向量相似度匹配，找到最相似的问题，返回对应 chunk

## 所需图形状
Lexical Graph with Hypothetical Questions

## 与 HyDE 的区别

| 特征 | Hypothetical Question Retriever | HyDE（假设性文档嵌入）|
|------|-------------------------------|---------------------|
| 生成内容 | 假设性**问题** | 假设性**答案** |
| 匹配方式 | 用户问题 → 假设性问题 | 用户问题 → 假设性答案 → 实际 chunk |
| 检索阶段 | 是（使用生成的问题嵌入）| 否（属于预处理阶段）|
| 图形状要求 | 需要（Hypothetical Questions 图）| 不需要 |

## 检索查询
```cypher
MATCH (node)<-[:HAS_QUESTION]-(chunk)
WITH chunk, max(score) AS score
RETURN chunk.text AS text, score, {} AS metadata
```

## 优缺点

| 优点 | 缺点 |
|------|------|
| 检索精度高于问题到块匹配 | 预处理成本高（大量 LLM 调用）|
| 问题语义更接近用户查询 | 需要额外的 LLM 调用生成问题 |
| 不需要复杂的查询转换 | |

## 相关页面
- [[graphrag-patterns]] — GraphRAG 模式分类
- [[hypothetical-document-embeddings]] — HyDE（相关但不同的方法）
- [[rag-pipeline]] — RAG 通用架构
