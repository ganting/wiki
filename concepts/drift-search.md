---
title: DRIFT Search
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [rag-pipeline, retrieval, graph-rag, multi-stage]
sources: [raw/articles/graphrag-official-website.md]
---

## 概述
DRIFT（Deep Retrieval with Intelligent Thought）是一种多阶段检索方法，结合全局搜索和局部搜索来提高质量和效率。

## 核心思想
1. 先执行通用或基于向量的社区搜索
2. 从结果中生成额外的问题（questions）
3. 用这些问题进行本地搜索
4. 所有结果重新排序
5. 生成最终答案

## 与其他方法的关系
DRIFT 是 Global Community Summary Retriever 的变体，结合了：
- 全局社区级别的搜索
- 本地细粒度的实体/chunk 搜索
- 多阶段重新排序

## 相关页面
- [[global-community-summary-retriever]] — 基础方法
- [[local-retriever]] — 本地检索
- [[graphrag-patterns]] — GraphRAG 模式分类
