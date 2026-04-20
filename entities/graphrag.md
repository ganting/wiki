---
title: GraphRAG
created: 2026-04-20
updated: 2026-04-20
type: entity
tags: [graph-rag, rag-pipeline, microsoft-research, knowledge-graph, agentic-rag, arxiv, paper, neo4j]
sources: [raw/articles/microsoft-graphrag-2024.md, raw/papers/graphrag-arxiv-2404.16130.md, raw/articles/graphrag-official-website.md]
---

## 概述
GraphRAG 是微软研究院开发的一种基于图的检索增强生成（RAG）方法，通过 LLM 生成的知识图谱解决传统 RAG 无法处理全局查询的问题。

## 重要区分

**微软 GraphRAG（Microsoft GraphRAG）** vs **GraphRAG 模式（GraphRAG Patterns）**：
- **微软 GraphRAG：** 微软研究院开发的完整数据管道和转换套件
- **GraphRAG 模式：** 由 Neo4j 维护的 GraphRAG Pattern Catalog（graphrag.com），收集各种利用图结构进行检索的 RAG 模式

两者密切相关但不完全相同。微软 GraphRAG 是 GraphRAG 模式中特定模式（如 Global Community Summary Retriever、Local Retriever）的实现。

## 关键事实
- **研发方：** 微软研究院（Microsoft Research）
- **作者：** Darren Edge（第一作者）、Ha Trinh、Steven Truitt、Jonathan Larson 等
- **论文发表：** 2024 年 4 月 24 日（v1），2025 年 2 月 19 日（v2）
- **arXiv：** [2404.16130](https://arxiv.org/abs/2404.16130)
- **代码：** 2024 年 7 月 GitHub 开源

## 核心问题：传统 RAG 的全局查询失效
传统 RAG 在回答**全局问题**（指向整个语料库的问题）时表现很差，例如：
- "数据集中主要主题是什么？"
- "总结这份文档的核心要点"

## GraphRAG 模式分类（来自 graphrag.com）

### 基础模式
- Basic Retriever — 基础向量检索
- Pattern Matching — 模式匹配
- Cypher Templates — Cypher 查询模板
- Graph-Enhanced Vector Search — 图增强向量搜索
- Metadata Filtering — 元数据过滤
- Parent-Child Retriever — 父子块检索

### 高级模式
- **Global Community Summary Retriever** — 全局社区摘要检索（对应微软 GraphRAG）
- **Local Retriever** — 局部检索
- Dynamic Cypher Generation — 动态 Cypher 生成
- Hypothetical Question Retriever — 假设性问题检索

## 微软 GraphRAG 核心创新
两阶段图索引方法：

### 阶段一：实体知识图构建
- LLM 处理整个私有数据集
- 提取所有命名实体及其相互关系
- 构建实体知识图

### 阶段二：社区检测与摘要预生成
- 使用 Leiden 算法进行层次化社区检测
- 为每个社区预生成 LLM 摘要

### 查询流程
1. 给定问题
2. 利用社区摘要生成部分响应
3. 汇总所有部分响应为最终答案

## 评估结果
在 100 万 token 范围内数据集的全局推理问题上，GraphRAG 显著优于传统 RAG：

| 指标 | 提升幅度 |
|------|----------|
| 全面性（Comprehensiveness） | 大幅提升 |
| 多样性（Diversity） | 大幅提升 |
| 忠实度（Faithfulness） | 与 baseline RAG 相当 |

## 相关页面
- [[knowledge-graph]] — 核心技术：实体知识图
- [[baseline-rag]] — GraphRAG 改进的方法
- [[microsoft-research]] — 研发机构
- [[neo4j]] — 维护 graphrag.com Pattern Catalog
- [[graphrag-patterns]] — GraphRAG 模式分类体系
- [[global-community-summary-retriever]] — 微软 GraphRAG 核心检索器
- [[local-retriever]] — 局部检索器
- [[lexical-graph-extracted-entities-community-summaries]] — 核心图形状
