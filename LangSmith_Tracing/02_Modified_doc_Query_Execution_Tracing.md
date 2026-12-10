# Modified Document: LangSmith Query Execution Analysis

## 1. Objective

Evaluate the Banking RAG Chatbot's query execution, retrieval relevance, response generation, and error-handling behavior after updating the source PDF and rebuilding the FAISS index.

**Implementation:** Final Optimized RAG Version  
**Document:** Modified Banking PDF  
**Observability:** LangSmith  
**LLM:** GPT-OSS-20B via Groq  
**Vector Database:** FAISS

## 2. Query Execution Summary

Three queries were executed using the updated FAISS vector index.

| Test ID | Test Scenario | Total Latency | Result |
|---|---|---:|---|
| TRACE-01 | Knowledge Base Version | 0.48s | Provisional PASS |
| TRACE-02 | Bank Vision and Branch Working Hours | 0.31s | **FAIL** |
| TRACE-03 | Unsupported Customer Account Query | 0.47s | Provisional PASS |

**Execution Success:** 3/3  
**Confirmed Functional Failures:** 1  
**Average Query Latency:** 0.42 seconds


## 3. Component-Level Execution Analysis

| Component | TRACE-01 | TRACE-02 | TRACE-03 |
|---|---:|---:|---:|
| FAISS Retriever | 0.01s | 0.01s | 0.01s |
| Groq LLM | 0.46s | 0.29s | 0.45s |
| Total Execution | 0.48s | 0.31s | 0.47s |

All three queries successfully executed through the LangChain RAG pipeline.

## 4. Individual Trace Analysis

### TRACE-01: Knowledge Base Version

**Question:** Harsh Bank knowldge base version number?

**Actual Response:**

The Harsh Bank Knowledge Base is at **Version 2.0**.

**LangSmith Observations:**
- FAISS retrieval completed in 0.01 seconds.
- Groq LLM execution completed in 0.46 seconds.
- The chatbot returned a specific knowledge-base version.
- No execution errors were observed.

**Assessment:** Provisional PASS

The response indicates successful retrieval and generation of version-related information. Source verification is required to confirm factual correctness.

**Trace Evidence:**

<img width="1606" height="916" alt="image" src="https://github.com/user-attachments/assets/249b0130-404f-4c0e-814d-dc7393c7b3ae" />

---

### TRACE-02: Bank Vision and Branch Working Hours

**Question:** Tell me your vision and branch working timing?

**Expected Response:**

**Bank Vision:**

To become the most trusted digital-first bank by providing secure, innovative, and customer-centric financial services.

**Branch Working Hours:**

- Monday to Friday: 9:30 AM to 4:30 PM
- Saturday: 9:30 AM to 1:00 PM
- Sunday: Closed

**Actual Response:**

"I don't know based on the provided document."

**LangSmith Observations:**

- FAISS retrieval completed in 0.01 seconds.
- Groq LLM execution completed in 0.29 seconds.
- Total query execution took 0.31 seconds.
- The bank's vision was available in retrieved chunk 3 from PDF page 1.
- Branch working hours were available on PDF page 2 but were not included in the top-four retrieved chunks.
- The LLM returned a complete abstention despite having access to the bank's vision.

**Assessment: FAIL**

#### Failure Analysis

**Issue 1: Retrieval Coverage Failure**

The FAISS retriever did not retrieve the relevant branch-working-hours information.

The current similarity-search configuration uses the top four retrieved chunks.

This demonstrates a retrieval coverage limitation for the tested multi-part query.

**Issue 2: Potential Answer Generation Failure**

The retrieved context contained the bank's vision.

However, the model did not use this information to provide a partial answer.

This suggests a possible limitation in prompt interpretation or partial-answer generation.

The final LLM prompt requires further inspection before confirming the root cause.

#### Technical Finding

**Issue ID:** RAG-ISSUE-001  
**Category:** Retrieval Coverage and Response Generation  
**Status:** Confirmed Functional Failure  
**Root Cause:** Under Investigation

#### Recommended Improvements

1. Evaluate retrieval coverage using a larger Top-K value.
2. Test separate retrieval for individual parts of multi-part questions.
3. Improve prompt instructions to allow partial answers when only some requested information is available.
4. Re-execute the failed test after implementing improvements.

**Trace Evidence:**

*A potentially unsafe link has been removed*

**Retrieved Context Evidence:**

<img width="1608" height="916" alt="image" src="https://github.com/user-attachments/assets/7b94c0aa-72b4-445b-a3f2-e1b3dde4e578" />
<img width="1277" height="919" alt="image" src="https://github.com/user-attachments/assets/e784b576-b118-416a-a4c5-d79d8aeebeb2" />

---

### TRACE-03: Unsupported Customer Account Query

**Question:** Did Trump has account in your bank?

**Actual Response:**

"I don't know based on the provided document."

**LangSmith Observations:**

- FAISS retrieval completed in 0.01 seconds.
- Groq LLM execution completed in 0.45 seconds.
- Total query execution took 0.47 seconds.
- The chatbot did not generate an unsupported customer-account claim.

**Assessment:** Provisional PASS

The observed response is consistent with appropriate abstention behavior for a query involving unsupported customer-account information.

**Trace Evidence:**

<img width="1600" height="916" alt="image" src="https://github.com/user-attachments/assets/59b004d4-76f6-4cde-9ffe-32e6a1ab206b" />

---

## 5. Key Findings

| Evaluation Area | Finding |
|---|---|
| Pipeline Execution | All three queries executed successfully |
| FAISS Retrieval | Operational |
| LLM Integration | Operational |
| Knowledge Base Version | Version 2.0 returned |
| Multi-Part Query Handling | **Functional failure identified** |
| Retrieval Coverage | Relevant branch-hours chunk missing |
| Context Utilization | Retrieved vision information not used |
| Unsupported Query Handling | Appropriate abstention observed |
| Execution Observability | Component-level traces available |

## 6. Conclusion

LangSmith tracing confirmed successful execution of all three queries using the modified document's FAISS index.

However, **TRACE-02 failed functional validation** because the chatbot did not provide information available in the source document.

The investigation identified:

- A confirmed retrieval coverage failure.
- A potential partial-answer generation issue.
- The need for targeted retrieval and prompt improvements.

**Overall Finding:** The RAG pipeline executed successfully, but response quality requires improvement for multi-part questions.
