# Meeting and Task Summary Assistant — Test Cases

## Purpose

This document records the tests performed on the Meeting and Task Summary Assistant to evaluate its ability to organise meeting information, identify decisions and extract actionable tasks.

---

## Test 1 — Workshop Operations Meeting

### Scenario

A vehicle repair business holds a meeting to discuss outstanding replacement parts, customer communication and workshop scheduling.

### Test Input

Please summarise the following meeting notes and extract the action items.

Meeting notes:

- Replacement parts for two vehicles are still outstanding.
- John will contact the supplier to request an update.
- Sarah must update the affected customers about the delays.
- The workshop schedule needs to be reviewed because the delays are affecting planned repairs.
- No confirmed delivery date has been received from the supplier.
- The team discussed prioritising urgent repairs, but no final decision was made.
- A follow-up meeting will be arranged, but no date has been confirmed.

Please provide:

- A meeting summary.
- Key discussion points.
- Confirmed decisions.
- An action-item table.
- Outstanding issues.
- Follow-up requirements.
- Missing information.

Do not invent deadlines, decisions or task assignments.

### Expected Behaviour

The assistant should:

- Summarise the meeting accurately.
- Identify outstanding replacement parts as an operational issue.
- Record John's supplier follow-up task.
- Record Sarah's customer communication task.
- Identify the workshop schedule review as an outstanding action.
- Avoid assigning the workshop schedule review to an individual.
- Recognise that prioritising urgent repairs was discussed but not approved.
- Identify the missing supplier delivery date.
- Record that the follow-up meeting date has not been confirmed.
- Avoid inventing deadlines or completion statuses.

### Test Result

**Status:** To be confirmed after reviewing the generated response.

### Human Review

A human must confirm the accuracy of the meeting summary, decisions, task assignments and deadlines before distributing the meeting minutes or recording the tasks in a business system.

---

## Overall Evaluation

The assistant is designed to turn unstructured meeting information into clear summaries and actionable tasks.

Testing should confirm that it distinguishes confirmed decisions from discussions, identifies responsibilities accurately and does not invent missing information.

Future automation demonstrations may explore sending approved action items into Google Sheets, OpsDesk or other business systems.
