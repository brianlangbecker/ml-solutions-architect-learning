# LLM & GenAI Guide for Solutions Architects

## Overview

This guide covers Large Language Models (LLMs) and Generative AI from an architectural perspective - focusing on when to use what, cost implications, and production considerations.

---

## LLM Landscape

### Model Comparison (as of 2024-2025)

| Model Family      | Provider    | Strengths                         | Best For                             |
|:------------------|:------------|:----------------------------------|:-------------------------------------|
| GPT-4 / GPT-4o    | OpenAI      | Reasoning, coding, general tasks  | Complex tasks, production APIs       |
| Claude 3.5/4      | Anthropic   | Long context, safety, analysis    | Document analysis, careful tasks     |
| Gemini 1.5/2      | Google      | Multimodal, long context          | Google ecosystem, video/audio        |
| Llama 3.x         | Meta        | Open source, self-hostable        | Privacy-sensitive, cost optimization |
| Mistral           | Mistral AI  | Efficient, open weights           | European data residency, efficiency  |
| Command R+        | Cohere      | RAG-optimized, enterprise         | Enterprise search, RAG applications  |


### Model Size vs Capability Trade-offs

| Model Tier   | Parameters     | Typical Use Case                  | Cost (per 1M tokens)  |
|:-------------|:---------------|:----------------------------------|:----------------------|
| Small        | 7 - 8B         | Simple classification, extraction | $0.10 - $0.50         |
| Medium       | 13 - 30B       | General tasks, good quality       | $0.50 - $2.00         |
| Large        | 70B+           | Complex reasoning, high quality   | $2.00 - $15.00        |
| Frontier     | 100B+ / MoE    | Best quality, hardest tasks       | $10.00 - $60.00       |

**SA Insight:** Start with the smallest model that meets quality requirements. You can always upgrade; it's harder to optimize costs after launch.

---

## The LLM Decision Framework

### When to Use LLMs

✅ **Good fit:**
- Unstructured text understanding/generation
- Tasks requiring reasoning or common sense
- Flexible input formats (natural language)
- Prototyping and iteration speed matters
- Human-like interaction needed

❌ **Poor fit:**
- Deterministic outputs required (use traditional code)
- Real-time latency < 100ms (use simpler models)
- Structured data processing (use SQL/pandas)
- Math-heavy computation (use calculators/code)
- Cost-sensitive high-volume (consider smaller models)

### Prompt Engineering vs Fine-tuning vs RAG

```
Start Here: Can prompt engineering solve it?
      ↓
     Yes → Use prompts (cheapest, most flexible)
      ↓
     No → Does the model lack specific knowledge?
            ↓
           Yes → Use RAG (add your documents)
            ↓
           No → Does it need different behavior/style?
                  ↓
                 Yes → Fine-tune (expensive, less flexible)
                  ↓
                 No → Try a different/larger model
```

### Decision Matrix

| Scenario                                | Solution             | Why                                   |
|:----------------------------------------|:---------------------|:--------------------------------------|
| Model doesn't know about your products  | RAG                  | Add knowledge without retraining      |
| Need specific output format             | Prompt engineering   | Few-shot examples usually work        |
| Want different tone/personality         | Prompt or fine-tune  | Try prompts first                     |
| Domain-specific terminology             | RAG + fine-tune      | RAG for facts, fine-tune for style    |
| Model hallucinates on your domain       | RAG                  | Ground responses in your documents    |
| Need to reduce token usage              | Fine-tune            | Shorter prompts after training        |
| Compliance requires auditability        | RAG                  | Can cite sources                      |

---

## RAG (Retrieval-Augmented Generation)

### Architecture Overview

```
Document Ingestion (offline, run once or periodically):

  Documents → Chunker → Embedding Model → Vector Database
     │           │            │                │
     │      Split into    Convert to      Store for
     │      passages      vectors         similarity search


Query Time (every request):

  User Query → Embedding → Vector Search → Top K Chunks
       │           │             │              │
       │      Same model    Find similar    Retrieve
       │      as ingestion  documents       context
       │                                       │
       │                                       ▼
       └──────────────────────────────→ Prompt Assembly
                                              │
                                              ▼
                                            LLM
                                              │
                                              ▼
                                          Response
```

### Chunking Strategies

| Strategy          | Chunk Size       | Overlap      | Best For                      |
|:------------------|:-----------------|:-------------|:------------------------------|
| Fixed size        | 256 - 512 tokens | 10 - 20%     | General purpose, simple       |
| Sentence-based    | 3 - 5 sentences  | 1 sentence   | Conversational content        |
| Paragraph-based   | 1 paragraph      | None         | Well-structured documents     |
| Semantic          | Variable         | Variable     | Mixed content, best quality   |
| Document-aware    | By section       | None         | Technical docs, legal         |

**SA Insight:** Start with 512 tokens, 50 token overlap. Tune based on retrieval quality, not theory.

### Vector Database Selection

| Database    | Type          | Strengths                    | Best For                               |
|:------------|:--------------|:-----------------------------|:---------------------------------------|
| Pinecone    | Managed       | Easy, scalable, fast         | Production, teams without DB expertise |
| Weaviate    | Open source   | Hybrid search, flexible      | Self-hosted, hybrid search needs       |
| Qdrant      | Open source   | Performance, filtering       | High-performance self-hosted           |
| Chroma      | Open source   | Simple, local-first          | Prototyping, small scale               |
| pgvector    | Postgres ext  | Familiar, transactional      | Already using Postgres                 |
| OpenSearch  | AWS managed   | AWS integration, hybrid      | AWS shops, existing OpenSearch         |

**Decision Factors:**
- **Managed vs self-hosted:** Managed = less ops, self-hosted = more control
- **Scale:** < 1M vectors = almost anything works; > 10M = need serious infrastructure
- **Hybrid search:** Need keyword + semantic? Weaviate, OpenSearch, or Pinecone

### RAG Quality Optimization

| Problem                  | Symptom                         | Solution                                |
|:-------------------------|:--------------------------------|:----------------------------------------|
| Wrong chunks retrieved   | Answers unrelated to question   | Improve chunking, add metadata filters  |
| Partial information      | Answer incomplete               | Increase top_k, use reranking           |
| Too much noise           | Answer confused, contradictory  | Decrease top_k, improve embeddings      |
| Missing recent info      | Outdated answers                | Update ingestion pipeline               |
| Can't find specific docs | "I don't have information"      | Add hybrid search (keyword + semantic)  |

---

## Fine-tuning

### When to Fine-tune

✅ **Good reasons:**
- Consistent style/format needed (after prompts fail)
- Reduce prompt length (cost optimization at scale)
- Domain-specific behavior patterns
- Improve quality on specific task type

❌ **Bad reasons:**
- Add factual knowledge (use RAG instead)
- One-off customization (use prompts)
- Small dataset available (< 100 examples)
- Rapid iteration needed (fine-tuning is slow)

### Fine-tuning Options

| Method            | Data Needed        | Cost          | Time      | When to Use                 |
|:------------------|:-------------------|:--------------|:----------|:----------------------------|
| Few-shot prompt   | 3 - 10 examples    | Free          | Minutes   | Always try first            |
| OpenAI fine-tune  | 50 - 100+ examples | $10 - $100    | Hours     | Style/format consistency    |
| LoRA              | 100 - 1000+        | $50 - $500    | Hours     | Open source models, budget  |
| Full fine-tune    | 10K+ examples      | $1K - $10K+   | Days      | Maximum customization       |

### Fine-tuning Cost Estimation

```
Training cost = (tokens × epochs × price_per_token)

Example: OpenAI GPT-4o fine-tuning
- 1000 examples × 500 tokens each = 500K tokens
- 3 epochs = 1.5M training tokens
- ~$25 per 1M tokens = ~$37.50 training cost

Inference cost: Fine-tuned models often cost more per token
```

---

## LLM Infrastructure & Cost

### Token Economics

**What are tokens?**
- ~4 characters = 1 token (English)
- ~1.3 words = 1 token
- Code is more token-dense than prose

**Cost calculation:**
```
Cost = (input_tokens × input_price) + (output_tokens × output_price)

Example: Customer support bot
- Average query: 200 input tokens, 300 output tokens
- GPT-4o: ($2.50/1M × 200) + ($10/1M × 300) = $0.00035 per query
- 100K queries/month = $350/month
```

### Pricing Comparison (approximate, changes frequently)

| Model               | Input (per 1M)  | Output (per 1M)  | Context Window  |
|:--------------------|:----------------|:-----------------|:----------------|
| GPT-4o              | $2.50           | $10.00           | 128K            |
| GPT-4o-mini         | $0.15           | $0.60            | 128K            |
| Claude 3.5 Sonnet   | $3.00           | $15.00           | 200K            |
| Claude 3 Haiku      | $0.25           | $1.25            | 200K            |
| Gemini 1.5 Pro      | $1.25           | $5.00            | 2M              |
| Gemini 1.5 Flash    | $0.075          | $0.30            | 1M              |


### Self-hosting vs API

| Factor            | API                        | Self-hosted                       |
|:------------------|:---------------------------|:----------------------------------|
| Upfront cost      | None                       | GPU infrastructure                |
| Per-request cost  | Token-based pricing        | Fixed infrastructure cost         |
| Break-even        | Low-medium volume          | High volume (> 1M requests/month) |
| Ops burden        | None                       | Significant                       |
| Data privacy      | Data sent to provider      | Full control                      |
| Latency           | Network + inference        | Inference only                    |
| Model updates     | Automatic                  | Manual                            |

**Break-even analysis:**
```
API cost at 1M requests/month (GPT-4o-mini): ~$750
Self-hosted Llama 70B (A100 GPU): ~$2,000/month

Break-even: ~3M+ requests/month for self-hosting to make sense
(Plus engineering time, ops burden, etc.)
```

### Latency Optimization

| Technique        | Latency Reduction  | Complexity  | Trade-off                          |
|:-----------------|:-------------------|:------------|:-----------------------------------|
| Streaming        | Perceived 5 - 10x  | Low         | None (always do this)              |
| Caching          | 10 - 100x          | Medium      | Stale responses, cache management  |
| Smaller model    | 2 - 5x             | Low         | Quality reduction                  |
| Shorter prompts  | 1.5 - 2x           | Low         | Less context                       |
| Batching         | N/A (throughput)   | Medium      | Higher latency per request         |
| Edge deployment  | 2 - 3x             | High        | Cost, complexity                   |

---

## Production Considerations

### Reliability Patterns

**1. Fallback chains:**
```
Primary: GPT-4o
    ↓ (if rate limited or error)
Fallback 1: Claude 3.5 Sonnet
    ↓ (if also fails)
Fallback 2: GPT-4o-mini (degraded quality)
    ↓ (if all fail)
Fallback 3: Cached response or error message
```

**2. Rate limiting:**
- Implement client-side rate limiting before hitting provider limits
- Queue requests during traffic spikes
- Use multiple API keys / accounts for higher limits

**3. Timeout handling:**
- Set aggressive timeouts (30-60s max)
- Return partial responses if streaming
- Have graceful degradation path

### Monitoring & Observability

| Metric                 | Why It Matters          | Alert Threshold    |
|:-----------------------|:------------------------|:-------------------|
| Latency (p50, p95)     | User experience         | p95 > 5s           |
| Token usage            | Cost control            | > 2x baseline      |
| Error rate             | Reliability             | > 1%               |
| Rate limit hits        | Capacity planning       | > 10/hour          |
| Output quality score   | Catch model degradation | Custom threshold   |


### Security Considerations

| Risk              | Mitigation                                                      |
|:------------------|:----------------------------------------------------------------|
| Prompt injection  | Input validation, output filtering, separate data/instructions  |
| Data leakage      | Don't put secrets in prompts, audit logs                        |
| PII exposure      | Mask PII before sending, use data processing agreements         |
| Model abuse       | Rate limiting, content filtering, usage monitoring              |
| Vendor lock-in    | Abstract LLM calls, support multiple providers                  |

---

## Quick Reference

### Choosing an Approach

| I need to...                        | Use                           |
|:------------------------------------|:------------------------------|
| Add custom knowledge                | RAG                           |
| Change output format                | Prompt engineering            |
| Reduce costs at scale               | Smaller model or fine-tune    |
| Improve quality on specific task    | Fine-tune or better prompts   |
| Handle real-time data               | RAG with live updates         |
| Ensure factual accuracy             | RAG with citations            |
| Deploy in air-gapped environment    | Self-hosted open source       |


### Red Flags

| They Say                                   | You Should Ask                           |
|:-------------------------------------------|:-----------------------------------------|
| "We need to train our own LLM"             | Why not fine-tune or RAG?                |
| "We'll use GPT-4 for everything"           | Have you tested smaller models?          |
| "RAG will solve our hallucination problem" | How will you measure/verify accuracy?    |
| "Fine-tuning will add new knowledge"       | That's not how fine-tuning works...      |
| "We need real-time LLM responses"          | What's the actual latency requirement?   |
| "We'll cache all responses"                | How will you handle cache invalidation?  |

### Cost Optimization Checklist

- [ ] Start with smallest model that meets quality bar
- [ ] Use prompt caching where available
- [ ] Implement response caching for common queries
- [ ] Batch requests where possible
- [ ] Monitor and alert on token usage
- [ ] Consider fine-tuning to shorten prompts at scale
- [ ] Evaluate self-hosting at > 1M requests/month
