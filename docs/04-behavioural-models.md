# 04. Behavioural Models

## A. Activity diagram: Generate satisfaction rating report

![Activity diagram](../images/activity-diagram-satisfaction-report.png)

The report is produced by the system: it checks whether completed jobs exist for the period, collects them, calculates the average satisfaction rating, groups results by week and sends the report to management. If no jobs were completed, it logs a message instead.

**Improvements:** remove the Customer "leave rating" action (it belongs to another use case); show the schedule trigger (a temporal event) and a management or administrator lane; merge the two overlapping "group by week" steps; use a bullseye end node; add a title and legend.

## B. System sequence diagram: Provide feedback

![System sequence diagram](../images/system-sequence-diagram-provide-feedback.png)

The customer selects the feedback option, the system returns completed jobs, the customer enters a rating and review, and submits the feedback.

**Improvements:** correct the message names ("ratetingFrom1To5Star"); replace the "more customers" loop with a customer-selects-one-job step; show that only the customer who booked the job may review; show parameters on messages and a confirmation reply; add a title and legend.

## C. State machine diagram: Catering Job

![State machine diagram](../images/state-machine-catering-job.png)

States: Request Open → Decision Pending (quote submitted) → Job Hired (caterer selected) → Job completed (service delivered) → Feedback provided → archived. Exits: Request Closed (no quotes in 48 hours) and Job cancelled (customer cancels before or after hiring).

**Improvements:** add guard conditions and actions to transitions (for example [no quote within 48 hours] / notify customer); add the "all quotes unsuccessful" transition; fix "NoQuotesubmited"; clarify whether cancelling after hiring is allowed; add a title and legend.
