---
title: Memory Graph
created: 2026-04-20
updated: 2026-04-20
type: concept
tags: [knowledge-graph, memory, rag-pipeline, graph-rag]
sources: [raw/articles/graphrag-official-website.md]
---

## 概述
记忆图（Memory Graph）是 GraphRAG 模式中的一种图形状，专门用于 Agent 系统的长期记忆管理。

## 记忆图的变体

### Semantic Memory Graph（语义记忆图）
基于语义相似度组织的记忆图

### Episodic Memory Graph（情景记忆图）
记录 Agent 的历史交互经历

### Procedural Memory Graph（程序性记忆图）
存储 Agent 的工作流程和程序性知识

### Temporal Memory Graph（时间记忆图）
基于时间维度组织的记忆图

## 在 Agent 系统中的角色
Memory Graph 是 Agentic RAG 的核心组件，使 Agent 能够：
- 保留跨会话的上下文
- 积累和学习新知识
- 基于历史交互进行推理

## 相关页面
- [[knowledge-graph]] — 基础概念
- [[graphrag-patterns]] — GraphRAG 模式分类
- [[rag-pipeline]] — RAG 流程
