# ML for Solutions Architects - Crash Course

**Duration:** 5 days (1-2 hours per day)
**Goal:** Enough knowledge to advise on ML solutions, ask the right questions, and avoid common pitfalls

---

## Course Overview

| Day | Topic                        | What You'll Learn                                           |
|:----|:-----------------------------|:------------------------------------------------------------|
| 1   | ML Fundamentals              | How ML works, types of learning, training vs inference      |
| 2   | Model Selection & Algorithms | When to use which algorithm, metrics that matter            |
| 3   | LLMs & GenAI                 | RAG vs fine-tuning, token costs, production considerations  |
| 4   | Cloud ML Platforms           | AWS vs GCP vs Azure, build vs buy decisions                 |
| 5   | Production & MLOps           | What breaks in production, monitoring, architecture patterns|

---

## Day 1: ML Fundamentals & Problem Framing

### What This Topic Covers

**Machine Learning fundamentals** are the foundation for every ML conversation you'll have. This isn't about learning to code ML - it's about understanding the landscape well enough to:

- **Translate business problems into ML terms** - When a stakeholder says "predict customer churn," you'll know this is supervised learning, classification, and requires historical labeled data.

- **Understand the ML lifecycle** - ML isn't just "train a model." It's a pipeline: data collection → cleaning → feature engineering → training → evaluation → deployment → monitoring. Each stage has cost, time, and risk implications.

- **Distinguish training from inference** - This is critical for cost estimation. Training is a one-time expense (build the model). Inference is ongoing (use the model). Many teams underestimate inference costs at scale.

**Why SAs need this:** You'll be asked to scope projects, estimate costs, and identify risks. Without understanding fundamentals, you can't push back on unrealistic timelines or spot when teams are overcomplicating solutions.

> **📖 Required Reading:** `knowledge-base/ML_Fundamentals_Pure.md`
> Focus on: Types of Learning, The ML Workflow, Train/Validation/Test Split

### Learning Objectives
- [ ] Understand the 3 types of ML and when each applies
- [ ] Know the difference between training and inference (and why it matters for cost)
- [ ] Frame business problems as ML problems

### SA-Specific Focus

The fundamentals file covers the technical details. As an SA, focus on:

**Training vs Inference (Cost Perspective):**
| Aspect           | Training                        | Inference                              |
|:-----------------|:--------------------------------|:---------------------------------------|
| When             | Once (or periodically)          | Every prediction                       |
| Cost driver      | GPU hours, data size            | Request volume, latency requirements   |
| Typical cost     | $10 - $100K (one-time)          | $0.001 - $1 per request (ongoing)      |
| Who pays         | Development budget              | Operational budget                     |

**Key SA Insight:** Training is a one-time cost you can plan for. Inference scales with usage and can surprise you.

### Questions to Ask Claude
1. "What type of ML problem is [describe business problem]?"
2. "What data would I need to solve [problem] with ML?"
3. "Explain the ML workflow for a non-technical stakeholder"
4. "What's the difference between parameters and hyperparameters?"

### Checklist
- [ ] Read ML_Fundamentals_Pure.md sections: Types of Learning, ML Workflow
- [ ] Can explain supervised vs unsupervised to a stakeholder
- [ ] Understand why "garbage in, garbage out" is the #1 ML risk
- [ ] Know that most ML projects fail due to data issues, not algorithms

---

## Day 2: Model Selection & Algorithms

### What This Topic Covers

**Model selection** is where SAs add the most value. Data scientists often default to complex solutions; your job is to ask "do we need that complexity?"

- **Algorithms aren't magic** - Linear regression fits a line. Decision trees make if-then rules. Random forests vote across many trees. Neural networks stack layers of simple functions. Understanding this demystifies ML and lets you ask better questions.

- **Simple often beats complex** - For tabular data (spreadsheets, databases), XGBoost beats neural networks 90% of the time. It's faster, cheaper, and more interpretable. When someone proposes deep learning for structured data, that's a red flag.

- **Evaluation metrics determine success** - Accuracy can be misleading (99% accuracy on fraud detection is useless if 99% of transactions are legitimate). Precision, recall, and F1 tell you what really matters. The right metric depends on business cost of errors.

- **Build vs buy is the real decision** - Most problems are solved by cloud APIs (Rekognition, Vision AI, etc.). Custom models only make sense for domain-specific needs or massive scale.

**Why SAs need this:** You'll review ML proposals and need to spot over-engineering. When a team says "we need a custom deep learning model," you should know when to ask "have you tried XGBoost?" or "have you benchmarked against the cloud API?"

> **📖 Required Reading:** `knowledge-base/ML_Fundamentals_Pure.md`
> Focus on: Fundamental Algorithms, Quick Algorithm Selector, Evaluation Metrics
>
> **📖 Reference:** `knowledge-base/model-selection-guide.md`

### Learning Objectives
- [ ] Know when to use simple models vs deep learning
- [ ] Understand core algorithms at a conceptual level
- [ ] Recognize when ML is overkill

### SA-Specific Focus

The fundamentals file explains HOW algorithms work. As an SA, focus on WHEN to use them:

**Algorithm Selection Shortcut:**
| Data Type        | First Choice       | Why                                    |
|:-----------------|:-------------------|:---------------------------------------|
| Tabular          | XGBoost/LightGBM   | Fast, accurate, handles mixed features |
| Images           | Cloud API first    | Pre-trained, no ML team needed         |
| Text             | Cloud API or LLM   | Domain expertise built-in              |
| Time series      | Prophet or XGBoost | Handles seasonality, easy to tune      |

**Key SA Insight:** If someone says "we need a neural network for our customer churn model" (tabular data), push back. XGBoost almost always wins on tabular data.

**Build vs Buy Quick Guide:**
| Scenario                             | Recommendation                |
|:-------------------------------------|:------------------------------|
| Standard problem, < 10K requests/day | Cloud API                     |
| Need domain-specific accuracy        | Fine-tune pre-trained model   |
| Massive scale OR strict privacy      | Build custom                  |

### Questions to Ask Claude
1. "Explain Random Forest like I understand distributed systems but not ML"
2. "When would XGBoost beat a neural network?"
3. "What's the difference between precision and recall, with a business example?"
4. "What does AUC-ROC tell me that accuracy doesn't?"

### Checklist
- [ ] Read ML_Fundamentals_Pure.md sections: Algorithms, Metrics, Quick Algorithm Selector
- [ ] Can recommend XGBoost for tabular data confidently
- [ ] Know that 90% of business problems don't need deep learning
- [ ] Understand precision vs recall trade-off

---

## Day 3: LLMs & GenAI Essentials

### What This Topic Covers

**Large Language Models (LLMs)** like GPT-4 and Claude have changed what's possible, but they're also the area where teams make the most expensive mistakes.

- **LLMs are not databases** - They don't "know" your company's data. They hallucinate confidently. If someone says "let's use ChatGPT to answer questions about our products," they need RAG (Retrieval-Augmented Generation) to ground responses in actual documents.

- **RAG vs Fine-tuning is the key decision** - RAG adds your documents to the LLM's context at query time. Fine-tuning changes the model's behavior by training on examples. Most teams need RAG, not fine-tuning. Fine-tuning is for style/behavior changes, not adding knowledge.

- **Token economics drive costs** - LLMs charge per token (~4 characters). A chatbot doing 100K queries/month at 500 tokens each = 50M tokens = $500-5,000/month depending on model. These costs scale linearly and can surprise teams used to fixed infrastructure costs.

- **Prompt engineering comes first** - Before building complex RAG systems or fine-tuning, try better prompts. 80% of "the AI doesn't work" problems are solved by clearer instructions, examples, or constraints in the prompt.

**Why SAs need this:** Every team wants to "add AI" to their product. You need to help them choose the right approach (prompt engineering → RAG → fine-tuning → custom), estimate realistic costs, and avoid the trap of over-engineering.

> **📖 Required Reading:** `knowledge-base/llm-genai-guide.md`
> Focus on: LLM Decision Framework, RAG section, Token Economics

### Learning Objectives
- [ ] Understand what LLMs can and can't do
- [ ] Know when to use RAG vs fine-tuning vs prompting
- [ ] Estimate costs for LLM-based solutions

### LLM Decision Tree

```
Need LLM capabilities?
      ↓
Start with prompt engineering (free to try)
      ↓
Not working well? → Add RAG (your docs + LLM)
      ↓
Still not working? → Fine-tune (expensive, complex)
      ↓
Never → Train your own LLM (unless you're Google/OpenAI)
```

**RAG vs Fine-tuning:**

| Aspect            | RAG                              | Fine-tuning                          |
|:------------------|:---------------------------------|:-------------------------------------|
| Use when          | Need current/private knowledge   | Need different behavior/style        |
| Data needed       | Documents (unstructured OK)      | Thousands of examples (structured)   |
| Cost              | Vector DB + per-query            | $50 - $500 training + per-query      |
| Update knowledge  | Add new docs (easy)              | Retrain (expensive)                  |


**Cost Estimation:**

| Model              | Input Cost        | Output Cost       | Example: 1M queries/month  |
|:-------------------|:------------------|:------------------|:---------------------------|
| GPT-4o             | $2.50 / 1M tokens | $10 / 1M tokens   | ~$5,000 - $15,000          |
| Claude Sonnet      | $3 / 1M tokens    | $15 / 1M tokens   | ~$6,000 - $18,000          |
| GPT-4o-mini        | $0.15 / 1M tokens | $0.60 / 1M tokens | ~$300 - $900               |
| Self-hosted Llama  | GPU cost only     | GPU cost only     | ~$2,000 - $5,000           |

### Questions to Ask Claude
1. "When should I use RAG vs fine-tuning for [use case]?"
2. "What's the architecture for a production RAG system?"
3. "How do I estimate token usage for my application?"

### Checklist
- [ ] Read llm-genai-guide.md sections: Decision Framework, RAG, Token Economics
- [ ] Can explain RAG to a non-technical stakeholder
- [ ] Know that prompt engineering should always come first
- [ ] Understand token-based pricing

---

## Day 4: Cloud ML Platforms

### What This Topic Covers

**Cloud ML platforms** (SageMaker, Vertex AI, Azure ML) provide managed infrastructure for training and deploying models. The good news: they're all capable. The real question is which fits your existing stack.

- **Data gravity wins** - The most important factor is where your data already lives. Moving petabytes of training data between clouds is expensive and slow. If you're on AWS with data in S3, SageMaker is the natural choice. BigQuery data? Vertex AI. Azure Blob? Azure ML.

- **Capabilities are converging** - All major clouds offer managed training, model registry, pipelines, and monitoring. The differences are in UX, pricing models, and ecosystem integrations. Don't over-optimize platform choice; focus on execution.

- **Pre-built APIs vs custom models** - Before building anything custom, check if cloud APIs (Rekognition, Vision AI, Cognitive Services) solve your problem. They're cheaper to start, require no ML expertise, and handle scaling automatically.

- **Lock-in is real but manageable** - Use standard formats (ONNX for models, MLflow for tracking) to maintain portability. The bigger lock-in risk is usually data, not ML tooling.

**Why SAs need this:** You'll be asked to recommend platforms and estimate costs. The answer is usually "use what you already have" unless there's a compelling reason to switch. Your job is to avoid both over-engineering and unnecessary migration costs.

> **📖 Required Reading:** `knowledge-base/cloud-ml-comparison.md`
> Focus on: Platform Quick Compare, Decision Framework, Questions to Ask Vendors

### Learning Objectives
- [ ] Compare AWS, GCP, Azure ML offerings
- [ ] Know which platform fits which situation
- [ ] Understand vendor lock-in risks

### Platform Quick Compare

| If You...                       | Choose                   |
|:--------------------------------|:-------------------------|
| Are already on AWS              | SageMaker                |
| Have data in BigQuery           | Vertex AI                |
| Are a Microsoft shop            | Azure ML                 |
| Want unified data + ML          | Databricks               |
| Want open source flexibility    | MLflow + cloud compute   |


**Key Services to Know:**

| Capability         | AWS                       | GCP                  | Azure              |
|:-------------------|:--------------------------|:---------------------|:-------------------|
| ML Platform        | SageMaker                 | Vertex AI            | Azure ML           |
| Pre-built AI APIs  | Rekognition, Comprehend   | Vision AI, NLP       | Cognitive Services |
| LLM Access         | Bedrock                   | Vertex AI + Gemini   | Azure OpenAI       |
| Vector Search      | OpenSearch                | Vertex AI Search     | AI Search          |

### Questions to Ask Claude
1. "Compare SageMaker vs Vertex AI for [specific use case]"
2. "What's the lock-in risk with [platform]?"
3. "How do I estimate costs for training on [platform]?"

### Checklist
- [ ] Read cloud-ml-comparison.md
- [ ] Can recommend a platform based on existing stack
- [ ] Know that all major clouds have similar capabilities
- [ ] Understand that data gravity matters (where's your data?)

---

## Day 5: Production & MLOps Essentials

### What This Topic Covers

**MLOps** is where ML projects succeed or fail. A model that works in a notebook is 10% of the work. Getting it to production, keeping it running, and maintaining quality over time is the other 90%.

- **Models degrade silently** - Unlike traditional software that crashes when broken, ML models fail gracefully. They keep returning predictions, just increasingly wrong ones. This is called "model drift" and it happens to every model over time as real-world data changes.

- **Batch vs real-time is a 10x cost decision** - Real-time inference (API endpoint always running) costs 10x more than batch (run predictions overnight, store results). Many teams default to real-time when batch would work fine. Always ask: "Do we really need sub-second predictions?"

- **Monitoring is non-negotiable** - You need to track: input data distributions, prediction distributions, latency, error rates, and business metrics. If you can't measure model quality, you can't know when to retrain.

- **Fallbacks save you** - What happens when the model fails, times out, or returns garbage? You need a degraded experience path: cached predictions, simpler rules-based fallback, or graceful error messages. Never let a model failure crash the user experience.

**Why SAs need this:** You'll review architecture proposals and need to ensure teams have thought beyond "deploy the model." Your questions should be: What's the monitoring plan? What triggers retraining? What's the fallback? What's the cost at 10x scale?

> **📖 Required Reading:** `knowledge-base/ml-architecture-patterns.md`
> Focus on: Patterns 1-3 (Batch, Real-time, Streaming), Anti-Patterns to Avoid

### Learning Objectives
- [ ] Know what can go wrong in production ML
- [ ] Understand model monitoring basics
- [ ] Ask the right questions about ML system reliability

### What Can Go Wrong

| Problem                 | What It Means                    | How to Detect                |
|:------------------------|:---------------------------------|:-----------------------------|
| Data drift              | Input data changes over time     | Monitor input distributions  |
| Model drift             | Model accuracy degrades          | Track prediction metrics     |
| Training-serving skew   | Training and prod data differ    | Compare feature statistics   |
| Feedback loops          | Model influences its own inputs  | Domain expertise             |

### Production Checklist for SAs

**Before deploying any ML system, ensure:**
- [ ] Batch vs real-time decision is justified
- [ ] Fallback behavior defined (what happens when model fails?)
- [ ] Monitoring in place (not just uptime - model performance)
- [ ] Retraining strategy defined (how often? triggered by what?)
- [ ] Cost projections at 10x scale

### Architecture Patterns to Know

**1. Batch Prediction** (most common, cheapest)
- Run predictions overnight, store results
- Good for: recommendations, risk scores, forecasts

**2. Real-time API** (when latency matters)
- Model behind an API endpoint
- Good for: fraud detection, search ranking, chatbots

**3. Streaming** (continuous data)
- Process events as they arrive
- Good for: IoT, real-time anomaly detection

### Questions to Ask Claude
1. "What monitoring should I have for a production ML system?"
2. "What's the difference between batch and real-time inference architectures?"
3. "How do I design a fallback for when the model fails?"

### Checklist
- [ ] Know that models degrade over time (it's not "deploy and forget")
- [ ] Can ask about monitoring, retraining, and fallbacks
- [ ] Understand batch vs real-time trade-offs

---

## Quick Reference Card

### Questions Every SA Should Ask About ML Projects

**Problem Framing:**
- What business metric will this improve?
- Do we have labeled data? How much?
- What's the cost of a wrong prediction?

**Build vs Buy:**
- Have we tried cloud APIs first?
- What's the total cost of ownership for custom?
- Do we have the team to maintain this?

**Production:**
- What's the latency requirement?
- What happens when the model is wrong?
- How will we know if the model degrades?

**LLMs Specifically:**
- Have we tried prompt engineering first?
- What's the token volume estimate?
- Do we need RAG for private/current data?

### Red Flags

| They Say                     | You Should Worry                       |
|:-----------------------------|:---------------------------------------|
| "We need deep learning"      | For tabular data? Probably not.        |
| "Let's train our own LLM"    | Fine-tuning is almost always enough.   |
| "We'll get the data later"   | Data is 80% of ML work.                |
| "It works in the notebook"   | Production is completely different.    |
| "We don't need monitoring"   | Models always degrade.                 |
| "Real-time everything"       | Batch is 10x cheaper.                  |

---

## After the Crash Course

You now know enough to:
- Have informed conversations about ML projects
- Ask the right questions
- Spot over-engineering and common mistakes
- Make build vs buy recommendations

**To go deeper:** Return to the full `CURRICULUM.md` for specific topics as needed.
