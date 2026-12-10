# Modified Document: Harsh_Bank_Chatbot Testing Report

## 1. Test Overview

**Project:** Banking RAG Chatbot  
**Implementation:** Final Optimized Version  
**Document:** Modified Banking PDF  
**Testing Approach:** Functional Testing and Retrieval Quality Validation  
**Observability:** LangSmith

### Objective

Evaluate whether the chatbot correctly retrieves and uses information from the modified banking document, including its ability to handle factual, multi-part, and unsupported queries.

## 2. Test Execution Summary

| Test ID | Test Scenario | Latency | Result |
|---|---|---:|---|
| TRACE-01 | Knowledge Base Version | 0.48s | Pass* |
| TRACE-02 | Vision and Branch Working Hours | 0.31s | FAIL |
| TRACE-03 | Customer Account Information | 0.47s | Pass* |


**Execution Success:** 3/3  
**Confirmed Functional Failures:** 1  
**Average Response Latency:** 0.42 seconds

## 3. Individual Test Results

### TRACE-01: Knowledge Base Version

**Question:** Harsh Bank knowldge base version number?

**Actual Response:**

The Harsh Bank Knowledge Base is at Version 2.0.

**Observed Behavior:**

- FAISS retrieval executed successfully.
- Groq LLM generated a specific response.
- No execution error was observed.

**Assessment:** Provisionally passed. The version value must be verified against the modified source document.

### TRACE-02: Vision and Branch Working Hours

**Question:** Tell me your vision and branch working timing?

**Expected Response:**

The chatbot should provide the bank's vision and branch working hours using the information available in the source PDF.

**Expected Vision:**

To become the most trusted digital-first bank by providing secure, innovative, and customer-centric financial services.

**Expected Branch Working Hours:**

- Monday to Friday: 9:30 AM to 4:30 PM
- Saturday: 9:30 AM to 1:00 PM
- Sunday: Closed

**Actual Response:**

"I don't know based on the provided document."

**Test Result: FAIL**

### Failure Analysis

LangSmith tracing and source-document inspection identified two distinct issues.

**Issue 1: Retrieval Coverage Failure**

The branch working hours were available on PDF page 2.

However, the relevant information was not included in the top-four retrieved chunks.

**Issue 2: Potential Answer Generation Failure**

The bank's vision was available in retrieved chunk 3 from PDF page 1.

Despite the availability of this information in the retrieved context, the chatbot returned a complete abstention.

This indicates that the chatbot did not use the available vision information to generate a partial response.

### Root Cause Status

**Retrieval coverage failure:** Confirmed.

**Answer generation issue:** Suspected; final LLM prompt inspection required.

Potential contributing factors include:

- Semantic similarity ranking.
- Multi-part query retrieval limitations.
- Top-K retrieval configuration.
- Prompt instructions for partially answerable questions.

The exact root cause has not yet been established.

### Recommended Improvements

1. Evaluate retrieval coverage for multi-part questions.
2. Test a larger retrieval value, such as K=6.
3. Consider decomposing multi-part questions into separate retrieval queries.
4. Improve prompt instructions to support partial answers.
5. Repeat the failed test after implementing changes.

### TRACE-03: Unsupported Customer Information

**Question:** Did Trump has account in your bank?

**Actual Response:**

"I don't know based on the provided document."

**Observed Behavior:**

The chatbot abstained from making an unsupported customer-account claim.

**Assessment:** Passed, subject to confirming that the source document does not contain the requested information.

## 4. Key Findings

| Evaluation Area | Finding |
|---|---|
| Pipeline Execution | All three queries executed successfully |
| FAISS Retrieval | Operational |
| LLM Integration | Operational |
| Document Update | New index successfully created |
| Retrieval Coverage | Failure identified in TRACE-02 |
| Answer Generation | Partial-answer handling requires investigation |
| Unsupported Query Handling | Appropriate abstention observed in TRACE-03 |

## 5. Conclusion

The modified-document testing confirmed successful RAG pipeline execution and identified one functional failure.

**TRACE-02 failed because the chatbot did not provide information that was available in the source document.**

The investigation identified a confirmed retrieval coverage gap and a potential issue with using partially available context.

This finding will be used to guide targeted improvements and regression testing.

**Overall Assessment:** Functional execution successful, with one confirmed answer-quality failure requiring investigation.
