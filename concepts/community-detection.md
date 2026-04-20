---
title: Community Detection
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [knowledge-graph, graph-rag, clustering, rag-pipeline]
sources: [raw/papers/graphrag-arxiv-2404.16130.md]
---

## 概述
社区检测（Community Detection）是将图中的节点划分为稠密子组（社区）的过程，每个社区内的节点连接紧密，社区间连接稀疏。在 GraphRAG 中用于将实体知识图组织为语义聚类。

## 在 GraphRAG 中的作用
1. 对实体知识图进行层次化社区检测
2. 每个社区代表一组语义相近的实体
3. 为每个社区预生成 LLM 摘要
4. 查询时利用社区摘要而非原始文档

## 技术细节
GraphRAG 使用图机器学习进行社区检测，实现：
- **层次化聚类：** 支持不同粒度的查询（局部 vs 全局）
- **自底向上组织：** 从细粒度实体到粗粒度主题
- **预计算摘要：** 查询时直接使用，无需实时处理

## 与传统聚类的区别
| 特征 | 传统文本聚类 | 社区检测（GraphRAG）|
|------|------------|-------------------|
| 基础 | 词向量相似度 | 图结构（关系）|
| 语义捕获 | 词汇相似性 | 实体关系 |
| 可解释性 | 差 | 好（图结构提供解释）|

## 相关页面
- [[graphrag]] — 使用社区检测的核心系统
- [[knowledge-graph]] — 社区检测作用的数据结构
