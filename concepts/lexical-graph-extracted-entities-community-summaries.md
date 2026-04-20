---
title: Lexical Graph with Extracted Entities and Community Summaries
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [knowledge-graph, graph-rag, community-detection, lexical-graph]
sources: [raw/articles/graphrag-official-website.md]
---

## 概述
这是微软 GraphRAG 的核心图形状（Graph Shape）。在提取实体和关系的基础上，增加了层次化社区检测和社区摘要，使系统能够回答"全局"查询问题。

## 为什么需要这个图形状
某些针对整个数据集的问题不仅涉及某些块中存在的内容，还搜索数据集中总体性的 message。前述所有模式都无法回答这类"全局"问题。

## 节点类型

| 节点类型 | 说明 | 关键属性 |
|----------|------|----------|
| **Document nodes** | 文档节点 | document name, source, metadata |
| **Chunk nodes** | 块节点 | text, embedding, metadata |
| **Entity nodes** | 实体节点 | name, description, embedding, metadata |
| **Community nodes** | 社区节点 | level, name, summary, full_content, weight（跨块数）|

## 关系类型

| 关系类型 | 说明 |
|----------|------|
| **PART_OF** | 文档 → 块 |
| **HAS_ENTITY** | 块 → 实体 |
| **RELATES_TO** | 实体间关系（基于提取提示的类型，可有描述）|
| **IN_COMMUNITY** | 实体 → 社区节点 |
| **PARENT_COMMUNITY** | 子社区 → 父社区（层次结构）|

## 构建步骤
1. 提取实体和关系 → 构建实体知识图
2. 使用 Leiden 算法进行层次化社区检测
3. 为每个社区生成 LLM 摘要（Community Summaries）

## 用于哪些检索器
- [[global-community-summary-retriever]] — 全局社区摘要检索器
- [[local-retriever]] — 局部检索器

## 相关页面
- [[knowledge-graph]] — 知识图谱基础
- [[community-detection]] — 社区检测技术（Leiden/Louvain）
- [[graphrag-patterns]] — GraphRAG 模式分类
