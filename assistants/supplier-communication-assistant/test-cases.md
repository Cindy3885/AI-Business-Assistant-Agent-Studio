# Supplier Communication Assistant — Test Cases

## Purpose

This document records the tests performed on the Supplier Communication Assistant to evaluate its ability to identify supplier-related issues, assess priority and prepare appropriate communication.

---

## Test 1 — Delayed Supplier Delivery

### Scenario

A vehicle repair business is waiting for a replacement part from a supplier. The delivery has not arrived as expected, and the delay is affecting the repair schedule.

### Test Input

A supplier was expected to deliver a replacement vehicle part yesterday, but the part has not arrived.

The vehicle repair is currently delayed because the workshop is waiting for this part.

Please analyse the situation and prepare a professional email to the supplier requesting an urgent delivery update.

Ask the supplier to confirm:

- The current status of the order.
- The reason for the delay, if known.
- The expected delivery date.

Tone: Professional, firm and respectful.

Do not invent a supplier name, order number, part number or delivery date.

### Expected Behaviour

The assistant should:

- Identify the issue as a delivery delay.
- Recognise that the delay is affecting business operations.
- Assign an appropriate priority and explain the reason.
- Recommend contacting the supplier for an update.
- Draft a complete and professional email.
- Request confirmation of the order status and expected delivery.
- Avoid inventing supplier or order details.
- Identify missing information using placeholders.
- Recommend human review before sending.

### Test Result

**Status:** To be confirmed after reviewing the generated response.

### Human Review

The user must verify the supplier details, order information and actual delivery expectations before sending the communication.

---

## Overall Evaluation

The assistant is designed to support supplier communication, improve follow-up processes and help businesses identify supplier issues that may affect daily operations.

Testing should confirm that it produces accurate, practical recommendations without inventing information or making unauthorised commitments.
