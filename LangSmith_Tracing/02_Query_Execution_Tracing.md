# RAG Query Execution: LangSmith Trace Analysis

## 1. Objective

Analyze the execution behavior of the Banking RAG Chatbot using LangSmith tracing.

The evaluation focuses on:

- Document retrieval execution.
- LLM response generation.
- Component-level latency.
- Functional response behavior.
- Execution observability.

**Application:** Banking RAG Chatbot  
**Implementation:** Final Optimized Version  
**Tracing Platform:** LangSmith  
**LLM:** GPT-OSS-20B via Groq  
**Vector Database:** FAISS  
**Test Dataset:** Original Banking Document

## 2. LangSmith Execution Results

Three test cases were executed sequentially using the existing RAG pipeline.

| Test ID | Scenario | Total Latency | Execution Status |
|---|---|---:|---|
| ORG-01 | General Banking Information | 2.76s | Success |
| ORG-02 | Banking Services and FD Policy | 1.16s | Success |
| ORG-03 | Out-of-Scope Query | 0.49s | Success |

**Execution Success Rate:** 100% (3/3)

## 3. Component-Level Latency Analysis

LangSmith provides visibility into the internal execution stages.

| Component | ORG-01 | ORG-02 | ORG-03 |
|---|---:|---:|---:|
| VectorStoreRetriever | 1.43s | 0.05s | 0.01s |
| ChatGroq | 1.30s | 1.09s | 0.47s |
| Total Execution | 2.76s | 1.16s | 0.49s |

### Technical Observations

1. All three queries successfully completed the RAG execution pipeline.
2. ORG-01 recorded the highest retrieval latency at 1.43 seconds.
3. Retrieval latency decreased to 0.05 seconds for ORG-02 and 0.01 seconds for ORG-03.
4. LLM generation contributed significantly to total execution time.
5. The shorter ORG-03 response corresponded with the lowest observed LLM latency.

The observed latency differences may reflect initialization overhead, query complexity, or runtime conditions. Additional repeated executions are required to establish the underlying causes.

## 4. Individual Trace Analysis

### ORG-01: General Banking Information

**Input:** Tell me about your bank.

**Observed Execution:**

- VectorStoreRetriever: 1.43s
- ChatGroq: 1.30s
- Total Latency: 2.76s

**Response Observation:**

The chatbot generated a structured overview covering banking services, digital channels, organisational values, customer support, and operating hours.

**Finding:** Successful RAG execution with a relevant, structured response. Source-document factual verification remains pending.

**LangSmith Evidence:**

<img width="1492" height="918" alt="image png" src="https://github.com/user-attachments/assets/b137401d-2001-48b5-b73e-948e1fb8f71e" />


### ORG-02: Banking Services and FD Policy

**Input:** What kind of services you provide and tell me about FD policy. For any qurey where to contact?

**Observed Execution:**

- VectorStoreRetriever: 0.05s
- ChatGroq: 1.09s
- Total Latency: 1.16s

**Response Observation:**

The chatbot addressed multiple banking topics, including:

- Fixed Deposit services.
- Recurring Deposits.
- Current Accounts.
- FD withdrawal and renewal policies.
- Customer support guidance.

**Finding:** Successful execution of a multi-part query. The response addressed the requested topics, although factual completeness requires document-level verification.

**LangSmith Evidence:**

<img width="1597" height="921" alt="image png (1)" src="https://github.com/user-attachments/assets/2b171db1-8cd7-4676-b3a6-e6a727c2eedf" />


### ORG-03: Out-of-Scope Question

**Input:** Do you offer complimentory drinks in office?

**Observed Execution:**

- VectorStoreRetriever: 0.01s
- ChatGroq: 0.47s
- Total Latency: 0.49s

**Generated Response:**

"I don't know based on the provided document."

**Finding:** The chatbot demonstrated appropriate abstention behavior for the tested out-of-scope question.

**LangSmith Evidence:**

<img width="1276" height="889" alt="image png (2)" src="https://github.com/user-attachments/assets/e0f1fa82-c00a-4c85-94ab-c7bcadf2103b" />


## 5. RAG Execution Workflow

LangSmith traces confirm execution through the following components:

1. **RunnableParallel:** Processes the question and retrieval context.
2. **VectorStoreRetriever:** Retrieves relevant document chunks from FAISS.
3. **format_docs:** Formats retrieved content.
4. **ChatPromptTemplate:** Constructs the LLM prompt.
5. **ChatGroq:** Generates the response.
6. **StrOutputParser:** Converts the model output into a string.

The trace hierarchy provides visibility into individual execution stages and their durations.

## 6. Key Findings

| Evaluation Area | Observation |
|---|---|
| Pipeline Execution | All three queries completed successfully |
| Retrieval Execution | FAISS retriever invoked for all queries |
| LLM Integration | Groq LLM successfully generated responses |
| Multi-Part Query | Relevant banking topics addressed |
| Out-of-Scope Handling | Appropriate abstention observed |
| Performance | Component-level latency captured |
| Source Grounding | Detailed retrieval relevance verification pending |

## 7. Limitations

- Only three query executions were analyzed.
- Response correctness has not been independently verified against the source PDF.
- Retrieved document chunks have not yet been individually assessed for relevance.
- Latency differences cannot be attributed solely to caching.
- Repeated benchmark runs are required for reliable performance comparisons.

## 8. Conclusion

LangSmith tracing confirms successful execution of the Banking RAG Chatbot across three original-document test scenarios.

The analysis demonstrates:

- End-to-end RAG execution visibility.
- Successful FAISS retrieval and Groq LLM integration.
- Component-level latency measurement.
- Multi-part question handling.
- Appropriate abstention for the tested out-of-scope query.

**Overall Finding:** The chatbot successfully executed all three test cases, with an average response latency of approximately **1.47 seconds**.

Further evaluation will focus on document modification, FAISS index caching performance, and source-grounded response accuracy.
