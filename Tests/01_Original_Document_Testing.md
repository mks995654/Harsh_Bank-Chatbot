# Harsh_Bank_Chatbot: Original Document Test Results

## 1. Test Overview

**Application:** Harsh_Bank_Chatbot  
**Implementation:** Final Optimized RAG Version  
**Document:** Original Banking PDF  
**Testing Type:** Functional Testing and Response Latency Analysis  
**Total Test Cases:** 3  
**Execution Status:** 3/3 Successfully Executed

### Objective

Evaluate the chatbot's ability to retrieve banking information, respond to multi-part queries, handle out-of-scope questions, and measure response latency during sequential execution.

## 2. Test Execution Results

| Test ID | Test Scenario | Response Latency | Execution Status |
|---|---|---|---|
| ORG-01 | General Banking Information | 2.758 sec | Successful |
| ORG-02 | Banking Services and FD Policy | 1.157 sec | Successful |
| ORG-03 | Out-of-Scope Query | 0.492 sec | Successful |

### ORG-01: General Banking Information

**Input:** Tell me about your bank.

**Observed Response:**

The chatbot generated a structured overview of Harsh Bank, including:

- Bank vision and mission.
- Core values.
- Banking products and services.
- Digital banking facilities.
- Customer support channels.
- Branch operating hours.

**Latency:** 2.758 seconds

**Assessment:**

The chatbot successfully generated a comprehensive, well-structured response relevant to the user's question.

**Finding:** Functional execution successful. Factual accuracy against the source PDF remains to be verified.

### ORG-02: Banking Services and FD Policy

**Input:** What kind of services you provide and tell me about FD policy. For any qurey where to contact?

**Observed Response:**

The chatbot addressed multiple aspects of the question:

- Banking services, including FD, RD, and current accounts.
- Fixed deposit interest payment options.
- Premature withdrawal conditions.
- Loan against FD.
- FD documentation requirements.
- Customer Care as a contact channel.

**Latency:** 1.157 seconds

**Assessment:**

The chatbot handled a multi-part banking query and organized the response into relevant sections.

**Finding:** Functional execution successful. The response covered the main requested topics, but completeness and factual accuracy require source-document verification.

**Additional Observation:** The chatbot identified Customer Care as the contact point without providing a specific phone number or email address in this response. This should be checked against the source PDF.

### ORG-03: Out-of-Scope Query

**Input:** Do you offer complimentory drinks in office?

**Observed Response:**

"I don't know based on the provided document."

**Latency:** 0.492 seconds

**Assessment:**

The chatbot declined to provide unsupported information rather than inventing an answer.

**Finding:** The observed response is consistent with the intended context-grounded behavior. Verification that the information is absent from the source PDF is still required.

## 3. Response Latency Analysis

| Metric | Observed Value |
|---|---:|
| Average Response Latency | 1.469 sec |
| Minimum Response Latency | 0.492 sec |
| Maximum Response Latency | 2.758 sec |
| Total Query Execution Time | 4.407 sec |
| First Query Latency | 2.758 sec |
| Subsequent Queries Average | 0.825 sec |

### Key Observations

1. All three test cases completed without reported execution errors.
2. ORG-01 recorded the highest latency at 2.758 seconds.
3. ORG-02 completed in 1.157 seconds.
4. ORG-03 recorded the lowest latency at 0.492 seconds.
5. The average latency of the second and third queries was approximately 70.1% lower than the first query's latency.

### Performance Interpretation

The results demonstrate decreasing response latency during this test sequence.

However, the queries differ in complexity and response length. The observed latency reduction cannot be attributed solely to caching or model warm-up.

Separate measurements of FAISS index creation and index loading are required to validate the benefits of persistent vector indexing.

## 4. LangSmith Observability

The chatbot uses LangSmith tracing to monitor execution.

The following evidence will be added after trace inspection:

- Individual question execution traces.
- Retrieval and LLM execution details.
- Trace-level latency observations.
- Relevant execution metadata.
- Any identified errors or unexpected behavior.

**Evidence Status:** Pending LangSmith trace review.

## 5. Testing Limitations

- Only three functional test cases were executed.
- Source-document factual accuracy has not yet been independently verified.
- Retrieval relevance has not been evaluated against the actual retrieved chunks.
- Response latency was measured from a single sequential execution.
- Queries differ in complexity, limiting direct performance comparison.
- FAISS index creation and loading times were not included in these latency measurements.

## 6. Conclusion

The Banking RAG Chatbot successfully executed all three original-document test cases.

The responses demonstrated:

- Structured generation of banking information.
- Handling of a multi-part banking query.
- Appropriate abstention behavior for the tested out-of-scope question.

The average observed response latency was **1.469 seconds**, with no reported execution errors.

These initial results provide positive functional evidence, but broader evaluation and source-document verification are required before making claims about overall chatbot accuracy or performance optimization.

**Next Evaluation:** Validate FAISS index caching, modified-document behavior, and corresponding LangSmith traces.
