---
title: GraphRAG 模式分类
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [graph-rag, rag-pipeline, taxonomy]
sources: [raw/articles/graphrag-official-website.md]
---

## 概述
GraphRAG 模式分类来自 graphrag.com（由 Neo4j 维护的 GraphRAG Pattern Catalog），系统性地梳理了利用知识图谱进行检索增强的 RAG 模式体系。

## GraphRAG 的定义
GraphRAG = RAG using a Knowledge Graph，即利用图结构进行检索的 RAG 模式集合。

## RAG 三种范式（Gao et al.）

| 范式 | 说明 |
|------|------|
| **Naive RAG** | 基础 RAG（检索 → 生成）|
| **Advanced RAG** | 增加预检索和后检索阶段 |
| **Modular RAG** | 更复杂的模式，需要编排和路由 |

### Advanced RAG 系统阶段
1. **预检索（Pre-retrieval）** — 查询重写、查询实体提取、查询扩展等
2. **检索（Retrieval）** — 检索相关上下文
3. **后检索（Post-retrieval）** — 重排序、剪枝等
4. **答案生成（Answer generation）** — LLM 生成最终答案

## 基础 GraphRAG 模式
- [[basic-retriever]] — 基础向量检索
- [[pattern-matching]] — 模式匹配
- [[cypher-templates]] — Cypher 查询模板
- [[graph-enhanced-vector-search]] — 图增强向量搜索
- [[metadata-filtering]] — 元数据过滤
- [[parent-child-retriever]] — 父子块检索

## 高级 GraphRAG 模式
- [[dynamic-cypher-generation]] — 动态 Cypher 生成
- [[global-community-summary-retriever]] — 全局社区摘要检索（对应微软 GraphRAG）
- [[local-retriever]] — 局部检索
- [[hypothetical-question-retriever]] — 假设性问题检索

## 知识图谱模型（图形状）
- [[domain-graph]] — 域图
- [[lexical-graph]] — 词法图
- [[lexical-graph-extracted-entities]] — 带提取实体的词法图
- [[lexical-graph-extracted-entities-community-summaries]] — 带提取实体和社区摘要的词法图（微软 GraphRAG 核心图形状）
- [[lexical-graph-hierarchical-structure]] — 带层次结构的词法图
- [[lexical-graph-hypothetical-questions]] — 带假设性问题的词法图
- [[lexical-graph-parent-child]] — 父子词法图
- [[lexical-graph-sibling-structure]] — 带兄弟结构的词法图
- [[memory-graph]] — 记忆图
- [[text-seq]] — 文本序列

## 相关页面
- [[graphrag]] — 微软 GraphRAG 实体
- [[knowledge-graph]] — 知识图谱概念
- [[community-detection]] — 社区检测
- [[rag-pipeline]] — RAG 通用架构
