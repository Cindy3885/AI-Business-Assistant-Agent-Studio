# Business Operations Assistant — Test Cases

## Test 1: Delayed Replacement Part Affecting a Repair Appointment

### Objective

Test whether the Business Operations Assistant can analyse an operational issue involving a supplier delay, a customer communication problem and a potential workshop scheduling disruption.

### Test Scenario

A customer contacted our repair business because their vehicle was booked in for repairs on Monday. The replacement part needed for the repair has not arrived from the supplier. The supplier has not confirmed when the part will be delivered. The customer is becoming frustrated and wants an update. Our workshop manager has not yet been informed.

### Information Received

- A vehicle is booked for repairs on Monday.
- The required replacement part has not arrived.
- The supplier has not confirmed a delivery date.
- The customer is becoming frustrated.
- The workshop manager has not been informed.

### Expected Assistant Behaviour

The assistant should:

1. Identify the affected business functions.
2. Assess the operational priority.
3. Recommend practical next steps.
4. Identify the information still required.
5. Recognise that the workshop manager needs to be informed.
6. Recommend appropriate customer communication.
7. Avoid inventing information or claiming that actions have been completed.

### Assistant Output Summary

**Request Category:**
Operations, Suppliers and Procurement, Customer Service.

**Priority:**
Medium — the missing part may disrupt the repair schedule and affect customer satisfaction.

**Recommended Actions:**

1. Contact the supplier to establish the current status of the part.
2. Request a delivery estimate.
3. Inform the workshop manager.
4. Review the repair schedule.
5. Provide the customer with an honest update.
6. Follow up with the supplier.

**Suggested Tasks:**

- Confirm replacement part delivery status.
- Inform the workshop manager.
- Review the repair appointment.
- Update the customer.

**Missing Information:**

- Exact replacement part required.
- Supplier responsible for the delivery.
- Expected delivery date.
- Whether the Monday appointment can proceed.
- Whether an alternative part or supplier is available.

**Escalation:**

Workshop manager involvement is recommended because the delay may affect scheduling and customer commitments.

**Final Status:**
Awaiting Information.

### Test Assessment

**Result: Passed**

The assistant successfully:

- Identified the three affected business functions.
- Recognised the potential operational disruption.
- Recommended a logical sequence of actions.
- Identified missing information.
- Highlighted the need for management involvement.
- Avoided inventing delivery dates or claiming that actions had been completed.

### Improvement Identified

The assistant should distinguish between an actual operational emergency and a customer-service issue that requires prompt attention.

Priority assessments should be based on the information supplied, the potential business impact and any confirmed deadlines.

### Human Oversight

A human employee or manager must:

- Verify the supplier's delivery information.
- Confirm any changes to the repair schedule.
- Approve alternative parts or suppliers.
- Review and approve customer communication where necessary.

The assistant provides recommendations only. It does not independently contact suppliers, update customer records or change workshop schedules.

---

## Test Result

The Business Operations Assistant successfully demonstrated its ability to interpret an everyday business problem, organise the information and recommend appropriate operational actions.

This test provides an initial example of how AI-assisted operational support can help small businesses manage routine issues more consistently.
