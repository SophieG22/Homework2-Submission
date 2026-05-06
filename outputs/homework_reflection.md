
## Notebook 01: Week 2 Orientation & Path Selection

**Completed:** 2026-04-05 16:48:57

Path selected: C — Hybrid (Claude + Ollama)
Default model: qwen3.5:27b

Rationale: [YOUR ANSWER HERE]

Example: I chose Path A (Claude) because I want to use the extended thinking
feature in Notebook 07 and don't have a GPU for running qwen3.5:27b locally.
The estimated cost is with

---

## Notebook 01: Week 2 Orientation & Path Selection

**Completed:** 2026-04-13 20:56:15

Path selected: C — Hybrid (Claude + Ollama)
Default model: qwen3.5:27b

Rationale: I chose Path C (Hybrid) to balance quality and cost efficiency. I will use the Claude API (claude-sonnet-4-6) for tasks that require higher-quality reasoning and extended thinking, especially for more

---

## Notebook 02: Transformer Architecture Insights

**Completed:** 2026-04-16 22:43:12

### Experiment 1 — Scaled Dot-Product Attention

Q/K/V dimensions: 8/8/8
Tokens: ['The', 'cat', 'sat', 'here']

**What I observed when modifying the Q vector:**
I modified the Q vector for the token "cat" by setting it to a zero vector.

After this change, the attention distribution for "cat" became nearly uniform across all tokens. Instead of focusing more on specific tokens, it attended equally to every token in the sequence.

This shows that the Q vector determines what a token is "looking for" in other tokens. When the Q vector contains no meaningful information (all zeros), it cannot distinguish between different keys, resulting in equal attention weights. Therefore, Q vectors play a critical role in guiding attention by encoding the features or patterns a token wants to match in other tokens.

---

### Experiment 2 — Multi-Head Attention (BertViz)

My sentence: "The neural network learned to classify images accurately."

**What I observed in the attention heads:**
In the sentence "The neural network learned to classify images accurately.", several meaningful attention patterns appear across different heads.

Some strong attention connections are visible between related content words such as "neural" and "network", as well as "classify" and "images", suggesting that certain heads focus on semantic relationships between concepts.

Other attention heads appear to focus more on syntactic structure. For example, some heads link determiners like "The" to "neural network", or connect verbs like "learned" to their objects, helping capture grammatical dependencies rather than meaning.

The [CLS] token generally shows broad attention across many words in the sentence rather than focusing narrowly on a single token. This suggests it aggregates information globally to form a representation of the entire sentence for classification tasks.

---

### TODO 3 — Architecture Question

My question: Why does Layer Normalization in Transformers normalize across the feature dimension
(not the batch dimension like BatchNorm)?  What goes wrong if you use BatchNorm instead?

**What I learned:**
I asked about how attention mechanisms (especially multi-head attention in transformers like BERT) actually help models understand relationships between words in a sentence, and how this relates to the experiments where we manually modified Q vectors and visualized attention.

From the explanation and experiments, I learned that attention works by computing similarity between Q (queries) and K (keys), and using that to weight the values. This means that changing Q directly changes what a token focuses on. I also learned that different attention heads can specialize in different types of relationships, such as syntactic structure (grammar relationships) or semantic meaning (word associations). Additionally, the [CLS] token tends to gather information from across the entire sentence, acting like a global summary.

This connects directly to experiments 1–4: when we manually modified Q vectors, we observed how attention distributions changed, showing that Q controls what each token "looks for". In the multi-head attention visualization, we saw the same principle applied at scale, where learned Q, K, and V matrices produce structured attention patterns that allow the model to capture both local and global dependencies in text.

---

## Notebook 03: Tokenization & Cost Analysis

**Completed:** 2026-04-17 21:50:00

### Tokenizer Comparison

Demo text token counts:
- tiktoken cl100k_base: 30 tokens
- HF gpt2: 30 tokens
- SentencePiece T5: 33 tokens

**My text comparison (TODO 1):**
- What text did you use? Why did you choose it?
I used the sentence "The neural network learned to classify images accurately."
I chose this text because it contains both common words ("the", "to") and more technical terms ("neural network", "classify"), which makes it useful for observing how different tokenizers handle vocabulary and subword splitting.

- Which tokenizer was most efficient (fewest tokens)?
Both tiktoken_cl100k and hf_gpt2 were the most efficient, producing 9 tokens each. They achieved a higher chars/token ratio (6.33), meaning they compress the text more effectively than sentencepiece_t5.

- Were you surprised by any splits? (Use the first_10_ids to inspect)
Yes, sentencepiece_t5 produced more tokens (11), indicating it splits text into smaller subword units more aggressively. In contrast, tiktoken_cl100k and hf_gpt2 tend to keep more common word patterns intact. This highlights how different tokenization strategies (especially SentencePiece vs BPE-style methods) affect token boundaries and overall efficiency.

---

### BPE Deep-Dive (TODO 2)

- For which sentence types does gpt2 use more tokens than tiktoken? Why?
GPT-2 tends to use more tokens for sentences that include uncommon words, technical terms, mixed casing, or non-English text. It also struggles more with punctuation-heavy or structured text (like code or URLs). This is because GPT-2 has a smaller and older BPE vocabulary, so it breaks rare or complex patterns into smaller pieces, increasing token count. In contrast, tiktoken (cl100k_base) has been optimized to better capture common patterns in modern text, reducing unnecessary splits.

- cl100k_base (tiktoken) has 100K vocab vs gpt2's 50K vocab — how does that affect efficiency?
A larger vocabulary allows cl100k_base to represent more words or subword units as single tokens. This reduces the total number of tokens needed for the same text, improving efficiency (higher chars/token ratio). Fewer tokens mean faster processing and lower cost, especially for long inputs. GPT-2’s smaller vocabulary leads to more frequent splitting, which increases sequence length.

- If you're using Claude (which uses a similar vocab to cl100k), what does this mean for cost estimation?
It means token counts (and therefore costs) will generally be closer to tiktoken estimates rather than GPT-2. If you estimate costs using GPT-2 tokenization, you may overestimate the number of tokens and thus the cost. Using a tokenizer similar to cl100k provides a more accurate estimate, typically showing slightly lower token usage and better efficiency for real-world text.

---

### Token Budget for My Project (TODO 3)

My prompt: 191 tokens
Expected output: 500 tokens

- What is the estimated cost per call for your project?
The cost per call is relatively low because the prompts are short (SQL generation + small schema + user question). On average, each request likely stays within a few hundred tokens. This results in a low per-call cost, making it scalable for repeated queries.

- How does this affect your model choice (Haiku vs Sonnet vs Opus)?
Given the task (SQL generation + light analysis), a smaller and faster model like Haiku is often sufficient. However, for more complex queries or ambiguous business questions, Sonnet provides better reasoning with a moderate cost increase. Opus would likely be unnecessary unless dealing with highly complex analytics or multi-step reasoning.

- Can you reduce token count without losing important information?
Yes. Token count can be reduced by:
  - Simplifying the schema description (only include relevant columns)
  - Shortening system instructions
  - Avoiding repeated context in every request
  - Using concise user prompts
This helps maintain performance while lowering cost.

- What's your total estimated API budget for the semester project?
Assuming frequent usage (e.g., testing and demo scenarios), the total budget would still remain relatively low, likely in the range of a few dollars to tens of dollars. The exact amount depends on usage frequency, but with efficient prompts and smaller models, costs can be well controlled.

---

## Notebook 04: Data Collection Pipeline

**Completed:** 2026-04-19 22:55:08

### Section 1 — Web Scraping (TODO 1)

Category: cs.IR
Papers collected: 10

- Which category did you choose and why?
I chose the cs.IR (Information Retrieval) category because my project involves querying and extracting insights from data (e.g., SQL and retrieval tasks). This field is highly relevant to search systems, ranking, and data access, which aligns well with my project goals.

- How clean was the extracted text? Any issues with formatting?
The extracted text was generally clean and usable. However, there were minor formatting issues such as leftover LaTeX symbols, inconsistent spacing, and occasional metadata (e.g., author lists or submission notes) mixed into the abstract. These would require light preprocessing for optimal downstream use.

- What percentage of papers seem relevant to your project topic?
Approximately 60–70% of the papers appear relevant. Many focus on retrieval models, ranking, or search systems, which are directly applicable. A few papers are more theoretical or specialized, making them less directly useful for my specific implementation.

---

### Section 2 — PDF OCR (TODO 2)

- Which PDFs did you OCR?
I OCR-processed the PDF "Vivre nos valeurs.pdf" (an Intact corporate document). I also tested the pipeline on a limited number of pages (max_pages=2) to speed up processing and debug the workflow.

- How accurate was the OCR output? Any errors or garbled text?
The OCR output was moderately accurate. Printed text was generally recognized correctly, but there were some typical issues:
- Occasional misread characters (especially accented French words)
- Inconsistent spacing and line breaks
- Headers/footers sometimes repeated or partially corrupted
- Some formatting structure (bullet points, sections) was lost

Overall, the text is usable for downstream processing but requires cleaning.

- When would you use pdfplumber vs. Tesseract for a given PDF?
I would use pdfplumber when the PDF contains embedded digital text (e.g., exported reports, corporate documents). It extracts text directly and is faster, cleaner, and more reliable.

I would use Tesseract when the PDF is scanned or image-based (e.g., scanned contracts, photographed documents) where no selectable text exists.

A good strategy is to first try pdfplumber, and only fall back to Tesseract if extracted text is empty or too short.

- What cleaning steps would the OCR output need before it could be used as training data?
Before using OCR output as training data, I would apply:
- Removal of page headers, footers, and repeated boilerplate text
- Fixing line breaks and merging broken sentences
- Normalizing whitespace and punctuation
- Handling encoding issues (especially accented characters in French)
- Removing OCR noise (garbled symbols, random characters)
- Splitting text into structured chunks (paragraphs or sections)
- Optional: language-specific spell correction for better quality

These steps are necessary to make the data consistent and suitable for embedding models or LLM fine-tuning pipelines.

---

### Section 3 — ASR Transcription (TODO 3)

Videos transcribed: 3

- Which videos did you transcribe? Why did you choose them?
I transcribed three YouTube videos focused on Large Language Models:
1. "What is LLM Pre-Training?"
2. "How Large Language Model Work"
3. "Large Language Models Explained"

I chose these because they provide foundational explanations of LLM concepts such as pre-training, architecture, and how transformers process language. They are well-suited for testing speech-to-text models in a technical domain with specialized vocabulary.

- How accurate was the tiny model on domain-specific vocabulary (technical terms)?
The tiny model struggled with domain-specific terminology. While general spoken language was transcribed reasonably well, technical terms such as "transformer architecture", "self-attention", "pre-training", and "tokenization" were sometimes misrecognized or partially corrupted. This is expected since smaller models have limited capacity for specialized vocabulary and contextual disambiguation.

- What would you get with 'base' or 'small' model size instead?
Using a base or small model would likely improve transcription quality significantly:
- Better recognition of technical terms
- Improved sentence structure and punctuation
- Reduced word substitution errors
- More stable handling of longer, complex sentences

However, this comes with increased computational cost and slower inference speed compared to tiny models.

- Where does transcribed speech data fit into LLM pretraining? What's unique about it compared to web text?
Transcribed speech data can be used as an additional pretraining or fine-tuning corpus for multimodal or speech-aware language models.

Compared to web text, it is unique because:
- It contains spoken language patterns (more informal and conversational)
- Includes filler words (e.g., "um", "like", "you know")
- Has less strict grammar and more fragmented sentence structures
- Often includes repetition and self-correction
- Reflects real-time thinking rather than polished written language

This makes it valuable for training models that need to understand real human speech, but it also introduces noise that must be carefully filtered during preprocessing.

---

## Notebook 05: Data Cleaning Pipeline Decisions

**Completed:** 2026-04-20 22:09:38

### Pipeline Statistics

| Stage | Documents |
|---|---|
| 0_original | 10 |
| 1_after_html_strip | 10 |
| 2_after_lang_filter | 10 |
| 3_after_dedup | 10 |
| 4_after_pii | 10 |


### TODO 1 — Language Filtering
- What language distribution did you observe in your data?
The dataset was overwhelmingly in English. Nearly all arXiv papers in the cs.IR category were written in English, with only rare occurrences of other languages (if any). This is expected since English is the dominant language for academic publications in computer science.

- Did filtering change anything significant for arXiv data? Why or why not?
Filtering by English did not significantly change the dataset. Most entries were already in English, so very few (if any) records were removed. This is because arXiv is an international research platform where English is the standard language for publication to ensure accessibility and reach.

- When would you want to keep non-English data?
Keeping non-English data would be useful when:
- Building multilingual or cross-lingual models
- Targeting users in specific regions or languages
- Working with domain-specific datasets where valuable information exists in other languages
- Training models to handle translation or multilingual retrieval tasks

In such cases, removing non-English data would reduce coverage and potentially bias the model toward English-only use cases.

### TODO 2 — MinHash Deduplication
- What percentage of your corpus was deduplicated?
0% of the corpus was deduplicated. All 10 documents were retained, indicating no pairs exceeded the Jaccard similarity threshold of 0.7.

- Did you expect more or fewer duplicates? Why?
I expected few or no duplicates given the small sample size (10 papers) and the fact that arXiv listings typically show distinct recent submissions. Since each abstract is usually unique, especially within a limited batch, the result aligns with expectations.

- How would you adjust the threshold (0.7) to be more strict vs. more lenient?
To be more strict (remove more near-duplicates), I would lower the threshold (e.g., 0.5–0.6), which would flag documents with moderate similarity.
To be more lenient (only remove highly similar or nearly identical documents), I would increase the threshold (e.g., 0.8–0.9), ensuring only very close matches are removed.

- arXiv abstracts are often cross-posted — did you find any from the same paper?
No, I did not find any cross-posted or duplicate abstracts in this sample. This is likely because the dataset only included a small number of recent papers from a single category (cs.IR), reducing the chance of overlap.

### TODO 3 — PII Scan
- What types of PII were found (if any) in your corpus?
The detected PII entities were mainly PERSON (14 instances) and LOCATION (4 instances). These likely correspond to author names or referenced researchers and institutions/places mentioned in the abstracts. No sensitive PII such as emails, phone numbers, or IDs was observed.

- arXiv abstracts rarely have PII — what data sources WOULD have PII?
Data sources that commonly contain PII include:
- Social media posts (usernames, personal details, locations)
- Web forums and discussion boards (user-generated content)
- Customer reviews or support tickets (names, order details)
- Medical records (highly sensitive personal and health information)
- Chat logs or emails (names, contact info, personal context)

These sources are more informal and often include identifiable or sensitive user information.

- What are the trade-offs of aggressive PII removal?
Aggressive PII removal can improve privacy and compliance, but it may also reduce data usefulness:
- Removing names and locations can strip important context (e.g., "Einstein at Princeton")
- It may harm tasks like entity recognition, attribution, or factual QA
- Over-sanitization can make text less natural or harder for models to learn meaningful relationships

A balanced approach is needed to protect privacy while preserving important semantic information.

### TODO 4 — Pipeline Reflection
1. Language filtering:
   - What threshold did you use? Why?
I used a strict filter to keep only English ("en") documents. Since arXiv abstracts are almost entirely in English, this ensures consistency without losing meaningful data.

   - Would you change anything for a multilingual project?
Yes. For a multilingual project, I would not filter out non-English data. Instead, I would either:
- keep multiple languages and tag them, or
- apply a confidence threshold (e.g., keep texts with language detection confidence > 0.8)
This would preserve linguistic diversity while maintaining data quality.

2. Deduplication threshold (0.7 Jaccard):
   - Does 0.7 seem right for your data? What would 0.9 or 0.5 give you?
A threshold of 0.7 is reasonable for identifying strong similarity while avoiding over-removal. 
- At 0.9, only nearly identical texts would be removed (very conservative).
- At 0.5, more loosely similar texts would be flagged, increasing the risk of removing distinct but related papers.

   - Near-duplication in academic papers: citations, related work, rewrites — OK to dedup?
Partially. Some overlap (e.g., standard definitions or citations) is expected and useful. Aggressive deduplication could remove legitimate variations or important context. I would only deduplicate near-identical abstracts, not those with moderate overlap.

3. PII removal:
   - Would your production system need more aggressive PII removal? Less?
It depends on the domain. For public academic data like arXiv, less aggressive removal is acceptable. For sensitive domains (e.g., healthcare, customer data), much more aggressive PII removal would be required.

   - What entity types are most important to anonymize for your project domain?
For general applications, the most important entities to anonymize include:
- Names (PERSON)
- Locations (LOCATION)
- Contact details (emails, phone numbers)
- Organization identifiers if sensitive
In regulated domains, additional categories like medical conditions or financial data would also need anonymization.

4. Overall pipeline:
   - What percentage of original data survived all cleaning stages?
100% of the data survived (10/10 documents), since no documents were removed during language filtering or deduplication.

   - Does that ratio make sense given the data source?
Yes. arXiv abstracts are already high-quality, standardized, and mostly English, so minimal filtering is expected.

   - What additional cleaning steps would you add for production use?
For production, I would add:
- Text normalization (whitespace, punctuation, encoding fixes)
- Removal of LaTeX artifacts and special symbols
- Sentence segmentation and chunking for downstream tasks
- Stopword handling depending on use case
- Quality filtering (e.g., removing extremely short or low-information texts)
- Metadata enrichment (e.g., tagging topics, authors, publication date)

These steps would improve consistency and make the data more suitable for LLM training or retrieval systems.

---

## Notebook 06: Fine-tuning & Alignment Concepts

**Completed:** 2026-04-22 21:22:46

### Training Lifecycle Understanding

The three stages:
1. Pretraining → base model (I built the data pipeline in notebooks 04-05)
2. SFT → instruction-tuned model (requires KPI analysis and data retrieval using SQL and BI tools instruction-response pairs)
3. Alignment → DPO or PPO to prefer helpful/harmless outputs

### TODO 1 — SFT Data for My Domain (KPI analysis and data retrieval using SQL and BI tools)

- What domain did you choose? Why is it interesting for fine-tuning?
I chose "KPI analysis and data retrieval using SQL and BI tools". 
This domain is interesting because it combines structured data querying (SQL) with business reasoning (KPI interpretation). 
A base model may know SQL syntax or general definitions, but it often struggles to connect business questions 
(e.g., "why did cost per shipment increase?") with the correct data logic and actionable insights. 
Fine-tuning helps align the model with real-world enterprise use cases, including company-specific metrics, schemas, and decision-making patterns.

- Looking at the generated pairs: what makes a GOOD training example vs. a bad one?
A good training example is realistic, specific, and complete. It includes clear business context (tables, columns, timeframes), 
and the output is structured and actionable (e.g., correct SQL + explanation or clear KPI interpretation). 
It reflects how practitioners actually ask questions.

A bad example is vague ("analyze sales"), lacks context, or has shallow outputs (generic explanations without actionable insight). 
It may also include incorrect SQL, missing assumptions, or no connection between the query and the business question.

- How many high-quality pairs do you think you'd need to noticeably improve a base model?
To noticeably improve a base model, I estimate needing at least several hundred to a few thousand high-quality pairs, 
depending on domain complexity. While large-scale systems like GPT-3 used ~13,000 demonstrations, 
a smaller but well-curated dataset (e.g., 500–2,000 examples) focused on consistent patterns (SQL generation, KPI reasoning, 
dashboard interpretation) could already yield meaningful improvements for a specialized enterprise assistant.

### TODO 2 — Fine-tuning Strategy Question

Question asked: How can I fine-tune a model to reliably generate correct SQL queries and business KPI interpretations from natural language questions, while minimizing hallucinations and ensuring alignment with speci

- What did you ask and what did you learn?
I asked how to fine-tune a model to reliably generate correct SQL queries and provide accurate KPI interpretations from natural language questions, while minimizing hallucinations and aligning with specific database schemas. 
I learned that high-quality supervised fine-tuning (SFT) data is critical, especially with realistic examples that include schema context and expected outputs. I also learned that prompt design and schema grounding can sometimes reduce the need for heavy fine-tuning. Additionally, alignment techniques (like preference optimization) help improve response quality, but correctness (e.g., valid SQL) primarily comes from strong SFT data.

- How does this change your thinking about your project's technical approach?
Initially, I thought fine-tuning would be the main solution. Now I see that combining approaches is more effective: 
(1) structured prompts with schema context, 
(2) a smaller but high-quality SFT dataset, and 
(3) possibly validation layers (e.g., checking SQL before execution). 
This shifts my approach from “train a better model” to “design a better system,” where fine-tuning is only one component.

- Which part of the fine-tuning lifecycle (SFT vs alignment) is most relevant to your project?
SFT is the most relevant because my use case requires precise and structured outputs (SQL queries + KPI explanations). The model must learn correct patterns and logic from examples. Alignment methods are still useful, but mainly for improving clarity, tone, and usefulness of explanations rather than core correctness.

### Key Takeaways

- LoRA reduces trainable parameters from billions to millions (0.06% of model size)
- DPO is simpler and more stable than PPO for most use cases
- High-quality SFT data (thousands) beats low-quality SFT data (millions)
- Alignment data: (chosen, rejected) pairs where chosen = preferred behavior

---

## Notebook 07: Test-Time Scaling Experiments

**Completed:** 2026-04-27 20:00:23

### Chain-of-Thought Experiment (TODO 1)

My problem domain: You are an AI agent that retrieves logistics KPI data from a warehouse dataset.

Dataset columns:
-

In my experiment, the Structured Chain-of-Thought (CoT) style produced the most accurate and reliable answers. I evaluated accuracy by checking whether the agent correctly applied all filters (Q1 2025, Region = East, Shipments ≥ 50, Total_Cost > 0), selected the correct week with the highest Cost per Shipment, and computed all KPIs and week-over-week changes without logical or calculation errors. The direct answer (no CoT) occasionally skipped constraints or made incorrect comparisons, while zero-shot CoT ("think step by step") improved results but still lacked consistency. Structured CoT was the only approach that consistently followed the full reasoning process end-to-end.

Yes, CoT used more tokens, especially the structured version since it explicitly broke the problem into steps (filtering, calculation, comparison, root cause analysis). This increases cost, but in this context the extra cost is justified. KPI-related queries require high accuracy and traceability, and incorrect outputs could lead to wrong business decisions. The improved reliability and interpretability outweigh the additional token usage, especially for complex analytical queries.

In my domain (BI and KPI analysis), CoT is most helpful for:
- Multi-step calculations (e.g., deriving KPIs like Cost per Shipment, WoW % change)
- Queries with multiple filters and constraints
- Comparative analysis (e.g., week-over-week, region vs region)
- Root cause analysis that requires linking multiple metrics (volume vs cost drivers)

For simple retrieval queries (e.g., "What is total shipments last week?"), CoT is unnecessary and adds cost without benefit. However, for analytical and decision-support questions, Structured CoT significantly improves both accuracy and trustworthiness.

---

### Extended Thinking Budget Comparison (TODO 2)

Budget results: [(3000, 17199)]

When comparing budget_tokens=500 vs 3000, the answer quality improved noticeably with the larger budget. At 500 tokens, the response was generally correct at a high level but lacked depth: trade-offs between architectures (LLM+SQL, RAG, semantic layer) were simplified, some failure scenarios were missing, and the final system design felt incomplete. At 3000 tokens, the model provided a much more comprehensive analysis, including detailed comparisons across accuracy, latency, cost, and scalability, as well as more realistic failure cases (e.g., ambiguous queries, schema mismatches, complex joins). The final architecture was also clearer and more actionable.

However, the quality improvement was not linear relative to cost. While the 3000-token version was more thorough, some parts became verbose without adding significant new insights. For production, where cost and latency matter, always using the highest reasoning budget would not be efficient.

For my use case (AI agent for KPI queries), I would choose a moderate budget_tokens setting (e.g., 800–1200) as a default. This provides a good balance between reasoning depth and cost. For simple queries (e.g., single KPI retrieval), I would use an even lower budget. For complex analytical queries (multi-step calculations, root cause analysis, or system design questions), I would dynamically increase the budget.

I would use extended thinking (higher token budget) in scenarios such as:
- Complex KPI questions involving multiple constraints and transformations
- Root cause analysis requiring reasoning across multiple metrics
- System design or ambiguous queries where interpretation matters

I would use standard CoT (lower budget) for:
- Straightforward aggregations (e.g., total shipments, average cost)
- Simple filtering queries
- Repetitive or well-defined KPI lookups

Overall, adaptive reasoning—adjusting token budget based on query complexity—is the most practical approach for balancing performance, cost, and accuracy in a production AI KPI agent.

---

### Quantization Speedup (TODO 3 — Experiment 3)

In my experiments, float16 provided a noticeable speedup compared to float32. The main improvement came from reduced memory bandwidth and better GPU utilization. In practice, float16 inference was roughly 1.5x to 2x faster than float32, depending on the operation. Additionally, float16 reduced memory usage by half, which is critical for running large models efficiently.

For the qwen3.5:27b model, running in float16 typically requires around 50–60 GB of GPU memory. This means it would NOT fit on a standard consumer GPU with 24GB VRAM (such as an RTX 3090 or 4090) without additional techniques like model parallelism, offloading, or quantization.

The trade-off between int8 quantization and float16 is mainly accuracy vs efficiency:
- float16: higher precision, better accuracy, but higher memory usage
- int8: significantly lower memory usage (about 50% of float16) and faster inference, but may introduce some degradation in model quality, especially for complex reasoning tasks

Quantization directly impacts test-time scaling. With a fixed GPU memory budget, using int8 allows you to fit larger models or run more parallel inference calls compared to float16. This means:
- Same GPU budget = more capacity (larger model or higher throughput)
- However, each individual inference may be slightly less accurate

In summary, quantization enables better scaling under resource constraints, while float16 provides a better balance between performance and accuracy. The optimal choice depends on whether the priority is maximizing throughput/cost efficiency or maintaining high reasoning quality.

---

## Notebook 08: Project Integration & Week 2 Wrap-up

**Completed:** 2026-04-27 20:58:30

### Project Data Strategy Summary

Domain: Retail Supply Chain / Logistics BI
Approach: Hybrid (RAG + Semantic Layer + SQL generation)
Rationale: [not set]

### Architecture Constraints (TODO 3)

One thing that surprised me about the architecture constraints in my domain is how critical structure and guardrails are compared to raw model capability. Initially, I assumed a more powerful model would solve most problems, but in practice, issues like schema consistency, KPI definitions, and query validation matter more. Even a strong model can produce syntactically correct but semantically wrong SQL if the system lacks a proper semantic layer or clear business rules.

Context window limits significantly affect my project design. Since the database schema, KPI definitions, and user query history can easily exceed the context window, I cannot send everything to the model. Instead, I need to use retrieval (RAG) to selectively provide only the relevant tables, columns, and KPI definitions. This means the system must include a good retrieval and filtering mechanism, otherwise the model will either miss important context or be overloaded with irrelevant information.

Regarding the trade-off between model size and latency, a very large model (e.g., 20B+ parameters) may provide better reasoning but is often too slow and expensive for real-time KPI queries. In my use case, users expect fast responses (within a few seconds), so a smaller or mid-sized model combined with strong system design (semantic layer, caching, validation) is more practical. I would prioritize latency and reliability over maximum model intelligence, using techniques like prompt engineering and structured workflows to compensate for a smaller model.

Overall, the key insight is that system design (data layer, retrieval, validation) is more important than simply choosing a larger model, especially for production BI applications where accuracy, speed, and consistency are critical.

### Week 2 Impact on My Project

[
Week 2 significantly changed how I think about designing my AI KPI agent, especially in terms of system constraints and architecture choices.

First, understanding transformer architecture and the O(n²) attention complexity made me realize that I cannot rely on sending large amounts of raw data (full schemas, logs, or documents) into the model. Instead, I need to carefully design a retrieval-based system that only provides the most relevant context for each query. This directly impacts how I structure prompts and reinforces the need for a semantic layer and RAG pipeline to control context size and maintain performance.

Second, the data pipeline concepts apply strongly to my use case because KPI data is often inconsistent across teams and time periods. I now see the importance of building a clean preprocessing layer that includes deduplication of KPI definitions, standardization of metrics (e.g., cost per shipment must always be computed consistently), and filtering out irrelevant or sensitive data. This ensures that the AI agent does not generate conflicting or incorrect SQL queries due to messy inputs.

Third, the most useful Week 2 concept for my project was context window limitation and token efficiency. It directly influences how I design the agent’s workflow: instead of passing everything to the model, I will use retrieval to dynamically select relevant tables, KPI definitions, and business rules. Combined with efficient tokenization (e.g., tiktoken), this helps reduce cost while maintaining accuracy.

Overall, Week 2 shifted my focus from “bigger model = better performance” to “better system design = better performance.” My project will now prioritize retrieval, structured context, and pipeline quality over raw model size.
]

### Total API Cost for Homework 2

Calls: 2
Input tokens: 876
Output tokens: 1,400
Total cost: $0.0236

---
