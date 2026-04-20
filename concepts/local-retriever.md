---
title: Local Retriever
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [rag-pipeline, retrieval, graph-rag, entity-search]
sources: [raw/articles/graphrag-official-website.md]
---

## 概述
局部检索器是微软 GraphRAG 的核心检索器之一，专注于探索特定实体周围的知识，通过图遍历找到所有相关实体和关系。

## 别名
Microsoft GraphRAG

## 所需图形状
Lexical Graph with Extracted Entities and Community Summaries

## 工作原理

### 检索流程
1. 用户问题使用与创建实体嵌入相同的嵌入模型进行嵌入
2. 在实体嵌入上执行向量相似度搜索
3. 找到 k 个最相似的实体（k 由开发者/用户预先配置）
4. 从找到的实体开始执行图遍历，获取所有连接的实体、块和社区

### 检索查询
通过图遍历从找到的实体节点出发，获取相关实体和块信息。

## 使用场景
- 知识探索：围绕特定实体的信息查询
- 关系发现：找到特定实体在完整数据集中所有关联
- 上下文丰富的回答：获取实体周围的完整关系网络

## 与 Global Community Summary Retriever 的对比

| 特征 | Local Retriever | Global Community Summary Retriever |
|------|-----------------|----------------------------------|
| 查询类型 | 局部/实体相关 | 全局/聚合 |
| 示例 | "Novorossiya 做了什么？" | "数据集中主要主题是什么？" |
| 搜索方式 | 向量相似度 → 图遍历 | 社区摘要遍历 |
| 图形状要求 | 相同 | 相同 |

## 优缺点

| 优点 | 缺点 |
|------|------|
| 能发现隐式关系（词汇不直接重叠）| 预处理成本高 |
| 上下文丰富（通过图遍历获取完整关系网络）| 图遍历深度影响结果 |
| 可追溯每个断言的来源 | |

## 相关页面
- [[global-community-summary-retriever]] — 全局检索（互补）
- [[graphrag]] — 微软 GraphRAG 系统
- [[knowledge-graph]] — 底层数据结构
