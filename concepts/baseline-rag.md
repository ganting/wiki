---
title: Baseline RAG
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [rag-pipeline, retrieval, vector-search, evaluation]
sources: [raw/articles/microsoft-graphrag-2024.md]
---

## 概述
Baseline RAG 指使用标准向量相似度搜索的检索增强生成方法，是 GraphRAG 声称要大幅改进的基准方法。

## 定义
标准 RAG 使用嵌入向量和向量相似度（如余弦相似度）从语料库中检索 top-k 最语义相近的文本块，然后将这些文本填充到 LLM 上下文窗口中以增强答案。

## 已知失效场景
微软研究院指出了在私有数据集上的两个关键失效场景：

### 场景一：无法串联信息孤岛
当问题需要通过共同属性遍历分散的信息片段来提供新的综合见解时，Baseline RAG 表现不佳。例如：问"Novorossiya 做了什么？"需要系统：
1. 识别实体"Novorossiya"
2. 找到 Novorossiya 与其他实体（目标、计划、行动）之间的关系
3. 将这些综合为连贯答案

向量相似度搜索失败，因为查询词与相关源文档没有词汇重叠 — 连接隐含在实体关系中，而非字面匹配。

### 场景二：无法进行全局整体理解
当被要求汇总大型语料库中的主题或概念时（如"数据中前 5 个主题是什么？"），Baseline RAG 表现很差。查询本身没有词汇来引导向量搜索朝向相关内容 — 这需要聚合存在于数据集级别的语义聚类。

## GraphRAG 对比实验中的基准实现
GraphRAG 论文中，Baseline RAG 通过 **LangChain 的 Q&A** 实现，作为广泛使用的 RAG 工具的代表示例。

## 相关页面
- [[graphrag]] — 改进方法
- [[knowledge-graph]] — 解决失效的核心技术
- [[rag-pipeline]] — RAG 通用架构
