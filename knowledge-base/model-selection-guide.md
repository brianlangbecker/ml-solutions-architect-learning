# ML Model Selection Guide for Solutions Architects

## Decision Flowchart

```
START: What type of data do you have?
│
├─► Tabular/Structured Data
│   │
│   ├─► Need to predict a category? → Classification
│   │   └─► Start with: XGBoost, LightGBM, or Random Forest
│   │       └─► Consider deep learning only if: >1M rows AND complex patterns
│   │
│   ├─► Need to predict a number? → Regression
│   │   └─► Start with: XGBoost, Linear Regression, or Random Forest
│   │
│   └─► Need to find groups/patterns? → Clustering
│       └─► Start with: K-means (known groups) or DBSCAN (unknown groups)
│
├─► Images/Video
│   │
│   ├─► Simple classification (cat vs dog, defect vs ok)
│   │   └─► Use cloud API first (Rekognition, Vision AI, Azure CV)
│   │   └─► Custom model only if: domain-specific OR API accuracy insufficient
│   │
│   ├─► Object detection (find objects in image)
│   │   └─► Pre-trained YOLO or cloud API
│   │
│   └─► Complex/specialized (medical imaging, satellite, etc.)
│       └─► Fine-tune pre-trained model (ResNet, EfficientNet)
│
├─► Text/Documents
│   │
│   ├─► Classification (spam, sentiment, category)
│   │   └─► Small scale: Cloud NLP APIs
│   │   └─► Large scale: Fine-tuned BERT or similar
│   │
│   ├─► Information extraction (entities, key phrases)
│   │   └─► Cloud NLP APIs or spaCy
│   │
│   ├─► Q&A, summarization, generation
│   │   └─► LLM (GPT, Claude) with RAG if domain-specific
│   │
│   └─► Search/similarity
│       └─► Vector embeddings + vector database
│
├─► Time Series
│   │
│   ├─► Forecasting (predict future values)
│   │   └─► Start with: Prophet, ARIMA, or XGBoost with time features
│   │   └─► Deep learning (LSTM, Transformer) for: very complex patterns
│   │
│   └─► Anomaly detection
│       └─► Isolation Forest, Autoencoders, or cloud services
│
└─► Audio/Speech
    ├─► Speech-to-text → Cloud APIs (Whisper, cloud speech services)
    ├─► Text-to-speech → Cloud APIs
    └─► Audio classification → Pre-trained models (PANNs, AST)
```

---

## Quick Selection Matrix

### Tabular Data

| Problem Type               | Data Size      | Interpretability | First Choice          | Alternative                |
|:---------------------------|:---------------|:-----------------|:----------------------|:---------------------------|
| Binary classification      | < 10K rows     | Yes              | Logistic Regression   | Decision Tree              |
| Binary classification      | < 10K rows     | No               | Random Forest         | XGBoost                    |
| Binary classification      | 10K - 1M       | No               | XGBoost               | LightGBM                   |
| Binary classification      | > 1M rows      | No               | LightGBM              | Neural Network             |
|                            |                |                  |                       |                            |
| Multi-class classification | Any            | Yes              | Logistic Regression   | Random Forest              |
| Multi-class classification | Any            | No               | XGBoost               | LightGBM                   |
|                            |                |                  |                       |                            |
| Regression (continuous)    | < 10K rows     | Yes              | Linear Regression     | Ridge / Lasso              |
| Regression (continuous)    | < 10K rows     | No               | Random Forest         | XGBoost                    |
| Regression (continuous)    | 10K - 1M       | No               | XGBoost               | LightGBM                   |
| Regression (continuous)    | > 1M rows      | No               | LightGBM              | Neural Network             |
|                            |                |                  |                       |                            |
| Clustering (known k)       | Any            | N/A              | K-Means               | Gaussian Mixture           |
| Clustering (unknown k)     | Any            | N/A              | DBSCAN                | HDBSCAN                    |
|                            |                |                  |                       |                            |
| Anomaly detection          | Any            | No               | Isolation Forest      | One-Class SVM / Autoencoder|


### Computer Vision

| Problem Type         | Data Size      | First Choice                | Alternative               |
|:---------------------|:---------------|:----------------------------|:--------------------------|
| Image classification | < 1K images    | Cloud API (Rekognition)     | Transfer learning         |
| Image classification | 1K - 10K       | Fine-tuned EfficientNet     | Fine-tuned ResNet         |
| Image classification | > 10K images   | Custom CNN training         | Vision Transformer (ViT)  |
|                      |                |                             |                           |
| Object detection     | < 1K images    | Cloud API                   | Pre-trained YOLO          |
| Object detection     | 1K - 10K       | Fine-tuned YOLOv8           | Faster R-CNN              |
| Object detection     | > 10K images   | Custom YOLO training        | DETR                      |
|                      |                |                             |                           |
| Image segmentation   | Any            | U-Net                       | Mask R-CNN                |
| OCR / Document       | Any            | Cloud API (Textract)        | PaddleOCR / Tesseract     |


### Natural Language Processing

| Problem Type              | Data Size      | First Choice              | Alternative               |
|:--------------------------|:---------------|:--------------------------|:--------------------------|
| Text classification       | < 10K docs     | Cloud NLP API             | Fine-tuned DistilBERT     |
| Text classification       | 10K - 100K     | Fine-tuned BERT           | Fine-tuned RoBERTa        |
| Text classification       | > 100K docs    | Custom transformer        | Ensemble methods          |
|                           |                |                           |                           |
| Named Entity Recognition  | Any            | spaCy / Cloud NLP         | Fine-tuned BERT-NER       |
| Sentiment analysis        | Any            | Cloud NLP API             | Fine-tuned transformer    |
|                           |                |                           |                           |
| Text generation           | Any            | LLM API (GPT, Claude)     | Fine-tuned LLM            |
| Summarization             | Any            | LLM API                   | Fine-tuned BART / T5      |
|                           |                |                           |                           |
| Semantic search           | Any            | Embeddings + Vector DB    | Hybrid (dense + sparse)   |
| Q&A over documents        | Any            | RAG with LLM              | Fine-tuned reader model   |


### Time Series

| Problem Type      | Pattern Complexity | First Choice           | Alternative              |
|:------------------|:-------------------|:-----------------------|:-------------------------|
| Forecasting       | Simple / linear    | ARIMA                  | Exponential Smoothing    |
| Forecasting       | Seasonal           | Prophet                | SARIMA                   |
| Forecasting       | Complex / nonlinear| XGBoost + features     | LightGBM                 |
| Forecasting       | Very complex       | LSTM / Transformer     | N-BEATS / TFT            |
|                   |                    |                        |                          |
| Anomaly detection | Any                | Isolation Forest       | LSTM Autoencoder         |
| Classification    | Any                | XGBoost + features     | 1D CNN / ROCKET          |


### Audio / Speech

| Problem Type           | First Choice              | Alternative            |
|:-----------------------|:--------------------------|:-----------------------|
| Speech-to-text         | Cloud API (Whisper)       | Wav2Vec 2.0            |
| Text-to-speech         | Cloud API                 | Coqui TTS / Bark       |
| Audio classification   | Pre-trained PANNs         | Fine-tuned AST         |
| Speaker identification | Cloud API                 | SpeechBrain            |

---

## Build vs Buy Decision Framework

### Use Cloud APIs When:
- ✅ Standard use case (general image classification, common NLP tasks)
- ✅ Low volume (<10K requests/day)
- ✅ Time to market is critical
- ✅ No specialized domain requirements
- ✅ Acceptable to send data to cloud provider

### Fine-tune Pre-trained Models When:
- ✅ Domain-specific vocabulary or imagery
- ✅ Cloud API accuracy is insufficient
- ✅ You have labeled training data (typically 1K-100K examples)
- ✅ Predictable, moderate volume

### Train Custom Models When:
- ✅ Truly novel problem with no existing solutions
- ✅ Massive scale (cost of APIs exceeds training + hosting)
- ✅ Strict data residency/privacy requirements
- ✅ Need full control over model behavior
- ✅ Have ML engineering team capacity

---

## Cost Estimation Quick Guide

### Training Costs (one-time, per training run)

| Model Type                 | Typical Training Time   | Estimated Cost     |
|:---------------------------|:------------------------|:-------------------|
| XGBoost (tabular)          | Minutes to hours        | $1 - $50           |
| Fine-tune BERT             | 1 - 4 hours             | $10 - $100         |
| Fine-tune vision model     | 2 - 8 hours             | $20 - $200         |
| Train large custom model   | Days to weeks           | $1K - $100K+       |
| Fine-tune LLM (LoRA)       | 1 - 10 hours            | $50 - $500         |
| Train LLM from scratch     | Months                  | $1M - $100M+       |

### Inference Costs (ongoing)

| Service Type              | Cost Model                 | Typical Range                        |
|:--------------------------|:---------------------------|:-------------------------------------|
| Cloud vision API          | Per image                  | $1 - $3 per 1,000 images             |
| Cloud NLP API             | Per request / character    | $0.25 - $2 per 1,000 requests        |
| LLM API (GPT-4, Claude)   | Per token                  | $10 - $60 per 1M tokens              |
| Self-hosted inference     | Per GPU-hour               | $1 - $4 per hour                     |
| Serverless ML             | Per invocation + duration  | $0.20 per 1M invocations + compute   |

---

## Red Flags / Anti-patterns

🚩 **"We need deep learning for everything"**
- Most tabular data problems are better solved with XGBoost

🚩 **"Let's train our own LLM"**
- Fine-tuning is almost always sufficient; pre-training requires massive resources

🚩 **"We'll figure out the data later"**
- Data quality and labeling is 80% of the work

🚩 **"Real-time inference for batch workloads"**
- Batch inference is 10x cheaper; use it when latency isn't critical

🚩 **"We don't need monitoring"**
- Models degrade over time; drift detection is essential

🚩 **"One model for everything"**
- Specialized models usually outperform general-purpose ones
