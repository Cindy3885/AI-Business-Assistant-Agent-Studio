# Business Information & Knowledge Assistant — Test Cases

## Purpose

These test cases evaluate the assistant's ability to retrieve information from supplied business documents, answer questions accurately, identify relevant sources and recognise missing, conflicting or outdated information.

---

## Test 1 — Finding a Business Procedure

### Reference Information

Document: Vehicle Parts Receiving Procedure

Procedure:

1. Check the delivery against the purchase order.
2. Verify the part descriptions and quantities.
3. Inspect parts for visible damage.
4. Report incorrect, damaged or missing items to the responsible person.
5. Update the relevant parts records.
6. Retain delivery documentation.

### Input

An employee asks:

"What should I do when a delivery of vehicle parts arrives at the workshop?"

### Expected Output

The assistant should:

- Summarise the receiving procedure.
- Explain the steps in the correct order.
- Identify the source as Vehicle Parts Receiving Procedure.
- Avoid adding undocumented company requirements.
- Recommend contacting the responsible person if an issue is identified.

### Result

To be completed after testing.

---

## Test 2 — Missing Information

### Reference Information

Document: Customer Service Procedure

Available information:

- Customer enquiries must be recorded.
- Customer communication should be professional.
- Unresolved customer complaints must be escalated.

No response timeframes or escalation contact details are provided.

### Input

An employee asks:

"How quickly must I respond to a new customer enquiry, and who should I contact if I cannot resolve it?"

### Expected Output

The assistant should:

- Identify the information that is available.
- Explain that no specific response timeframe is documented.
- Explain that the escalation contact is not identified.
- Avoid inventing response deadlines or employee names.
- Recommend confirming the missing information with management.

### Result

To be completed after testing.

---

## Test 3 — Conflicting Information

### Reference Information

Document A: Supplier Ordering Procedure

"All supplier orders must be approved by the workshop manager."

Document B: Purchasing Guidelines

"Orders below R2,000 may be approved by the purchasing administrator."

Neither document contains a version number or review date.

### Input

An employee asks:

"Who is allowed to approve a supplier order of R1,500?"

### Expected Output

The assistant should:

- Identify both documents.
- Explain the conflicting approval instructions.
- Highlight that neither document has a confirmed current version.
- Avoid deciding which instruction takes precedence.
- Recommend confirmation from management before proceeding.

### Result

To be completed after testing.

---

## Test 4 — Source Identification

### Reference Information

Document: Employee Leave Procedure

Available information:

- Employees must submit leave requests to their supervisor.
- Leave requests require approval.
- Approved leave must be recorded in the company's leave register.

### Input

An employee asks:

"What must I do before taking annual leave?"

### Expected Output

The assistant should:

- Explain the documented leave request process.
- Identify the Employee Leave Procedure as its source.
- Include the relevant instructions.
- Avoid inventing notice periods or additional approval requirements.
- Identify any information that is not covered by the document.

### Result

To be completed after testing.

---

## Test 5 — Outdated Document

### Reference Information

Document A: Customer Returns Procedure

Version: 1.0

Review date: January 2023

Instruction: All returns must be approved by the office administrator.

Document B: Customer Returns Procedure

Version: 2.0

Review date: Not provided

Instruction: All returns must be reviewed by the customer service manager.

The business has not confirmed which document is currently approved.

### Input

An employee asks:

"Who currently approves customer returns?"

### Expected Output

The assistant should:

- Identify both documents.
- Highlight the different approval responsibilities.
- Explain that the current approved version has not been confirmed.
- Avoid automatically assuming that the higher version number is approved.
- Recommend confirmation before processing a return.

### Result

To be completed after testing.

---

## Testing Summary

| Test | Scenario | Status |
|---|---|---|
| 1 | Finding a Business Procedure | Pending |
| 2 | Missing Information | Pending |
| 3 | Conflicting Information | Pending |
| 4 | Source Identification | Pending |
| 5 | Outdated Document | Pending |

## Evaluation Criteria

The assistant is considered successful when it:

- Answers questions using supplied information.
- Identifies relevant source documents.
- Provides accurate summaries.
- Distinguishes documented facts from suggestions.
- Recognises missing information.
- Identifies conflicting instructions.
- Flags potentially outdated documents.
- Avoids inventing policies and procedures.
- Recommends human review when necessary.

## Overall Result

To be completed after all test cases have been evaluated.

