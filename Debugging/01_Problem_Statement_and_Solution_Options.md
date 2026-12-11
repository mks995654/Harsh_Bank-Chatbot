# RAG Debugging: Problem Statement and Solution Analysis

## 1. Problem Overview

During functional testing of the Banking RAG Chatbot, a multi-part query failed despite the required information being available in the source PDF.

**Issue ID:** RAG-ISSUE-001  
**Component:** FAISS Retrieval and LLM Response Generation  
**Original Configuration:** Top-K = 4  
**Functional Status:** FAILED

### Failed Test Case

**Question:**
Tell me your vision and branch working timing?

**Expected Response:**

The chatbot should retrieve and provide:

- **Bank Vision:** To become the most trusted digital-first bank by providing secure, innovative, and customer-centric financial services.
- **Monday–Friday:** 9:30 AM – 4:30 PM
- **Saturday:** 9:30 AM – 1:00 PM
- **Sunday:** Closed

**Actual Response:**

"I don't know based on the provided document."

**Test Result: FAIL**

---

## 2. LangSmith Investigation

LangSmith traces were analyzed to identify why the chatbot failed.

### Retrieval Findings

| Information | Source PDF | Retrieved (Top-4) |
|---|---|---|
| Bank Vision | Page 1 | Yes, Chunk 3 |
| Branch Working Hours | Page 2 | No |

### Identified Issues

**Issue 1: Retrieval Coverage Failure**

The FAISS retriever did not include the relevant branch-working-hours information in its top-four retrieved chunks.

**Issue 2: Incomplete Context Utilization**

The bank's vision was successfully retrieved, but the LLM returned a complete abstention instead of providing the available information.

### Technical Assessment

The failure indicates two areas requiring investigation:

- **Retrieval Coverage:** The retriever did not capture all information needed for the multi-part question.
- **Answer Generation:** The model did not use the available vision information to provide a partial answer.

The retrieval coverage gap is confirmed. The exact reason for the model's complete abstention requires further prompt-level investigation.

---

## 3. Possible Solution Approaches

Four potential improvements were identified.

| Approach | Proposed Improvement | Expected Benefit |
|---|---|---|
| Option 1 | Increase Top-K Retrieval | Retrieve additional relevant chunks |
| Option 2 | Improve System Prompt | Support partial answers |
| Option 3 | Multi-Query Retrieval | Retrieve each question component separately |
| Option 4 | MMR / Reranking | Improve retrieval diversity and relevance |

### Option 1: Increase Top-K Retrieval

**Existing Configuration:** `k=4`

**Proposed Configuration:** `k=6`

Increasing the retrieval depth may allow the chatbot to access relevant information that was previously excluded from the retrieved context.

**Advantages:**
- Minimal code modification.
- Maintains the existing RAG architecture.
- May improve retrieval coverage.

**Limitations:**
- Additional context may increase processing latency.
- More retrieved chunks do not guarantee better answers.

### Option 2: Improve System Prompt

Modify the system instructions to handle partially answerable questions.

**Proposed Behavior:**

- Answer every part supported by the retrieved context.
- Explicitly identify information unavailable in the context.
- Avoid inventing unsupported information.

**Limitation:** Prompt improvements cannot recover information missing from retrieval.

### Option 3: Multi-Query Retrieval

Split multi-part questions into individual retrieval queries.

**Example:**

Original Question:
Tell me your vision and branch working timing?

Sub-queries:

1. What is the vision of Harsh Bank?
2. What are the branch working hours of Harsh Bank?

Retrieve relevant information separately and combine the results before response generation.

**Advantages:**
- Better coverage of multiple information needs.
- More targeted retrieval.

**Limitations:**
- Additional retrieval operations.
- Increased implementation complexity.

### Option 4: Retrieval Strategy Optimization

Evaluate techniques such as:

- Maximum Marginal Relevance (MMR).
- Document reranking.
- Alternative chunking strategies.

These approaches may improve retrieval relevance but require additional experimentation.

---

## 4. Selected Initial Approach

**Selected Solution: Increase Top-K from 4 to 6**

This approach was selected as the first experiment because it requires minimal changes while directly addressing the observed retrieval coverage limitation.

The existing embedding model, FAISS vector database, LLM, and prompt structure were retained.

### Initial Experimental Result

| Metric | Baseline (K=4) | Improved (K=6) |
|---|---|---|
| Functional Result | FAIL | PASS |
| Total Latency | 0.31s | 1.52s |
| Retrieval Latency | 0.01s | 0.77s |
| LLM Latency | 0.29s | 0.73s |

The improved configuration generated the expected bank vision and branch working hours.

**Observation:** Increasing retrieval depth coincided with a correct response for the previously failed query.

However, further regression testing is required to establish whether the improvement is consistent.

---

## 5. Validation Strategy

Before considering the issue fully resolved, the improved implementation will be evaluated against:

1. The previously failed multi-part query.
2. Individual vision and branch-hours questions.
3. Previously successful banking questions.
4. Out-of-scope questions.
5. Retrieval relevance and response latency.

### Success Criteria

- Both requested facts are correctly answered.
- Answers remain grounded in the source PDF.
- Previously passing test cases do not regress.
- Unsupported information is not generated.
- Performance trade-offs are documented.

---

## 6. Current Status

**Initial Experiment:** PASS  
**Regression Testing:** Pending  
**Overall Issue Status:** Improvement observed; final validation pending.

### Engineering Takeaway

This investigation demonstrates how LangSmith tracing can be used to identify retrieval limitations, evaluate possible solutions, and validate targeted RAG improvements.

The initial experiment also highlights the trade-off between retrieval coverage and execution latency.
