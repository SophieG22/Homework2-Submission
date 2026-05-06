# Project Update — Week 2

**Generated:** 2026-04-27 20:54:25
**Student Name:** [Sophie]

---

## Original Project Definition (Week 1)

# My Research Agent Project
**Created:** 2026-04-12 15:59:15


# PROJECT DEFINITION TEMPLATE

## 1. PROJECT TITLE
AI-Powered Natural Language Database Query & Retrieval Agent

## 2. THE PROBLEM
Business users and analysts often need to retrieve data from databases but must rely on SQL knowledge or engineering support. This slows down decision-making and creates dependency bottlenecks. Writing correct SQL queries can also be error-prone for non-technical users.

## 3. YOUR SOLUTION
My agent will allow users to ask questions in natural language and automatically retrieve structured results from a database. It will:
1. Interpret user questions in natural language
2. Convert them into safe and optimized SQL queries
3. Execute queries against a connected database
4. Validate and sanitize results
5. Return structured outputs (tables, summaries, or charts)
6. Optionally explain how the result was generated

## 4. USER WORKFLOW
- User inputs: a question like "What were total sales last month by region?"
- Agent does:
  - Understands intent and identifies relevant tables/columns
  - Generates SQL query
  - Runs query on database
  - Processes results into readable format
- User receives:
  - Table of results (Markdown/CSV)
  - Optional natural language summary
  - Optional visualization (bar chart, trend line)

## 5. COMPONENTS
☑ CO-STAR prompting - used to structure SQL generation prompts (context, role, constraints, output format)  
☑ Structured outputs (JSON) - enforce SQL + explan

---

## Week 2 Updates

### Data Strategy

| Aspect | Plan |
|---|---|
| Scraping targets | ['Internal SQL database (shipments, cost, miles, cube_ft)', 'KPI definitions and business rules documentation (Excel / PDFs)', 'Power BI reports and semantic layer metadata', 'Historical query logs (user questions → SQL)'] |
| Expected volume | Structured data: millions of rows; Unstructured docs: ~200–500 documents (~300K–800K tokens) |
| Cleaning concerns | ['Inconsistent KPI definitions across teams', 'Missing or null values in shipment / cost fields', 'Duplicate or conflicting business rules', 'Non-standard column naming in SQL tables', 'PII or sensitive business data in logs'] |
| Tokenizer | tiktoken cl100k_base (optimized for GPT models) |
| Est. cost per call | $0.001–$0.01 depending on query complexity and token usage |
| Approach | Hybrid (RAG + Semantic Layer + SQL generation) |

### Architecture Constraints

# LLM Deployment Analysis: Retail Supply Chain / Logistics BI

## 1. Typical Input Lengths in Your Domain

### Document Categories & Token Estimates

| Input Type | Typical Token Range | Frequency |
|------------|-------------------|-----------|
| Purchase Orders (single) | 500–2,000 | Very High |
| Supplier invoices / GRNs | 800–3,000 | Very High |
| Shipment manifests (full container) | 2,000–8,000 | High |
| Warehouse inventory snapshots (CSV) | 5,000–40,000 | Medium |
| Demand forecasting reports | 3,000–15,000 | Medium |
| Supplier contracts / SLAs | 8,000–50,000 | Low |
| Multi-modal BI dashboards (exported) | 10,000–60,000 | Medium |
| **Historical transaction logs (30-day)** | **80,000–500,000+** | **Critical** |
| EDI 850/856/810 batch files | 15,000–200,000 | High |
| Route optim

### Key Learnings from Week 2

- Transformer attention is O(n²) — must plan for context window limits
- Tokenizer choice affects cost: tiktoken (cl100k) is most efficient for English
- Data cleaning pipeline: language filter → dedup → PII removal
- Extended thinking improves reasoning at ~2× token cost
- Fine-tuning covered conceptually; full implementation in later class

### Updated Technical Approach

[
Based on Week 2 learnings, I refined my approach for building the AI KPI agent across several dimensions:

1. Model Choice:
Given the latency requirement (<3 seconds) and cost constraints, I will prioritize a mid-sized, efficient model rather than the largest available model. Performance will be improved through better system design (semantic layer, retrieval, validation) instead of relying solely on model size.

2. Data Pipeline:
I will implement a structured data pipeline:
- Language filtering to ensure consistency (primarily English/French if needed)
- Deduplication of KPI definitions and documents
- Removal of sensitive or irrelevant information (PII, internal identifiers)
Additionally, I will standardize KPI definitions to avoid conflicting business logic.

3. Tokenization Strategy:
I will use tiktoken (cl100k_base) to optimize token efficiency and reduce API cost. Since most queries are short but may require structured context (schema + KPI definitions), minimizing token usage is important for scalability.

4. Context Window Strategy:
Due to the O(n²) cost of transformer attention, I will avoid sending full schemas or large documents. Instead:
- Use RAG to retrieve only relevant tables, columns, and KPI definitions
- Limit context to the top-k most relevant chunks
- Use structured prompts to reduce unnecessary tokens
This ensures the model stays within context limits while maintaining accuracy.

5. Approach (RAG vs Fine-tuning):
For this use case, I will prioritize a hybrid approach (RAG + semantic layer + SQL generation) instead of fine-tuning:
- RAG allows dynamic retrieval of up-to-date KPI definitions and schema
- A semantic layer ensures consistent business logic
- Fine-tuning is less suitable because KPI logic changes over time and requires flexibility
Fine-tuning may be considered later for improving SQL generation consistency, but not as the primary approach.

Overall, Week 2 reinforced that system design (retrieval, structure, and constraints) is more important than model size alone. My focus will be on building a reliable, scalable pipeline that balances accuracy, latency, and cost.
]

---

*Updated after completing Week 2 notebooks 00–08.*
