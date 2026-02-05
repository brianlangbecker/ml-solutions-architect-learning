# ML for Solutions Architects - Curriculum

## Learning Path Overview

This curriculum is designed for solutions architects who need to:
- Advise on ML solution design without being data scientists
- Evaluate vendor offerings and make build-vs-buy decisions
- Understand infrastructure and cost implications
- Identify risks and operational requirements

---

## Knowledge Base Files

The following reference materials support this curriculum:

| File                          | Modules  | Description                                           |
|:------------------------------|:---------|:------------------------------------------------------|
| `ML_Fundamentals_Pure.md`     | 1, 2     | Core ML concepts, algorithms, metrics, features       |
| `model-selection-guide.md`    | 2, 3     | Decision flowcharts for choosing algorithms           |
| `llm-genai-guide.md`          | 4        | LLMs, RAG, fine-tuning, cost optimization, production |
| `cloud-ml-comparison.md`      | 5        | AWS vs GCP vs Azure platform comparison               |
| `ml-architecture-patterns.md` | 4, 5     | Production deployment patterns including RAG          |

---

## Module 1: ML Fundamentals for Architects (Week 1-2)

### What This Module Covers

This module builds your foundational understanding of machine learning - not to make you a data scientist, but to make you a credible partner in ML conversations.

**The ML Landscape** teaches you to recognize the three types of learning (supervised, unsupervised, reinforcement) and when each applies. Most business problems are supervised learning: you have historical data with known outcomes and want to predict outcomes for new data. Understanding this helps you frame requirements correctly.

**Data Architecture for ML** is often overlooked but critical. ML is only as good as its data. You'll learn why data quality, labeling, and versioning matter, and what infrastructure (like feature stores) teams might need. This helps you ask the right questions about data readiness.

**Build vs Buy Framework** is where SAs add immediate value. Before any custom ML work, teams should evaluate pre-trained APIs and fine-tuning options. You'll learn to calculate total cost of ownership and push back on unnecessary complexity.

> **📖 Knowledge Base:** `ML_Fundamentals_Pure.md`
> - Read: Types of Learning, The ML Workflow, Train/Validation/Test Split
> - Reference: Key Terms Glossary

### 1.1 The ML Landscape
- [ ] Supervised vs unsupervised vs reinforcement learning (when to use each)
- [ ] Classification vs regression vs clustering (problem framing)
- [ ] Training vs inference (cost and infrastructure differences)
- [ ] The ML lifecycle: data → training → deployment → monitoring

### 1.2 Data Architecture for ML
- [ ] Data quality requirements (garbage in, garbage out)
- [ ] Feature stores: what they are, when you need one
- [ ] Data labeling: costs, vendors, quality control
- [ ] Data versioning and lineage

### 1.3 Build vs Buy Framework
- [ ] When to use pre-trained APIs (Vision, NLP, Speech)
- [ ] When to fine-tune existing models
- [ ] When to train from scratch
- [ ] Total cost of ownership calculations

> **📖 Knowledge Base:** `model-selection-guide.md`
> - Read: Build vs Buy Decision Framework, Cost Estimation Quick Guide

---

## Module 2: Traditional ML (Week 3-4)

### What This Module Covers

Traditional ML algorithms are the workhorses of production systems. Despite the hype around deep learning, most business problems are solved with these "classical" approaches - they're faster, cheaper, more interpretable, and often more accurate on structured data.

**Classical Algorithms** covers the algorithms you'll encounter most: linear/logistic regression (simple, interpretable baselines), decision trees and random forests (handle complex patterns, easy to explain), and gradient boosting (XGBoost, LightGBM - the go-to for tabular data). You don't need to implement these, but you should know when each is appropriate.

**Evaluation Metrics** are how you measure success. Accuracy is often misleading; precision and recall tell you what really matters. Choosing the right metric depends on the business cost of errors (false positives vs false negatives). This section helps you ask "how will we measure success?" intelligently.

**When NOT to Use Deep Learning** is crucial. Deep learning is powerful but overkill for most problems. For tabular data, XGBoost wins. For small datasets, deep learning overfits. For regulated industries, you need interpretability. Knowing when to push back on deep learning proposals saves time and money.

**Infrastructure for Traditional ML** covers practical deployment concerns. Traditional ML usually runs on CPUs (no expensive GPUs needed), can be deployed in many formats (ONNX for portability), and has well-established patterns for batch and real-time serving.

> **📖 Knowledge Base:** `ML_Fundamentals_Pure.md`
> - Read: Fundamental Algorithms (all), Evaluation Metrics, Feature Engineering
> - Reference: Quick Algorithm Selector, One-Sentence Summaries
>
> **📖 Knowledge Base:** `model-selection-guide.md`
> - Read: Tabular Data table, Red Flags / Anti-patterns

### 2.1 Classical Algorithms - SA Perspective
- [ ] Linear/logistic regression: when simple is better
- [ ] Decision trees/Random forests: interpretability vs performance
- [ ] Gradient boosting (XGBoost, LightGBM): the workhorse of tabular data
- [ ] SVM and kNN: niche use cases
- [ ] Clustering (K-means, DBSCAN): customer segmentation, anomaly detection

### 2.2 Evaluation Metrics for SAs
- [ ] Classification: accuracy, precision, recall, F1, AUC-ROC
- [ ] Regression: RMSE, MAE, R²
- [ ] Choosing metrics based on business cost of errors
- [ ] Confusion matrix interpretation

### 2.3 When NOT to Use Deep Learning
- [ ] Tabular data: why XGBoost often beats neural networks
- [ ] Small datasets: overfitting risks
- [ ] Interpretability requirements: regulated industries
- [ ] Latency constraints: inference speed trade-offs

### 2.4 Infrastructure for Traditional ML
- [ ] CPU vs GPU requirements (spoiler: often CPU is fine)
- [ ] Batch vs real-time inference patterns
- [ ] Model serialization formats (pickle, ONNX, PMML)

---

## Module 3: Deep Learning & Neural Networks (Week 5-6)

### What This Module Covers

Deep learning shines for unstructured data: images, audio, video, and text. When you need to recognize objects in photos, transcribe speech, or understand natural language, neural networks are the right tool.

**Neural Network Fundamentals** demystifies what neural networks actually do. They're not magic - they're stacked layers of simple mathematical functions that learn hierarchical patterns. Images: edges → shapes → objects. Text: characters → words → meaning. Understanding this helps you evaluate complexity claims.

**Computer Vision** covers image and video analysis. For most use cases, start with cloud APIs (Rekognition, Vision AI). They handle common tasks well. Fine-tune pre-trained models (ResNet, YOLO) when you need domain-specific accuracy. Custom architectures are rarely necessary.

**Natural Language Processing** before LLMs: text classification, named entity recognition, sentiment analysis. Many of these tasks are now better handled by LLMs, but understanding the traditional approaches helps you choose. Sometimes a fine-tuned BERT is cheaper and faster than an LLM API.

The key insight: deep learning requires GPUs for training (expensive), larger datasets (often 10K+ examples), and more expertise. Use it when the problem requires it (images, audio, video), not as a default.

> **📖 Knowledge Base:** `model-selection-guide.md`
> - Read: Computer Vision table, Natural Language Processing table

### 3.1 Neural Network Fundamentals for SAs
- [ ] What neural networks actually do (pattern recognition at scale)
- [ ] Why depth matters (hierarchical feature learning)
- [ ] GPUs: why they're needed, cost implications
- [ ] Training time estimates and cost modeling

### 3.2 Computer Vision
- [ ] Image classification, object detection, segmentation (use cases)
- [ ] Pre-trained models: ResNet, YOLO, EfficientNet (when to use which)
- [ ] Edge deployment considerations
- [ ] Cloud vision APIs: AWS Rekognition, GCP Vision, Azure CV

### 3.3 Natural Language Processing
- [ ] Text classification, NER, sentiment (traditional NLP)
- [ ] Embeddings and vector search (semantic similarity)
- [ ] Cloud NLP APIs comparison
- [ ] When to use LLMs vs traditional NLP

---

## Module 4: Large Language Models & GenAI (Week 7-9)

### What This Module Covers

LLMs have transformed what's possible but also introduced new complexity, costs, and failure modes. This module gives you the depth to advise on LLM projects responsibly.

**LLM Architecture Decisions** covers the landscape: GPT-4 vs Claude vs Gemini vs open source (Llama, Mistral). Model size affects quality, cost, and latency. Open source enables self-hosting (data privacy, cost control at scale) but requires GPU infrastructure and expertise. The API vs self-hosting decision has clear crossover points based on volume.

**RAG (Retrieval-Augmented Generation)** is how you make LLMs useful for enterprise data. LLMs don't know your company's products, policies, or customers. RAG retrieves relevant documents and includes them in the prompt, grounding responses in facts. You'll learn about vector databases, chunking strategies, and hybrid search.

**Fine-tuning vs Prompting** is the critical decision tree. Always start with prompt engineering (free, fast, flexible). Add RAG if you need custom knowledge. Fine-tune only if you need different behavior/style that prompts can't achieve. Training your own LLM is almost never the right answer.

**LLM Infrastructure** covers production realities: token-based pricing (cost scales linearly with usage), latency optimization (streaming, caching), reliability patterns (fallbacks, rate limiting), and capacity planning. These operational concerns often surprise teams used to traditional software.

> **📖 Knowledge Base:** `llm-genai-guide.md`
> - Read: Full document - covers all Module 4 topics
>
> **📖 Knowledge Base:** `ml-architecture-patterns.md`
> - Read: Pattern 4: RAG (Retrieval-Augmented Generation)

### 4.1 LLM Architecture Decisions
- [ ] Model size vs capability trade-offs
- [ ] Open source (Llama, Mistral) vs proprietary (GPT, Claude)
- [ ] Self-hosting vs API: cost crossover points
- [ ] Context window implications for architecture

### 4.2 RAG (Retrieval-Augmented Generation)
- [ ] Why RAG exists (hallucination mitigation, knowledge updates)
- [ ] Vector database selection (Pinecone, Weaviate, pgvector, etc.)
- [ ] Chunking strategies and their trade-offs
- [ ] Hybrid search: dense + sparse retrieval

### 4.3 Fine-tuning vs Prompting
- [ ] When prompt engineering is sufficient
- [ ] When to fine-tune (cost, data requirements, maintenance)
- [ ] LoRA and parameter-efficient fine-tuning
- [ ] Evaluation and testing strategies

### 4.4 LLM Infrastructure
- [ ] Token economics and cost modeling
- [ ] Latency optimization (streaming, caching, batching)
- [ ] Rate limiting and capacity planning
- [ ] Multi-model architectures (routing, fallbacks)

---

## Module 5: MLOps & Production (Week 10-11)

### What This Module Covers

MLOps is where ML meets reality. A model that works in a Jupyter notebook is 10% of the work; getting it to production and keeping it working is the other 90%. This module covers the patterns and pitfalls of production ML.

**Model Deployment Patterns** covers the three main approaches: batch (cheapest, run predictions overnight), real-time (API endpoint, sub-second latency), and streaming (continuous data processing). Choosing wrong can cost 10x more than necessary. You'll also learn about serving infrastructure (TensorFlow Serving, Triton) and when serverless works (spoiler: rarely for ML).

**Monitoring & Observability** is non-negotiable. Models degrade silently - they keep returning predictions, just increasingly wrong ones. Data drift (input distribution changes), model drift (accuracy degrades), and training-serving skew (prod differs from training) all require detection and response. You need to monitor inputs, outputs, latency, and business metrics.

**ML Platforms Comparison** provides deep dives into SageMaker, Vertex AI, Azure ML, and Databricks. Each has strengths: SageMaker is most mature, Vertex AI is simplest, Azure ML integrates with Microsoft ecosystem, Databricks unifies data and ML. You'll learn to match platforms to organizational context.

The key insight: production ML is software engineering plus statistical monitoring. Teams that treat models as "deploy and forget" fail.

> **📖 Knowledge Base:** `ml-architecture-patterns.md`
> - Read: All patterns (Batch, Real-time, Streaming, A/B Testing)
> - Read: Anti-Patterns to Avoid
>
> **📖 Knowledge Base:** `cloud-ml-comparison.md`
> - Read: Full document for platform comparisons

### 5.1 Model Deployment Patterns
- [ ] Batch inference vs real-time vs streaming
- [ ] Model serving: TensorFlow Serving, TorchServe, Triton
- [ ] Containerization and Kubernetes for ML
- [ ] Serverless ML: Lambda, Cloud Functions limitations

### 5.2 Monitoring & Observability
- [ ] Model drift detection
- [ ] Data drift vs concept drift
- [ ] Performance metrics vs business metrics
- [ ] A/B testing for models

### 5.3 ML Platforms Comparison
- [ ] AWS SageMaker deep dive
- [ ] GCP Vertex AI deep dive
- [ ] Azure ML deep dive
- [ ] Databricks, Snowflake ML features
- [ ] Open source: MLflow, Kubeflow, Metaflow

---

## Module 6: Specialized Topics (Week 12+)

### What This Module Covers

This module addresses domain-specific concerns that vary by industry and use case. Not every organization needs all of these topics, but understanding them helps you advise appropriately when they arise.

**ML Security & Compliance** covers the unique attack vectors and risks in ML systems. Adversarial attacks can fool models with imperceptible input changes. Prompt injection can hijack LLM behavior. Data poisoning can corrupt training. Beyond attacks, there's governance: model cards, audit trails, bias detection, and responsible AI frameworks. Regulated industries increasingly require explainability - being able to show why a model made a specific decision.

**Edge & Embedded ML** is relevant when models need to run on devices with constrained compute, memory, or connectivity. Model compression techniques (quantization, pruning, knowledge distillation) shrink models 10-100x while maintaining most accuracy. Edge platforms like TensorFlow Lite and ONNX Runtime enable deployment on mobile, IoT, and embedded devices. The trade-offs are model size vs accuracy vs latency.

**Industry-Specific Considerations** vary widely. Healthcare has FDA regulations for ML as medical devices and HIPAA for data privacy. Finance requires model explainability for lending decisions and has strict audit requirements. Retail focuses on recommendation systems and personalization at scale. Manufacturing uses predictive maintenance and quality control. Understanding your industry's specific constraints shapes which ML approaches are viable.

### 6.1 ML Security & Compliance
- [ ] Model vulnerabilities (adversarial attacks, prompt injection)
- [ ] Data privacy in ML (differential privacy, federated learning)
- [ ] Model governance and audit trails
- [ ] Responsible AI frameworks

### 6.2 Edge & Embedded ML
- [ ] Model compression techniques (quantization, pruning, distillation)
- [ ] Edge deployment platforms (TensorFlow Lite, ONNX Runtime)
- [ ] IoT ML architecture patterns

### 6.3 Industry-Specific Considerations
- [ ] Healthcare: HIPAA, FDA regulations for ML
- [ ] Finance: model explainability requirements
- [ ] Retail: recommendation systems architecture
- [ ] Manufacturing: predictive maintenance patterns

---

## Knowledge Base Contents (in knowledge-base/)

| File                          | What It Covers                                                    |
|:------------------------------|:------------------------------------------------------------------|
| `ML_Fundamentals_Pure.md`     | Core ML concepts, algorithms, metrics, feature engineering        |
| `model-selection-guide.md`    | Decision flowchart, selection matrices, build vs buy, costs       |
| `llm-genai-guide.md`          | LLM comparison, RAG architecture, fine-tuning, token economics    |
| `cloud-ml-comparison.md`      | AWS vs GCP vs Azure vs Databricks, pricing, decision framework    |
| `ml-architecture-patterns.md` | 7 deployment patterns (batch, real-time, RAG, etc.), anti-patterns|

---

## Recommended External Resources

### Books
- "Designing Machine Learning Systems" by Chip Huyen
- "Machine Learning Engineering" by Andriy Burkov
- "Building Machine Learning Powered Applications" by Emmanuel Ameisen

### Courses
- Google Cloud: Machine Learning on Google Cloud (Coursera)
- AWS: Machine Learning Learning Path
- fast.ai: Practical Deep Learning (free)

### Blogs/Newsletters
- The Batch (deeplearning.ai)
- Chip Huyen's blog
- Eugene Yan's blog
- Google AI Blog, OpenAI Blog, Anthropic Research
