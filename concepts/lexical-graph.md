---
title: Lexical Graph
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [knowledge-graph, graph-rag, lexical-graph]
sources: [raw/articles/graphrag-official-website.md]
---

## 概述
词法图（Lexical Graph）是 GraphRAG 模式中的基础图形状，用于表示文档的词法结构（文档 → 块 → 句子/词汇）与语义结构（实体和关系）的组合。

## 核心概念
知识图谱特别适合表示结构和非结构化数据，通过连接元素组织。与传统数据库不同，知识图谱不需要刚性 schema，更灵活。

## 图中的基本节点类型

| 节点类型 | 说明 |
|----------|------|
| **Domain nodes** | 表示应用领域的实体节点 |
| **Domain relationships** | 域之间的关系 |
| **Document nodes** | 表示摄入图中的非结构化文档 |
| **Chunk nodes** | 块节点，至少包含 text 和 embedding 属性 |

## 在 GraphRAG 模式体系中的位置

词法图是多种高级图形状的基础：
- Lexical Graph with Extracted Entities（带提取实体的词法图）
- Lexical Graph with Extracted Entities and Community Summaries（完整版）
- Lexical Graph with Hierarchical Structure
- Lexical Graph with Hypothetical Questions
- Parent-Child Lexical Graph
- Lexical Graph with Sibling Structure

## 相关页面
- [[knowledge-graph]] — 知识图谱基础
- [[lexical-graph-extracted-entities-community-summaries]] — 微软 GraphRAG 使用的完整图形状
- [[graphrag-patterns]] — GraphRAG 模式分类
