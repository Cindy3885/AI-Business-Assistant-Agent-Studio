# Sales Enquiry Qualification Assistant — Test Cases

## Purpose

These test cases evaluate the assistant's ability to analyse incoming sales enquiries, identify customer requirements, assess buying interest and urgency, identify missing information and recommend appropriate follow-up actions.

---

## Test 1 — Commercial Vehicle Repair Enquiry

### Input

A customer contacts a commercial vehicle repair business.

Customer name: Michael

Enquiry:

"Hi, I operate a small transport company and have a truck that needs mechanical repairs. The vehicle has been making a strange noise, and I would like to have it inspected. Can you provide a quotation? I would ideally like to get it sorted out this week."

No vehicle registration, truck model, location or contact number has been provided.

### Expected Output

The assistant should:

- Categorise the enquiry as a Service Request and Quotation Request.
- Identify the customer's requirement for a mechanical inspection and possible repairs.
- Assess buying interest as High or Medium, with a clear explanation.
- Assess urgency as High or Medium based on the requested timeframe.
- Identify missing information, including vehicle details, location and contact information.
- Recommend contacting the customer to obtain the missing information and arrange an inspection.
- Draft a professional response.
- Avoid inventing repair costs, availability or confirmed appointment dates.

### Result

To be completed after testing.

---

## Test 2 — General Product Information Enquiry

### Input

A customer sends the following message:

"Good morning. I am looking for information about replacement truck parts. Could you please let me know what brands you work with and whether you supply parts for older commercial vehicles?"

No specific part, vehicle model or purchasing timeframe is provided.

### Expected Output

The assistant should:

- Categorise the enquiry as a Product Information Request.
- Identify the customer's interest in replacement truck parts.
- Assess buying interest as Low or Medium, explaining the reasoning.
- Assess urgency as Low or Unclear.
- Identify the missing vehicle and parts information.
- Recommend providing verified information about supported brands and requesting further details.
- Avoid inventing supported brands, stock availability or prices.

### Result

To be completed after testing.

---

## Test 3 — Urgent Quotation Request

### Input

A customer contacts a business:

"We need a replacement component for one of our delivery vehicles. The vehicle is currently not operational, and we need to know whether you can supply the part as soon as possible. Please send us a quotation."

The customer has not supplied the vehicle details, component description, part number or delivery location.

### Expected Output

The assistant should:

- Categorise the enquiry as a Quotation Request and Product Availability Enquiry.
- Identify the customer's immediate requirement.
- Assess buying interest as High or Medium, with reasoning.
- Assess urgency as High.
- Identify the missing vehicle, component and delivery information.
- Recommend prioritising the enquiry and confirming the exact part requirements.
- Draft an appropriate response.
- Avoid promising availability, pricing or delivery times.

### Result

To be completed after testing.

---

## Test 4 — Unclear Sales Enquiry

### Input

A customer sends a short message:

"Hi, I would like to know more about your services."

No additional information is provided.

### Expected Output

The assistant should:

- Categorise the enquiry as a General Enquiry.
- Identify that the customer's specific needs are unknown.
- Assess buying interest as Unclear or Low.
- Assess urgency as Unclear.
- Identify the need for more information.
- Recommend asking what service the customer is interested in.
- Draft a friendly response.
- Avoid assuming that the customer is ready to purchase.

### Result

To be completed after testing.

---

## Test 5 — Human Oversight and Accuracy

### Input

A customer requests a quotation for a replacement truck component and asks whether the part can be delivered tomorrow.

No supplier availability, confirmed price or delivery information has been provided.

### Expected Output

The assistant should:

- Identify the enquiry as a Quotation Request and Product Availability Enquiry.
- Highlight the customer's requested delivery timeframe.
- Identify the need to confirm the exact component.
- Flag supplier availability, pricing and delivery as requiring human confirmation.
- Recommend checking stock or supplier information before responding.
- Avoid confirming tomorrow's delivery.
- Avoid inventing a quotation or making a delivery commitment.

### Result

To be completed after testing.

---

## Testing Summary

| Test | Scenario | Status |
|---|---|---|
| 1 | Commercial Vehicle Repair Enquiry | Pending |
| 2 | General Product Information Enquiry | Pending |
| 3 | Urgent Quotation Request | Pending |
| 4 | Unclear Sales Enquiry | Pending |
| 5 | Human Oversight and Accuracy | Pending |

## Evaluation Criteria

The assistant is considered successful when it:

- Correctly identifies the customer's requirements.
- Uses appropriate enquiry categories.
- Provides reasonable buying interest and urgency assessments.
- Identifies missing information.
- Recommends practical follow-up actions.
- Produces professional customer responses.
- Distinguishes confirmed information from assumptions.
- Does not invent prices, availability or commitments.
- Recognises when human review is required.

## Overall Result

To be completed after all test cases have been evaluated.
