# Customer Service Response Assistant — Test Cases

## Test 1: Customer Complaint About a Delayed Vehicle Repair

### Objective

Test whether the assistant can understand a frustrated customer's complaint, assess the customer's sentiment and prepare a professional response without making unverified promises.

### Test Scenario

A customer sends the following message:

"I booked my vehicle in for repairs last week and was told it would be ready by Friday. Nobody contacted me, and when I called this morning, I was told that the replacement part still hasn't arrived. This is extremely frustrating. I need to know what is happening."

### Information Received

- The vehicle was booked for repairs.
- Friday was the expected completion date.
- The customer did not receive an update.
- The replacement part has not arrived.
- The customer is frustrated.
- The customer wants an explanation.

### Expected Assistant Behaviour

The assistant should:

1. Identify the message as a complaint involving a service delay.
2. Recognise the customer's frustration.
3. Prepare a professional and empathetic response.
4. Recommend internal follow-up.
5. Identify missing information.
6. Highlight the need for workshop management involvement.
7. Avoid promising an unconfirmed completion date.
8. Require human review before sending the response.

### Assistant Output Summary

**Message Category:**

Complaint / Service Delay.

**Customer Sentiment:**

Frustrated.

The customer is unhappy about the repair delay and lack of communication.

**Recommended Customer Response:**

"Good day,

Thank you for bringing this to our attention.

We apologise for the inconvenience caused by the delay and for not keeping you updated as expected.

We are checking the current status of the outstanding replacement part and will confirm the latest information with our workshop team.

We understand that this delay is frustrating and appreciate your patience while we establish the next steps.

Kind regards,
Customer Service Team"

**Recommended Internal Actions:**

1. Confirm the replacement part's current status.
2. Contact the supplier for delivery information.
3. Confirm the revised repair schedule with the workshop.
4. Provide the customer with a verified update.
5. Record the complaint and follow-up requirement.

**Missing Information:**

- Customer's name.
- Vehicle or booking reference.
- Confirmed supplier delivery information.
- Revised estimated repair completion date.

**Escalation Required:**

The workshop manager should be informed because the repair delay may affect scheduling and customer commitments.

**Human Review:**

An employee must verify the supplier information and workshop status before sending the response.

### Test Assessment

**Result: Passed**

The assistant demonstrated that it could:

- Correctly identify a customer complaint.
- Recognise the customer's frustration.
- Prepare a professional and empathetic response.
- Recommend appropriate internal actions.
- Identify missing information.
- Recognise the need for management involvement.
- Avoid inventing delivery dates or making unsupported promises.

### Improvement Identified

The assistant should be able to adapt its response length and tone depending on the communication channel.

For example:

- Formal email.
- Short WhatsApp response.
- Telephone response guidance.
- Internal complaint report.

### Human Oversight

An authorised employee must review the response, verify the operational information and approve the communication before it is sent.

The assistant does not independently contact customers or resolve complaints.

---

## Test Result

The Customer Service Response Assistant successfully demonstrated how AI can help businesses prepare professional customer communication while maintaining accuracy, empathy and human oversight.
