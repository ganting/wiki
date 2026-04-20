# GraphRAG Official Website (graphrag.com)

**来源：** https://graphrag.com/
**获取日期：** 2026-04-20
**维护方：** Neo4j, Inc（GraphRAG Pattern Catalog）
**许可证：** CC BY 4.0

## 网站内容摘要

### 主页 - Intro to GraphRAG

GraphRAG 的定义：GraphRAG is Retrieval Augmented Generation (RAG) using a Knowledge Graph.

该网站专注于 GraphRAG 模式目录，收集了多种利用图结构进行检索的 RAG 模式。

#### RAG 三种范式（Gao et al.）：
1. **Naive RAG** — 基础 RAG
2. **Advanced RAG** — 增加预检索和后检索阶段
3. **Modular RAG** — 包含更复杂的模式，需要编排和路由

#### Advanced RAG 系统的阶段：
- 预检索（Pre-retrieval）— 查询重写、查询实体提取、查询扩展等
- 检索（Retrieval）— 检索相关上下文
- 后检索（Post-retrieval）— 重排序、剪枝等
- 答案生成（Answer generation）

### 基础 GraphRAG 模式
- Basic Retriever
- Pattern Matching
- Cypher Templates
- Graph-Enhanced Vector Search
- Metadata Filtering
- Parent-Child Retriever

### 高级 GraphRAG 模式
- Dynamic Cypher Generation
- Global Community Summary Retriever
- Local Retriever
- Hypothetical Question Retriever

### 知识图谱模型
- Domain Graph
- Lexical Graph
- Parent-Child Lexical Graph
- Lexical Graph with Sibling Structure
- Lexical Graph with Extracted Entities
- Lexical Graph with Extracted Entities and Community Summaries
- Lexical Graph with Hierarchical Structure
- Lexical Graph with Hypothetical Questions
- Memory Graph
- Text Sequence

### 主题分类
According to Gao et al., there are three RAG paradigms.

### 知识图谱介绍

知识图谱特别适合表示结构和非结构化数据，通过连接元素组织。与传统数据库不同，知识图谱不需要刚性 schema，更灵活。

知识图谱中，事实和实体表示为带属性的节点，通过带类型的关系连接，关系也可携带属性。

几乎所有图模式中都会看到以下类型的实体：
- **Domain nodes（域节点）** — 表示应用领域
- **Domain relationships（域关系）**
- **Document nodes（文档节点）** — 表示摄入图中的非结构化文档
- **Chunk nodes（块节点）** — 至少包含 text 和 embedding 两个属性

### 检索器

#### Global Community Summary Retriever
- **别名：** Microsoft GraphRAG, Global Retriever, Query Focused Summarization
- **所需图形状：** Lexical Graph with Extracted Entities and Community Summaries
- **用途：** 回答"全局"问题，如总结整个数据库内容或查找跨整个数据的topic结构
- **前置处理：** 除了提取实体和关系，还需要在 Domain Graph 中形成层次化社区（使用 Louvain 或 Leiden 聚类算法），为每个社区生成 LLM 摘要
- **检索查询：** 默认实现不使用向量搜索获取相似社区，而是直接获取给定级别的所有社区摘要

变体：
1. Local Retriever 可以先在实体嵌入上执行向量搜索，然后遍历到相关实体、块或社区
2. 也可以先在社区摘要嵌入上执行向量相似度搜索来识别相关子图
3. DRIFT 是一种多阶段方法，先执行通用/基于向量的社区搜索，然后从结果中生成额外问题进行本地搜索

#### Local Retriever
- **别名：** Microsoft GraphRAG
- **所需图形状：** Lexical Graph with Extracted Entities and Community Summaries
- **描述：** 用户问题使用与创建实体嵌入相同的嵌入模型进行嵌入。在实体嵌入上执行向量相似度搜索，找到 k 个最相似的实体。从找到的实体开始执行图遍历。
- **用途：** 探索特定实体周围的知识，发现所有连接的实体和完整数据集内与其他实体的所有关系

#### Hypothetical Question Retriever
- **所需图形状：** Lexical Graph with Hypothetical Questions
- **背景：** 问题嵌入和适当答案或文本源的嵌入之间的向量相似度可能相当低。如果有问答对可用，在问题嵌入上执行向量相似度搜索可能比问题到块相似度搜索效果好得多。
- **描述：** 用户问题使用与创建问题嵌入相同的嵌入模型进行嵌入。在之前生成的问题上执行向量相似度搜索。找到 k 个最相似的问题，检索其相关块。
- **前置处理：** 使用 LLM 生成在块中回答的假设性问题。使用嵌入模型嵌入问题。记录问题与包含其答案的块之间的关系。
- **与 HyDE 的区别：** Hypothetical Question Retriever 生成假设性问题并与问题匹配；HyDE 生成假设性答案并与块匹配

### 图形状详解

#### Lexical Graph with Extracted Entities and Community Summaries
**Context：** 某些针对整个数据集的问题不仅涉及某些块中存在的内容，还搜索数据集中总体性的message。前述所有模式都无法回答这类"全局"问题。

**节点类型：**
- **Document nodes（文档节点）** — 包含文档名和来源，可包含额外元数据
- **Chunk nodes（块节点）** — 包含人类可读的块文本及其向量嵌入，可包含额外元数据
- **Entity nodes（实体节点）** — 包含实体名，额外包含描述和向量嵌入（名称和描述的嵌入），可包含基于提取提示的额外标签
- **Community nodes（社区节点）** — 包含与社区相关的所有数据：level、name、summary、full_content，可包含 weight 属性（表示社区跨多少块），可包含额外元数据

**关系类型：**
- **PART_OF** — 文档与块之间的关系
- **HAS_ENTITY** — 块与实体之间的关系
- **RELATES_TO** — 实体间关系，可有任何类型，基于提取提示，可有描述
- **IN_COMMUNITY** — 实体与社区节点（包含摘要）的关系
- **PARENT_COMMUNITY** — 社区连接到上一级社区节点

**描述：** 除了提取实体及其关系外，还需要使用 Leiden 算法在 Domain Graph 中形成层次化社区。为每个社区，LLM 将实体和关系信息总结为社区摘要。

**用于：** Global Community Summary Retrievers 和 Local Retrievers

### Text Chunking（文本分块）

文本文档可以是短的（社交媒体帖子）或很长的（书籍）。

较长的文本文档按顺序涵盖许多不同主题，因此需要将其结构化为语义连贯且专注于一个主题的小块。这个将文档拆分为小块的过程称为 **Chunking（分块）**。

**分块策略：**
1. **Splitting（分割）** — 按字符或 token 数将文档分割为等大小的部分，可选重叠（典型大小为 250-500 tokens，重叠 50-100 tokens）
2. **Hierarchical Document Chunking（层次化文档分块）** — 按词汇边界分割文档 — 章节、节、段落
3. **Sentence Chunking（句子分块）** — 将文档分割为单个句子
4. **Semantic Chunking（语义分块）** — 将文档分割为句子，生成嵌入，在嵌入向量距离超过某个阈值的边界处分割

### 研究论文列表

1. Graph Retrieval-Augmented Generation: A Survey
2. DiffKG: Knowledge Graph Diffusion Model for Recommendation
3. Unifying Large Language Models and Knowledge Graphs: A Roadmap
4. Talk like a Graph: Encoding Graphs for Large Language Models
5. A Benchmark to Understand the Role of Knowledge Graphs on LLM's Accuracy for QA on Enterprise SQL Databases
6. G-Retriever: RAG for Textual Graph Understanding and QA
7. GraphER: A Structure-aware Text-to-Graph Model for Entity and Relation Extraction
8. **From Local to Global: A Graph RAG Approach to Query-Focused Summarization** ← 微软 GraphRAG 论文
9. Retrieval-Augmented Generation with Knowledge Graphs for Customer Service QA
10. HybridRAG: Integrating Knowledge Graphs and Vector RAG for Efficient Information Extraction
11. GraphReader: Building Graph-based Agent to Enhance Long-Context Abilities of LLMs
12. LightRAG: Simple and Fast RAG
13. StructRAG: Boosting Knowledge Intensive Reasoning of LLMs via Inference-time Hybrid Information Structurization
14. Think-on-Graph: Deep and Responsible Reasoning of LLMs on Knowledge Graph
15. HippoRAG: Neurobiologically Inspired Long-Term Memory for LLMs
16. Medical Graph RAG: Towards Safe Medical LLM via Graph RAG
17. Don't Forget to Connect! Improving RAG with Graph-based Reranking
18. GRAG: Graph Retrieval-Augmented Generation
19. Plan-on-Graph: Self-Correcting Adaptive Planning of LLMs on Knowledge Graphs
20. Decoding on Graphs: Faithful and Sound Reasoning on Knowledge Graphs through Generation of Well-Formed Chains
21. Graph Chain-of-Thought: Augmenting LLMs by Reasoning on Graphs
22. SimGRAG: Leveraging Similar Subgraphs for Knowledge Graphs Driven RAG
23. Knowledge-Augmented Language Model Prompting for Zero-Shot Knowledge Graph QA
24. FactKG: Fact Verification via Reasoning on Knowledge Graphs
25. Variational Reasoning for QA with Knowledge Graph
26. HybGRAG: Hybrid RAG on Textual and Relational Knowledge Bases
27. Graph Linearization Methods for Reasoning on Graphs with LLMs
28. Retrieval-Augmented Generation with Graphs (GraphRAG)
29. GLiNER: Generalist Model for Named Entity Recognition using Bidirectional Transformer
30. Zep: A Temporal Knowledge Graph Architecture for Agent Memory
31. KARMA: Leveraging Multi-Agent LLMs for Automated Knowledge Graph Enrichment
32. PathRAG: Pruning Graph-based RAG with Relational Paths
33. A-MEM: Agentic Memory for LLM Agents
34. Agentic Deep Graph Reasoning Yields Self-Organizing Knowledge Networks
35. HiRAG: RAG with Hierarchical Knowledge
36. Affordable AI Assistants with Knowledge Graph of Thoughts
