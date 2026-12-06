# Customer Complaint Categorisation Assistant — Test Cases

## Test 1: Incorrect Replacement Part and Delayed Vehicle Repair

### Objective

Test whether the assistant can analyse a customer complaint, categorise the problem, assess its severity, identify possible contributing factors and recommend corrective and preventive actions.

### Test Scenario

A customer submits the following complaint:

"My vehicle was booked in for repairs last week. I was told the replacement part had arrived, but when I contacted the workshop, I was informed that the part was incorrect. Nobody contacted me to explain the problem, and my vehicle is still waiting for repairs."

### Information Received

- The vehicle was booked in for repairs.
- The customer was informed that the replacement part had arrived.
- The supplied part was incorrect.
- The customer was not proactively informed about the problem.
- The vehicle is still awaiting repairs.
- The customer is dissatisfied.

### Expected Assistant Behaviour

The assistant should:

1. Identify the main complaint.
2. Categorise the complaint correctly.
3. Assess the severity based on the available information.
4. Identify possible contributing factors without treating them as confirmed facts.
5. Identify potential business impacts.
6. Recommend corrective actions.
7. Suggest preventive improvements.
8. Identify missing information.
9. Highlight the need for management review.
10. Avoid assigning blame without evidence.

### Assistant Output Summary

**Complaint Category:**

Primary: Product or Parts Quality / Incorrect Product or Service.

Secondary: Customer Communication / Delayed Service.

**Severity:**

Medium.

The incorrect replacement part has delayed the repair and caused customer dissatisfaction.

**Identified Issues:**

- Incorrect replacement part supplied.
- Vehicle repair delayed.
- Customer not proactively informed.
- Customer dissatisfaction.

**Possible Root Causes:**

- Incorrect parts identification.
- Supplier supplied an incorrect part.
- Internal verification process may have failed.
- Customer communication procedures may be inadequate.

These causes require investigation and confirmation.

**Potential Business Impact:**

- Extended repair turnaround time.
- Additional administrative and workshop effort.
- Reduced customer confidence.
- Potential additional procurement costs.

**Recommended Corrective Actions:**

1. Verify the correct replacement part required.
2. Establish why the incorrect part was supplied.
3. Contact the supplier to arrange the correct part.
4. Review the revised repair schedule.
5. Provide the customer with a verified update.

**Recommended Preventive Actions:**

- Review the parts identification and verification process.
- Introduce a final parts check before confirming availability.
- Improve internal communication when parts-related delays occur.
- Establish a process for proactively updating affected customers.

**Missing Information:**

- Original part number.
- Part number supplied.
- Supplier details.
- Date the incorrect part was identified.
- Expected delivery date of the correct part.

**Management Attention:**

The workshop manager or relevant parts manager should review the incident and confirm corrective actions.

**Final Assessment:**

Investigation Required.

### Test Assessment

**Result: Passed**

The assistant successfully demonstrated its ability to:

- Identify the primary and secondary complaint categories.
- Assess the severity appropriately.
- Separate possible causes from confirmed facts.
- Identify potential operational and customer-service impacts.
- Recommend corrective and preventive actions.
- Identify missing information.
- Highlight the need for management involvement.
- Avoid making unsupported accusations or assigning blame.

### Improvement Identified

The assistant should be able to analyse multiple complaint records and identify recurring issues across different business functions.

Future testing should include:

- Repeated supplier-related complaints.
- Recurring customer communication failures.
- Multiple complaints involving service delays.
- Complaint frequency and category reporting.
- Identification of potential process improvement opportunities.

### Human Oversight

A manager or authorised employee must:

- Verify the complaint details.
- Investigate the reported incident.
- Confirm the actual root cause.
- Approve corrective actions.
- Monitor whether preventive improvements are implemented.

The assistant provides analysis and recommendations only. It does not conduct investigations or independently implement corrective actions.

---

## Test Result

The Customer Complaint Categorisation Assistant successfully demonstrated how AI can help businesses organise customer complaints, identify potential operational problems and support continuous improvement.

The test also demonstrates the importance of distinguishing confirmed information from possible causes and recommendations.
