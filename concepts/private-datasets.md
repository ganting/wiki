---
title: 私有数据集
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [rag-pipeline, domain-adaptation, evaluation]
sources: [raw/articles/microsoft-graphrag-2024.md]
---

## 定义
在 GraphRAG 语境中，私有数据集指 LLM 未曾在训练中见过的数据，具体包括：
- 企业专有研究资料
- 业务文档
- 通信记录
- 不在训练数据中的近期新闻
- 任何需要 RAG 来提供基础的领域特定语料

## 问题背景
LLM 无法回答关于私有数据的问题，除非：
1. 数据在上下文中（受限于上下文窗口大小）
2. 通过 RAG 检索（标准解决方案）
3. 对其进行微调（成本高，无法快速迭代）

## 标准 RAG 为何吃力
Baseline RAG 在私有数据集上表现不佳，因为：
1. **词汇不匹配：** 用户查询可能不包含相关文档中的词汇（关系型连接）
2. **缺乏数据集级语义：** 向量相似度无法告诉你"这个语料库中的主题是什么"
3. **缺乏结构：** 原始文本块缺少 LLM 可利用的组织语义

## GraphRAG 的解决方案
GraphRAG 通过以下方式解决私有数据集问题：
1. 构建捕获数据集结构的知识图谱
2. 预计算语义聚类及 LLM 摘要
3. 支持需要整体理解数据集的查询

## 相关页面
- [[graphrag]] — 解决此问题的方法
- [[baseline-rag]] — 在此问题上失效
- [[rag-pipeline]] — RAG 通用方法
