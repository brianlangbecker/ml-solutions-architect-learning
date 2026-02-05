# ML Architecture Patterns for Solutions Architects

## Pattern 1: Batch Prediction Pipeline

**Use when**: Predictions don't need to be real-time (hours/daily is acceptable)

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Data Lake  │────►│  Feature    │────►│   Batch     │────►│  Results    │
│  (S3/GCS)   │     │  Transform  │     │  Inference  │     │  (DB/Lake)  │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                           │                   │
                           ▼                   ▼
                    ┌─────────────┐     ┌─────────────┐
                    │  Feature    │     │   Model     │
                    │   Store     │     │  Registry   │
                    └─────────────┘     └─────────────┘
```

**Components**:
- Scheduler: Airflow, Step Functions, Cloud Scheduler
- Compute: Spark, SageMaker Batch Transform, Vertex Batch Prediction
- Storage: S3, GCS, Delta Lake

**Cost**: Low (pay only during execution)
**Latency**: Hours
**Complexity**: Low

---

## Pattern 2: Real-time Inference API

**Use when**: Sub-second predictions required for user-facing applications

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────►│    API      │────►│   Model     │────►│  Response   │
│  (App/Web)  │     │  Gateway    │     │  Endpoint   │     │             │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                           │                   │
                           ▼                   ▼
                    ┌─────────────┐     ┌─────────────┐
                    │   Cache     │     │ Monitoring  │
                    │  (Redis)    │     │ (Metrics)   │
                    └─────────────┘     └─────────────┘
```

**Components**:
- Model Serving: SageMaker Endpoints, Vertex Endpoints, TorchServe, Triton
- API Gateway: Kong, AWS API Gateway, Cloud Endpoints
- Cache: Redis, ElastiCache (for repeated predictions)
- Load Balancer: ALB, Cloud Load Balancer

**Cost**: High (always-on infrastructure)
**Latency**: Milliseconds to seconds
**Complexity**: Medium

---

## Pattern 3: Streaming ML Pipeline

**Use when**: Continuous data streams with near-real-time predictions

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Events    │────►│   Stream    │────►│  Feature    │────►│   Model     │
│ (Kafka/SQS) │     │  Processor  │     │  Enrichment │     │  Inference  │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                               │                   │
                                               ▼                   ▼
                                        ┌─────────────┐     ┌─────────────┐
                                        │  Feature    │     │   Output    │
                                        │   Store     │     │   Stream    │
                                        └─────────────┘     └─────────────┘
```

**Components**:
- Stream: Kafka, Kinesis, Pub/Sub
- Processing: Flink, Spark Streaming, Kinesis Data Analytics
- Feature Store: Feast, Tecton, SageMaker Feature Store

**Cost**: Medium-High (always-on streaming infrastructure)
**Latency**: Seconds
**Complexity**: High

---

## Pattern 4: RAG (Retrieval-Augmented Generation)

**Use when**: LLM needs access to private/current knowledge

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Query     │────►│  Embedding  │────►│   Vector    │────►│  Retrieved  │
│             │     │   Model     │     │    Search   │     │   Context   │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                                                   │
                                                                   ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Response   │◄────│     LLM     │◄────│   Prompt    │◄────│  Augmented  │
│             │     │             │     │  Assembly   │     │   Query     │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘

Document Ingestion (offline):
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Documents  │────►│   Chunker   │────►│  Embedding  │────►│   Vector    │
│             │     │             │     │   Model     │     │     DB      │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

**Components**:
- Vector DB: Pinecone, Weaviate, Qdrant, pgvector, Chroma
- Embedding: OpenAI, Cohere, Sentence Transformers
- LLM: GPT-4, Claude, Gemini, Llama

**Key Decisions**:
- Chunk size: 256-512 tokens typical
- Overlap: 10-20% for context continuity
- Top-k retrieval: 3-10 chunks typical
- Reranking: Improves quality, adds latency

**Cost**: Variable (depends on query volume and LLM choice)
**Latency**: 1-5 seconds typical
**Complexity**: Medium

---

## Pattern 5: Multi-Model Orchestration

**Use when**: Complex workflow requires multiple specialized models

```
                         ┌─────────────┐
                         │   Router/   │
                         │ Orchestrator│
                         └─────────────┘
                                │
            ┌───────────────────┼───────────────────┐
            ▼                   ▼                   ▼
     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
     │   Model A   │     │   Model B   │     │   Model C   │
     │ (Classification)  │  (NER)      │     │ (Sentiment) │
     └─────────────┘     └─────────────┘     └─────────────┘
            │                   │                   │
            └───────────────────┼───────────────────┘
                                ▼
                         ┌─────────────┐
                         │  Aggregator │
                         │             │
                         └─────────────┘
```

**Use cases**:
- Document processing (OCR → NER → Classification)
- Content moderation (Image + Text + Audio models)
- LLM with tool use (main LLM + specialized models)

**Components**:
- Orchestrator: Step Functions, Temporal, Airflow
- Service Mesh: Istio, Linkerd (for complex routing)

**Complexity**: High

---

## Pattern 6: Edge + Cloud Hybrid

**Use when**: Low latency required but edge resources limited

```
┌─────────────────────────────────────────────────────────────┐
│                         EDGE                                 │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐   │
│  │   Sensor/   │────►│   Light     │────►│  Decision/  │   │
│  │   Camera    │     │   Model     │     │   Action    │   │
│  └─────────────┘     └─────────────┘     └─────────────┘   │
│                             │                               │
└─────────────────────────────│───────────────────────────────┘
                              │ (async/batch)
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                         CLOUD                                │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐   │
│  │   Heavy     │     │   Model     │     │   Retrain   │   │
│  │   Model     │     │   Update    │     │   Pipeline  │   │
│  └─────────────┘     └─────────────┘     └─────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Edge options**:
- NVIDIA Jetson, AWS Panorama, Google Coral
- TensorFlow Lite, ONNX Runtime, Core ML

**Key decisions**:
- What runs on edge vs cloud?
- How to update edge models?
- How to handle edge failures?

---

## Pattern 7: A/B Testing / Shadow Mode

**Use when**: Safely rolling out new models

```
                         ┌─────────────┐
                         │   Traffic   │
                         │   Router    │
                         └─────────────┘
                                │
                    ┌───────────┴───────────┐
                    │                       │
              (90% traffic)           (10% traffic)
                    ▼                       ▼
             ┌─────────────┐         ┌─────────────┐
             │  Model v1   │         │  Model v2   │
             │ (Champion)  │         │(Challenger) │
             └─────────────┘         └─────────────┘
                    │                       │
                    └───────────┬───────────┘
                                ▼
                         ┌─────────────┐
                         │  Metrics    │
                         │  Collector  │
                         └─────────────┘

Shadow Mode (both models, only v1 serves):
                         ┌─────────────┐
                         │   Request   │
                         │             │
                         └─────────────┘
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
             ┌─────────────┐         ┌─────────────┐
             │  Model v1   │         │  Model v2   │
             │  (serves)   │         │  (shadow)   │
             └─────────────┘         └─────────────┘
                    │                       │
             [Response to user]      [Log only]
```

**Components**:
- Traffic routing: Feature flags, Istio, API Gateway
- Metrics: Statistical significance testing
- Rollback: Automated based on error rates

---

## Anti-Patterns to Avoid

### ❌ Monolithic ML Service
- Single service with all models
- Hard to scale, update, debug independently

### ❌ No Feature Store
- Features computed differently in training vs serving
- Training-serving skew causes silent failures

### ❌ Synchronous Everything
- Blocking on ML predictions in critical path
- Use async/queues for non-blocking operations

### ❌ No Fallback Strategy
- Model fails → user gets error
- Always have degraded experience path (cached response, simpler model, default)

### ❌ Missing Observability
- Can't debug production issues
- Log inputs, outputs, latency, errors for every prediction
