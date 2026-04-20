---
title: Query-Focused Summarization (QFS)
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [rag-pipeline, retrieval, summarization, graph-rag]
sources: [raw/papers/graphrag-arxiv-2404.16130.md]
---

## 概述
查询聚焦摘要（Query-Focused Summarization, QFS）是一类根据用户给定查询生成定制化摘要的任务，与传统摘要不同，QFS 的输出由查询意图驱动。

## 定义
给定一个查询（如"数据集中主要主题是什么？"）和一个文档集合，QFS 旨在生成一段简洁、信息丰富的文本，直接回答或概括与查询相关的内容。

## QFS 的核心挑战
- **查询依赖性：** 摘要内容由查询决定，而非预先定义
- **多文档聚合：** 需要综合多个文档中的相关信息
- **扩展性：** 早期 QFS 方法无法扩展到典型 RAG 系统的文本规模

## QFS 与 RAG 的关系
GraphRAG 论文指出：
- **RAG** 擅长局部/具体问题（"找到 X 相关的信息"）
- **QFS** 擅长全局/整体理解（"这个数据集的主题是什么"）
- 两者本质上是互补的

GraphRAG 将 QFS 的能力整合进 RAG 框架，通过：
1. 构建实体知识图捕获文档关系结构
2. 社区检测将数据集组织为语义聚类
3. 预生成社区摘要实现 QFS 能力

## 相关页面
- [[graphrag]] — 将 QFS 整合进 RAG 的系统
- [[baseline-rag]] — 传统 RAG，无法处理 QFS 任务
- [[rag-pipeline]] — RAG 通用架构
