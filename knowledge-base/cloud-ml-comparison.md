# Cloud ML Platform Comparison

## Executive Summary

| Aspect            | AWS SageMaker              | GCP Vertex AI               | Azure ML                    | Databricks              |
|:------------------|:---------------------------|:----------------------------|:----------------------------|:------------------------|
| **Best for**      | AWS-native, enterprise     | Data-centric teams, AutoML  | Microsoft ecosystem         | Unified data + ML       |
| **Strength**      | Mature, full-featured      | Ease of use, Gemini         | Azure integration           | Lakehouse architecture  |
| **Weakness**      | Complexity, cost           | Smaller ecosystem           | Learning curve              | Cost at scale           |
| **Pricing model** | Pay-per-use, complex       | Pay-per-use, simpler        | Pay-per-use                 | DBUs + compute          |

---

## Detailed Comparison

### 1. Training Infrastructure

| Feature               | SageMaker            | Vertex AI            | Azure ML             | Databricks         |
|:----------------------|:---------------------|:---------------------|:---------------------|:-------------------|
| Managed training      | ✅                   | ✅                   | ✅                   | ✅                 |
| Distributed training  | ✅ Excellent         | ✅ Good              | ✅ Good              | ✅ Good            |
| Spot/preemptible      | ✅ Up to 90% savings | ✅ Up to 91% savings | ✅ Up to 90% savings | ✅ Via cloud spot  |
| Custom containers     | ✅                   | ✅                   | ✅                   | ✅                 |
| GPU availability      | Best (P4d, P5)       | Good (A100, TPUs)    | Good (A100, H100)    | Via cloud          |
| AutoML                | ✅ Autopilot         | ✅ Excellent         | ✅ Good              | ✅ AutoML          |


### 2. Model Deployment

| Feature               | SageMaker               | Vertex AI            | Azure ML             | Databricks      |
|:----------------------|:------------------------|:---------------------|:---------------------|:----------------|
| Real-time endpoints   | ✅                      | ✅                   | ✅                   | ✅              |
| Batch inference       | ✅ Batch Transform      | ✅ Batch Prediction  | ✅ Batch Endpoints   | ✅ Native       |
| Serverless inference  | ✅ Serverless Inference | ⚠️ Limited           | ⚠️ Limited           | ❌              |
| Multi-model endpoints | ✅                      | ✅                   | ✅                   | ⚠️ Manual       |
| A/B testing           | ✅ Built-in             | ✅ Traffic splitting | ✅ Built-in          | ⚠️ Manual       |
| Auto-scaling          | ✅                      | ✅                   | ✅                   | ✅              |


### 3. MLOps Capabilities

| Feature             | SageMaker          | Vertex AI            | Azure ML              | Databricks             |
|:--------------------|:-------------------|:---------------------|:----------------------|:-----------------------|
| Experiment tracking | ✅ Experiments     | ✅ Experiments       | ✅ MLflow integrated  | ✅ MLflow native       |
| Model registry      | ✅ Model Registry  | ✅ Model Registry    | ✅ Model Registry     | ✅ Unity Catalog       |
| Pipelines           | ✅ Pipelines       | ✅ Pipelines         | ✅ Pipelines          | ✅ Workflows           |
| Feature store       | ✅ Feature Store   | ✅ Feature Store     | ⚠️ Preview            | ✅ Feature Store       |
| Monitoring          | ✅ Model Monitor   | ✅ Model Monitoring  | ✅ Data drift         | ✅ Lakehouse Monitoring|
| CI/CD integration   | ⚠️ Manual setup    | ⚠️ Manual setup      | ✅ Azure DevOps       | ⚠️ Manual setup        |


### 4. Data Integration

| Feature             | SageMaker             | Vertex AI              | Azure ML              | Databricks                |
|:--------------------|:----------------------|:-----------------------|:----------------------|:--------------------------|
| Native data sources | S3, Redshift, Athena  | BigQuery, GCS          | Azure Blob, Synapse   | Delta Lake, Unity Catalog |
| Data labeling       | ✅ Ground Truth       | ✅ Vertex AI Labeling  | ✅ Data Labeling      | ❌ Third-party            |
| Data versioning     | ⚠️ Limited            | ⚠️ Limited             | ✅ Data assets        | ✅ Delta versioning       |


### 5. GenAI / LLM Support

| Feature           | SageMaker                | Vertex AI                 | Azure ML                     | Databricks           |
|:------------------|:-------------------------|:--------------------------|:-----------------------------|:---------------------|
| Foundation models | ✅ Bedrock + JumpStart   | ✅ Model Garden + Gemini  | ✅ Azure OpenAI              | ✅ Foundation Models |
| Fine-tuning       | ✅ JumpStart             | ✅ Vertex AI tuning       | ✅ Azure OpenAI fine-tuning  | ✅                   |
| RAG support       | ⚠️ Manual                | ✅ Vertex AI Search       | ✅ Azure AI Search           | ✅ Vector Search     |
| Prompt management | ⚠️ Limited               | ✅ Prompt Gallery         | ✅ Prompt flow               | ⚠️ Manual            |

---

## Pricing Comparison (Approximate)

### Training: 1 hour on NVIDIA A100

| Platform                              | On-demand    | Spot/Preemptible    |
|:--------------------------------------|:-------------|:--------------------|
| SageMaker (ml.p4d.24xlarge)           | ~$32/hr      | ~$10/hr             |
| Vertex AI (a2-highgpu-1g)             | ~$3.67/hr    | ~$1.10/hr           |
| Azure ML (Standard_NC24ads_A100_v4)   | ~$3.67/hr    | ~$1.10/hr           |
| Databricks                            | Cloud + DBUs | Cloud spot + DBUs   |

*Note: Prices vary by region and change frequently. Always check current pricing.*

### Inference: Real-time endpoint (per hour)

| Platform    | Small (CPU)  | Medium (GPU)  | Notes                                    |
|:------------|:-------------|:--------------|:-----------------------------------------|
| SageMaker   | ~$0.05/hr    | ~$0.75/hr     | ml.t2.medium / ml.g4dn.xlarge            |
| Vertex AI   | ~$0.04/hr    | ~$0.50/hr     | n1-standard-2 / n1-standard-4 + T4       |
| Azure ML    | ~$0.05/hr    | ~$0.60/hr     | Standard_DS2_v2 / Standard_NC4as_T4_v3   |

---

## Decision Framework

### Choose **AWS SageMaker** if:
- Already heavily invested in AWS
- Need most mature/feature-complete platform
- Require advanced capabilities (multi-model, Clarify, etc.)
- Have team familiar with AWS

### Choose **GCP Vertex AI** if:
- Data lives in BigQuery
- Want simplest developer experience
- Need Gemini/Google AI integration
- Prefer pay-per-use simplicity

### Choose **Azure ML** if:
- Microsoft/Azure shop
- Need Azure OpenAI access
- Want tight Power BI / Azure Synapse integration
- Require enterprise security features

### Choose **Databricks** if:
- Already using Databricks for data
- Want unified data + ML platform
- Need Delta Lake integration
- Prefer open standards (MLflow, Delta)

---

## Questions to Ask Vendors

1. **Pricing**: What's included vs. add-on? (Data labeling, monitoring, etc.)
2. **Egress**: What are data transfer costs for training data?
3. **Lock-in**: Can I export models in standard formats (ONNX, etc.)?
4. **Support**: What's included? SLA for production issues?
5. **Compliance**: SOC 2, HIPAA, FedRAMP status?
6. **GPU availability**: Wait times for A100/H100 in my region?
7. **LLM**: Fine-tuning options? Data privacy guarantees?
