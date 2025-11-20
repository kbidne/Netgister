# Netgister: Comprehensive Research Evaluation

## Executive Summary

Netgister aims to provide a sentiment analysis API for financial markets, specifically targeting algorithmic trading platforms with real-time market sentiment data for US Stock Markets. This document synthesizes research findings across technical approaches, infrastructure costs, competitive landscape, and regulatory requirements to inform the requirements planning process.

**Key Findings:**
- LLM-based sentiment analysis (GPT-3/OPT models) achieves 74.4% accuracy and Sharpe ratios of 3.05 in trading strategies
- FinBERT can be fine-tuned in ~5 hours with as few as 250-500 samples for 80%+ accuracy
- Local GPU training breaks even vs cloud in 2-8 months with regular use
- Competitive landscape ranges from $22k-$28k/year (Bloomberg/Refinitiv) to $29-$199/month (API providers)
- FINRA/SEC compliance requirements include technology governance, MFA, and anti-manipulation controls

---

## 1. Technical Approach: ML/LLM Models

### 1.1 Model Performance Comparison

| Model | Accuracy | Sharpe Ratio | Best Use Case |
|-------|----------|--------------|---------------|
| GPT-3/OPT | 74.4% | 3.05 | Highest accuracy, premium cost |
| BERT | 72.5% | 2.11 | Good balance |
| FinBERT | 72.2% | 2.07 | Domain-specific, efficient |
| Loughran-McDonald | Lower | 1.23 | Traditional, outdated |
| FinDPO | SOTA | 2.0 | 67% annual returns with realistic costs |

### 1.2 Recommended Technical Stack

**Primary Model: FinBERT + Hybrid Approach**
- **Why FinBERT:** Domain-specific training handles financial jargon (e.g., "depreciation," "exposure" have different meanings in finance)
- **Hybrid advantage:** Research shows Logistic Regression (81.83% accuracy) can outperform pure LLMs when properly tuned
- **Architecture:** FinBERT for sentiment extraction → Traditional ML (XGBoost/Logistic Regression) for prediction

**Advanced Options:**
- **FinBERT-LSTM:** Combines transformer sentiment with time-series analysis
- **Multimodal fusion:** Text + speech emotion from earnings calls (emerging research)
- **Generative LLMs (Llama 3.1, Mistral, Gemma 2):** Outperforming discriminative models with CoT prompting

### 1.3 Training Requirements

**FinBERT Fine-tuning:**
- Dataset size: 250-500 samples for 80%+ accuracy; 3,000-10,000 for production
- GPU time: ~5 hours for 4.9k samples
- Optimizer: Adam (learning_rate=3e-5)
- Output: 3-class (positive, neutral, negative) softmax scores

**Pre-trained Models Available:**
- ProsusAI/finbert on Hugging Face
- Fine-tuned on Financial PhraseBank (Malo et al., 2014)
- Can be further fine-tuned on domain-specific data

---

## 2. Data Sources

### 2.1 News & Financial Reports

| Source | Type | Access | Cost |
|--------|------|--------|------|
| Reuters TRC2 | News corpus | Academic application | Free |
| Financial PhraseBank | Labeled sentiment | Public download | Free |
| SEC EDGAR | 10-K, 10-Q filings | Public API | Free |
| Earnings call transcripts | Corporate communications | Various providers | $-$$$ |

### 2.2 Social Media

| Platform | API Access | Considerations |
|----------|------------|----------------|
| Reddit (PRAW) | Scraping/API | r/wallstreetbets, r/investing, r/stocks |
| X/Twitter | Limited API | 7-day query limit on free tier |
| StockTwits | API available | Dedicated finance platform |

### 2.3 Commercial Data APIs

| Provider | Coverage | Sentiment Features | Pricing |
|----------|----------|-------------------|---------|
| **StockGeist** | 2000+ US stocks | Twitter, Reddit, news | Contact |
| **EODHD** | Global | News + Twitter sentiment | Tiered |
| **Finnhub** | Global | News sentiment, alternative data | Free tier + paid |
| **Financial Modeling Prep** | Global | Social sentiment | $19.99/mo+ |

### 2.4 Recommended Data Strategy

**Phase 1 (MVP):**
- Financial PhraseBank for initial training
- Reddit scraping (PRAW) for social sentiment
- Free news APIs (Finnhub, Alpha Vantage)

**Phase 2 (Production):**
- SEC EDGAR for regulatory filings
- Commercial news feeds (Reuters, Bloomberg)
- Earnings call transcripts

---

## 3. Real-Time Streaming Architecture

### 3.1 Recommended Architecture

```
┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Data Sources   │     │   Message    │     │    Stream       │
│  (WebSocket)    │────▶│    Broker    │────▶│   Processor     │
│                 │     │   (Kafka)    │     │  (Spark/Flink)  │
└─────────────────┘     └──────────────┘     └─────────────────┘
                                                      │
                              ┌───────────────────────┤
                              ▼                       ▼
                     ┌─────────────────┐     ┌─────────────────┐
                     │   Time-Series   │     │   Sentiment     │
                     │     Store       │     │     Model       │
                     │  (Cassandra)    │     │   (FinBERT)     │
                     └─────────────────┘     └─────────────────┘
                              │                       │
                              └───────────┬───────────┘
                                          ▼
                              ┌─────────────────────┐
                              │   Client API        │
                              │   (WebSocket)       │
                              │   <50ms latency     │
                              └─────────────────────┘
```

### 3.2 Key Components

**Data Ingestion:**
- WebSocket connections to Finnhub, Polygon.io, or CME Smart Stream
- <20ms latency from data providers

**Message Broker:**
- Apache Kafka for scalability, durability, and pub-sub model
- Handles multiple consumers subscribing to sentiment streams

**Stream Processing:**
- Spark Structured Streaming or Kafka Streams
- Real-time sentiment scoring as data arrives

**Storage:**
- Cassandra for time-series sentiment data
- Supports historical analysis and backfilling

**Client Distribution:**
- WebSocket API for real-time delivery to algo trading platforms
- Target: <50ms end-to-end latency

### 3.3 Cloud Architecture Options

**Google Cloud Pattern:**
- Pub/Sub → Autosocket → WebSocket clients
- Stateless, elastic, global load balancing

**AWS Pattern:**
- Kinesis → Lambda → DynamoDB → API Gateway WebSocket

---

## 4. Infrastructure Cost Analysis

### 4.1 Cloud GPU Pricing (2024-2025)

| Provider | GPU | Price/Hour | Notes |
|----------|-----|------------|-------|
| **AWS (P5)** | H100 | $7.57 | $60.54/hr for 8×H100 |
| **Azure (NCads)** | H100 | $6.98 | |
| **GCP Vertex AI** | TPU v3-8 | $8.00 | Good for transformer training |
| **Specialized (CoreWeave, Lambda)** | H100 | $0.99-2.30 | Significant savings |
| **Specialized** | A100 | $0.40 | |

**Cost Optimization:**
- Spot/Preemptible instances: Up to 90% savings
- Reserved instances: Up to 72% savings (1-3 year commitment)
- Specialized providers: 3-7x cheaper than hyperscalers

### 4.2 Local GPU Investment

| Configuration | Cost | Break-Even vs Cloud |
|---------------|------|---------------------|
| 1 GPU ($3k, 1kW/h) | $3,000 | 2 months |
| 4 GPU ($12k, 2kW/h) | $12,000 | <1 month |
| DGX A100 | $200,000 | 8 months at 100% utilization |

**Hidden Costs for Local:**
- Power: $0.10-0.20/kWh
- Cooling infrastructure
- IT staff for maintenance
- Dedicated electrical circuits

### 4.3 Recommendation: Hybrid Approach

**Development/Experimentation:** Cloud (spot instances)
- Flexibility to test different models
- No upfront capital
- Use specialized providers (Lambda Labs, CoreWeave)

**Production Training:** Evaluate local if:
- >80% utilization expected
- Multi-year project timeline
- Technical staff available

**Inference:** Cloud
- Elastic scaling for variable load
- Lower latency requirements met by cloud

### 4.4 Estimated Monthly Costs

**MVP Phase:**
- Training (cloud, spot): $500-1,000/month
- Data APIs: $100-300/month
- Infrastructure (small): $200-500/month
- **Total: $800-1,800/month**

**Production Phase:**
- Training (dedicated/local amortized): $1,000-3,000/month
- Premium data feeds: $500-2,000/month
- Streaming infrastructure: $2,000-5,000/month
- **Total: $3,500-10,000/month**

---

## 5. Competitive Landscape

### 5.1 Enterprise Competitors

| Competitor | Market Share | Annual Cost | Key Features |
|------------|--------------|-------------|--------------|
| **Bloomberg** | ~33% | $27,660 | Full terminal, news, analytics, trading |
| **Refinitiv Eikon** | ~20% | $22,000 | Real-time sentiment, ESG data |
| **FactSet** | Significant | Contact | APIs, alternative data, quant-friendly |
| **AlphaSense** | Growing | Contact | NLP-based sentiment tracking |

### 5.2 API-First Competitors

| Provider | Pricing | Differentiator |
|----------|---------|----------------|
| **Polygon.io** | $29-1,999/mo | Real-time, LLM-enhanced sentiment |
| **Finnhub** | Free-$$$ | SEC sentiment, alternative data |
| **StockGeist** | Contact | Reddit/Twitter focus |
| **Quandl** | Tiered | Alternative data marketplace |

### 5.3 Netgister Positioning

**Opportunity Gap:**
- Bloomberg/Refinitiv: Too expensive for smaller algo shops
- Existing APIs: Raw data, limited actionable insights
- **Netgister value prop:** Curated, high-accuracy sentiment signals optimized for algo trading at mid-market pricing

**Target Pricing Strategy:**
- Starter: $99-199/month (basic signals, delayed)
- Professional: $499-999/month (real-time, full coverage)
- Enterprise: $2,000-5,000/month (custom models, dedicated support)

---

## 6. Regulatory & Compliance Requirements

### 6.1 FINRA Requirements

| Requirement | Rule | Netgister Impact |
|-------------|------|------------------|
| **Technology Governance** | Rule 3110 | Written AI policies required |
| **Supervision** | Rule 3110 | Systems to supervise algorithmic outputs |
| **Record Keeping** | Various | Store all API requests/responses, WORM format |
| **Anti-Manipulation** | Rules 2010, 2020, 5210+ | Ensure signals don't facilitate manipulation |

### 6.2 SEC Requirements

| Requirement | Regulation | Netgister Impact |
|-------------|------------|------------------|
| **Customer Data Protection** | Reg S-P | Incident response program, breach notification |
| **API Authentication** | Best practice | MFA required for production APIs |

### 6.3 Compliance Implementation

**Required Policies:**
1. AI/ML model governance documentation
2. Data handling and retention policies
3. Customer information protection plan
4. Incident response procedures

**Technical Requirements:**
- MFA for all API access
- Audit logging of all requests
- Data retention (typically 6+ years)
- Encryption at rest and in transit

**Disclaimers Required:**
- Not investment advice
- Past performance not indicative of future results
- Sentiment signals are informational only

---

## 7. Recommended Research Timeline

### Phase 1: Foundation Research (Weeks 1-4)

| Week | Focus | Deliverables |
|------|-------|--------------|
| 1-2 | Deep dive on FinBERT variants | Model selection report |
| 2-3 | Data source evaluation | Data pipeline design |
| 3-4 | Competitor API analysis | Feature comparison matrix |

**Tasks:**
- [ ] Test ProsusAI/finbert on sample financial headlines
- [ ] Evaluate FiQA and Financial PhraseBank datasets
- [ ] Prototype Reddit scraping pipeline
- [ ] Document API responses from Finnhub, Alpha Vantage

### Phase 2: Technical Validation (Weeks 5-8)

| Week | Focus | Deliverables |
|------|-------|--------------|
| 5-6 | Model training experiments | Baseline accuracy metrics |
| 6-7 | Architecture prototyping | Kafka + Spark POC |
| 7-8 | Cost modeling | Detailed infrastructure budget |

**Tasks:**
- [ ] Fine-tune FinBERT on custom dataset (500-1000 samples)
- [ ] Measure inference latency (<100ms target)
- [ ] Build Kafka consumer prototype
- [ ] Compare cloud vs local GPU costs with actual usage

### Phase 3: Business Validation (Weeks 9-12)

| Week | Focus | Deliverables |
|------|-------|--------------|
| 9-10 | Competitive positioning | Pricing strategy |
| 10-11 | Compliance review | Regulatory checklist |
| 11-12 | Requirements finalization | Complete requirements document |

**Tasks:**
- [ ] Interview potential customers (algo trading firms)
- [ ] Consult with compliance/legal on FINRA requirements
- [ ] Finalize MVP feature set
- [ ] Create go-to-market timeline

---

## 8. Key Technical Decisions Required

### 8.1 Model Selection

**Option A: FinBERT (Recommended for MVP)**
- Pros: Domain-specific, efficient training, well-documented
- Cons: Limited to text, requires fine-tuning

**Option B: GPT-4/Claude API**
- Pros: Higher accuracy, zero-shot capability
- Cons: High cost at scale ($0.01-0.03 per 1k tokens), latency

**Option C: Open-source LLM (Llama 3, Mistral)**
- Pros: No API costs, full control
- Cons: Requires significant infrastructure, expertise

**Recommendation:** Start with FinBERT, evaluate LLM APIs for premium tier

### 8.2 Data Sources

**Minimum Viable Data:**
- Financial PhraseBank (training)
- Reddit (r/wallstreetbets, r/stocks)
- Free news APIs (Finnhub, Alpha Vantage)

**Production Data:**
- Commercial news feeds (Reuters, Dow Jones)
- SEC EDGAR filings
- Earnings call transcripts
- Twitter/X (if API access available)

### 8.3 Infrastructure

**Recommended Stack:**
- **Compute:** AWS/GCP with spot instances for training; Lambda Labs for dedicated GPU
- **Streaming:** Apache Kafka on Confluent Cloud or AWS MSK
- **Storage:** TimescaleDB or Cassandra for time-series
- **API:** FastAPI with WebSocket support
- **Monitoring:** Grafana + Prometheus

---

## 9. Risk Assessment

### 9.1 Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Model accuracy insufficient | Medium | High | Ensemble approach, continuous retraining |
| Latency exceeds requirements | Low | High | Edge deployment, model optimization |
| Data source unavailable | Medium | Medium | Multiple redundant sources |

### 9.2 Business Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Regulatory changes | Medium | High | Compliance monitoring, legal counsel |
| Competitor undercutting | High | Medium | Focus on accuracy/value, not price |
| Customer churn | Medium | Medium | SLA guarantees, continuous improvement |

### 9.3 Operational Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Infrastructure costs exceed budget | Medium | Medium | Cost monitoring, reserved instances |
| Data breach | Low | High | Security audit, encryption, MFA |
| Model drift | High | Medium | Automated monitoring, scheduled retraining |

---

## 10. Next Steps

### Immediate Actions

1. **Validate technical approach**
   - Download and test ProsusAI/finbert
   - Collect 500+ labeled financial headlines for fine-tuning test
   - Measure baseline accuracy

2. **Secure data sources**
   - Apply for API keys (Finnhub, Alpha Vantage)
   - Set up Reddit scraping (PRAW)
   - Download Financial PhraseBank

3. **Infrastructure POC**
   - Spin up GPU instance on Lambda Labs or AWS Spot
   - Deploy Kafka on Confluent Cloud (free tier)
   - Build minimal WebSocket API

4. **Compliance preparation**
   - Consult with legal on FINRA/SEC requirements
   - Draft terms of service and disclaimers
   - Document AI governance policies

### Questions for Requirements Document

Before finalizing requirements, please clarify:

1. **Target latency:** What's the acceptable delay from news event to sentiment signal?
   - <1 second (real-time)
   - <1 minute (near real-time)
   - <15 minutes (delayed)

2. **Coverage scope:**
   - All US stocks (~6,000)
   - S&P 500 only
   - Custom watchlists per customer

3. **Sentiment granularity:**
   - Simple (positive/negative/neutral)
   - Numeric score (-1.0 to +1.0)
   - Multi-dimensional (bullish/bearish + confidence + urgency)

4. **Historical data:**
   - How far back should historical sentiment be available?
   - Is backtesting support required?

5. **SLA requirements:**
   - Uptime guarantee (99.9%, 99.99%?)
   - Support hours

6. **MVP timeline:**
   - Target launch date
   - Beta customer availability

---

## Appendix A: Key Research References

### Academic Papers
- Araci (2019) - FinBERT: Financial Sentiment Analysis with Pre-trained Language Models
- Kirtac & Germano (2024/2025) - Large language models in finance for stock prediction
- Malo et al. (2014) - Financial PhraseBank

### Code Repositories
- https://github.com/ProsusAI/finBERT
- https://huggingface.co/ProsusAI/finbert
- https://github.com/yya518/FinBERT

### Data Sources
- Financial PhraseBank: https://www.researchgate.net/publication/251231364
- SEC EDGAR: https://www.sec.gov/edgar
- PRAW (Reddit): https://praw.readthedocs.io

### API Documentation
- Finnhub: https://finnhub.io/docs/api
- Alpha Vantage: https://www.alphavantage.co/documentation
- Polygon.io: https://polygon.io/docs

---

## Appendix B: Glossary

- **FinBERT:** BERT model fine-tuned on financial text
- **TRACE:** Trade Reporting and Compliance Engine (FINRA)
- **Sharpe Ratio:** Risk-adjusted return metric (higher = better)
- **WORM:** Write Once Read Many (compliance storage format)
- **MFA:** Multi-Factor Authentication
- **CoT:** Chain of Thought (LLM prompting technique)
- **FSA:** Financial Sentiment Analysis
