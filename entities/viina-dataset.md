---
title: VIINA 数据集
created: 2026-04-20
updated: 2026-04-20
type: entity
tags: [dataset, rag-evaluation, benchmark]
sources: [raw/articles/microsoft-graphrag-2024.md]
---

## 概述
VIINA（Violent Incident Information from News Articles，新闻暴力事件信息数据集）是微软研究院用于演示 GraphRAG 在复杂真实世界私有数据上效果的数据集。

## 数据集特征
- **来源：** 俄语和乌克兰语新闻文章（2023 年 6 月），已翻译为英语
- **规模：** 数千篇新闻文章
- **复杂程度：** 高 — 包含冲突观点、部分信息和不同立场
- **时间新鲜度：** 足够新，不在 LLM 训练数据中（属于真正的"私有数据集"）
- **大小：** 无法放入 LLM 上下文窗口，必须使用 RAG

## 选择 VIINA 的原因
GraphRAG 论文特意选择 VIINA，因为：
1. 这是一个"混乱的真实测试场景"
2. 包含需要仔细溯源的敏感/争议性话题
3. 代表了向量相似度搜索难以处理的困难检索问题
4. 展示了 GraphRAG 从俄语和乌克兰语双方面来源中溯源的能力

## 相关页面
- [[graphrag]] — 在此数据集上演示
- [[private-datasets]] — 所代表的问题类别
- [[rag-evaluation]] — RAG 评估基准
