# GraphRAG: Unlocking LLM discovery on narrative private data

**Source:** Microsoft Research Blog
**URL:** https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data/
**Published:** February 13, 2024
**Authors:** Jonathan Larson (Partner Data Architect), Steven Truitt (Principal Program Manager)
**Retrieved:** 2026-04-20

## Full Article Text

Perhaps the greatest challenge – and opportunity – of LLMs is extending their powerful capabilities to solve problems beyond the data on which they have been trained, and to achieve comparable results with data the LLM has never seen. This opens new possibilities in data investigation, such as identifying themes and semantic concepts with context and grounding on datasets. In this post, we introduce GraphRAG, created by Microsoft Research, as a significant advance in enhancing the capability of LLMs.

Retrieval-Augmented Generation (RAG) is a technique to search for information based on a user query and provide the results as reference for an AI answer to be generated. This technique is an important part of most LLM-based tools and the majority of RAG approaches use vector similarity as the search technique. GraphRAG uses LLM-generated knowledge graphs to provide substantial improvements in question-and-answer performance when conducting document analysis of complex information. This builds upon our recent research, which points to the power of prompt augmentation when performing discovery on private datasets. Here, we define private dataset as data that the LLM is not trained on and has never seen before, such as an enterprise's proprietary research, business documents, or communications.

Baseline RAG was created to help solve this problem, but we observe situations where baseline RAG performs very poorly:
- Baseline RAG struggles to connect the dots. This happens when answering a question requires traversing disparate pieces of information through their shared attributes in order to provide new synthesized insights.
- Baseline RAG performs poorly when being asked to holistically understand summarized semantic concepts over large data collections or even singular large documents.

## Applying RAG to private datasets

To demonstrate the effectiveness of GraphRAG, let's start with an investigation using the Violent Incident Information from News Articles (VIINA) dataset. This dataset was chosen due to its complexity and the presence of differing opinions and partial information. It is a messy real-world test case that was recent enough not to be included in the LLM base model's training.

For this research, we use thousands of news articles from both Russian and Ukrainian news sources for the month of June 2023, translated into English, to create a private dataset on which we will perform our LLM-based retrieval. The dataset is far too large to fit into an LLM context window, thus demanding a RAG approach.

### Query: "What is Novorossiya?"

**Baseline RAG:** "The term 'Novorossiya' is not mentioned in the provided context..." (failed to answer)

**GraphRAG:** Successfully identifies Novorossiya as a political movement, provides historical context, relationships, and provenance links.

### Query: "What has Novorossiya done?"

**Baseline RAG:** "The text does not provide specific information on what Novorossiya has done." (complete failure)

**GraphRAG:** Detailed answer identifying Novorossiya's involvement in destructive activities, with specific entity relationships and source provenance.

### Query: "What are the top 5 themes in the data?"

**Baseline RAG:** Returns irrelevant themes (urban development, Putin meeting, etc.) — none related to the actual dataset content (Ukraine war).

**GraphRAG:** Accurately identifies: (1) Conflict and Military Activity, (2) Political and Governmental Entities, (3) Infrastructure and Environmental Concerns, (4) Community Analysis and Threat Assessment, (5) Health and Humanitarian Concerns.

## Creating LLM-generated knowledge graphs

The basic flow that underpins GraphRAG:
1. The LLM processes the entire private dataset, creating references to all entities and relationships within the source data, which are then used to create an LLM-generated knowledge graph.
2. This graph is then used to create a bottom-up clustering that organizes the data hierarchically into semantic clusters. This partitioning allows for pre-summarization of semantic concepts and themes.
3. At query time, both of these structures are used to provide materials for the LLM context window when answering a question.

## Result metrics

GraphRAG consistently outperforms baseline RAG on:
- **Comprehensiveness** (completeness within the framing of the implied context)
- **Human enfranchisement** (provision of supporting source material)
- **Diversity** (provision of differing viewpoints)

Faithfulness measured via SelfCheckGPT shows GraphRAG achieves similar faithfulness to baseline RAG.

## Next steps

By combining LLM-generated knowledge graphs and graph machine learning, GraphRAG enables answering important classes of questions impossible with baseline RAG alone. Promising results on social media, news articles, workplace productivity, and chemistry.

---

## Footnotes

[1] Baseline RAG comparison used LangChain's Q&A as representative example.

[2] VIINA dataset contains sensitive topics related to the Ukraine conflict. Used solely to showcase data analysis tools.
