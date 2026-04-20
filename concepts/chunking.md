---
title: Text Chunking
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [chunking-strategy, rag-pipeline, preprocessing]
sources: [raw/articles/graphrag-official-website.md]
---

## 概述
分块（Chunking）是将长文档拆分为语义连贯的小块的过程，是 RAG 系统预处理的关键步骤。

## 为什么需要分块
长文档按顺序涵盖许多不同主题，需要将其结构化为语义连贯且专注于一个主题的小块，以便：
- 适应 LLM 上下文窗口限制
- 提高检索精度（小块比大块更精准）
- 支持细粒度的上下文检索

## 分块策略

### 1. Splitting（固定分割）
- 按字符数或 token 数将文档分割为等大小的部分
- 可选重叠（typical sizes: 250-500 tokens, overlap: 50-100 tokens）
- 优点：简单、一致
- 缺点：可能在语义边界处断开

### 2. Hierarchical Document Chunking（层次化文档分块）
- 按词汇边界分割：章节（chapter）→ 节（section）→ 段落（paragraph）
- 保持文档的层级结构
- 优点：保留组织结构
- 缺点：块大小不均匀

### 3. Sentence Chunking（句子分块）
- 将文档分割为单个句子
- 粒度最细
- 优点：精确的句子级检索
- 缺点：块太小，上下文不足

### 4. Semantic Chunking（语义分块）
- 将文档分割为句子
- 生成句子嵌入
- 在嵌入向量距离超过阈值的边界处分割
- 优点：语义连贯性好
- 缺点：需要嵌入计算，阈值选择困难

## 在 GraphRAG 中的角色
Chunk nodes 是知识图谱的基本组成单元，每个 chunk 包含 text 和 embedding 两个核心属性，与 Document nodes 通过 PART_OF 关系连接，与 Entity nodes 通过 HAS_ENTITY 关系连接。

## 相关页面
- [[rag-pipeline]] — RAG 通用流程
- [[knowledge-graph]] — 知识图谱中的 chunk 角色
- [[graphrag-patterns]] — GraphRAG 模式分类
