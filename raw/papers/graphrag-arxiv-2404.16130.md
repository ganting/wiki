# From Local to Global: A Graph RAG Approach to Query-Focused Summarization

**来源：** arXiv
**URL：** https://arxiv.org/abs/2404.16130
**arXiv ID：** 2404.16130
**版本：** v2 (最后修订：2025年2月19日)
**作者：** Darren Edge, Ha Trinh, Newman Cheng, Joshua Bradley, Alex Chao, Apurva Mody, Steven Truitt, Dasha Metropolitansky, Robert Osazuwa Ness, Jonathan Larson
**研究领域：** Computation and Language (cs.CL); Artificial Intelligence (cs.AI); Information Retrieval (cs.IR)
**ACM 分类：** H.3.3; I.2.7
**获取日期：** 2026-04-20

## 摘要

The use of retrieval-augmented generation (RAG) to retrieve relevant information from an external knowledge source enables large language models (LLMs) to answer questions over private and/or previously unseen document collections. However, RAG fails on global questions directed at an entire text corpus, such as "What are the main themes in the dataset?", since this is inherently a query-focused summarization (QFS) task, rather than an explicit retrieval task. Prior QFS methods, meanwhile, do not scale to the quantities of text indexed by typical RAG systems. To combine the strengths of these contrasting methods, we propose GraphRAG, a graph-based approach to question answering over private text corpora that scales with both the generality of user questions and the quantity of source text. Our approach uses an LLM to build a graph index in two stages: first, to derive an entity knowledge graph from the source documents, then to pregenerate community summaries for all groups of closely related entities. Given a question, each community summary is used to generate a partial response, before all partial responses are again summarized in a final response to the user. For a class of global sensemaking questions over datasets in the 1 million token range, we show that GraphRAG leads to substantial improvements over a conventional RAG baseline for both the comprehensiveness and diversity of generated answers.

## 核心贡献

1. **GraphRAG 方法论：** 基于图的检索增强生成方法，结合了 RAG 和查询聚焦摘要（QFS）的优势
2. **两阶段图索引构建：** 第一阶段从源文档中导出实体知识图；第二阶段为所有密切相关的实体组预生成社区摘要
3. **全局查询处理：** 能够回答"数据集中主要主题是什么"等全局问题
4. **大规模扩展性：** 扩展到数百万 token 规模的数据集

## 方法详解

### 实体知识图构建
- LLM 处理整个私有数据集
- 提取所有实体及其相互关系
- 构建实体知识图

### 社区检测与摘要
- 对实体图进行社区检测（层次化聚类）
- 为每个社区预生成 LLM 摘要
- 查询时利用社区摘要生成部分响应

### 查询处理流程
1. 给定问题
2. 每个社区摘要生成部分响应
3. 所有部分响应汇总为最终答案

## 评估

在 100 万 token 范围内数据集的全局推理问题上，GraphRAG 在：
- **全面性（Comprehensiveness）：** 大幅优于传统 RAG
- **多样性（Diversity）：** 大幅优于传统 RAG

## 相关工作

- 对比 RAG（传统向量相似度方法）
- 查询聚焦摘要（QFS）方法
- 知识图谱增强方法

## 引用

```
@article{edge2024graphrag,
  title={From Local to Global: A Graph RAG Approach to Query-Focused Summarization},
  author={Edge, Darren and Trinh, Ha and Cheng, Newman and Bradley, Joshua and Chao, Alex and Mody, Apurva and Truitt, Steven and Metropolitansky, Dasha and Ness, Robert Osazuwa and Larson, Jonathan},
  journal={arXiv preprint arXiv:2404.16130},
  year={2024}
}
```
