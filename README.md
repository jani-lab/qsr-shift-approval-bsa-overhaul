# qsr-shift-approval-bsa-overhaul
# Quick-Service Shift-Approval & Labor Compliance Overhaul

A Business Systems Analysis (BSA) case study redesigning manual, text-based restaurant shift swaps into an automated, rules-driven scheduling and overtime-control workflow.

## Business Problem
Ad-hoc shift swaps managed via group texts and manual roster checks lead to unapproved overtime spikes, minor-labor compliance risks, and delayed manager approvals during peak service hours.

## Deliverable Included
* **`BRD_Shift_Approval_Overhaul.pdf`** — Complete Business Requirements Document covering root-cause analysis, functional system requirements (`FR-01` through `FR-04`), and target operational KPIs.

## Process Redesign: As-Is vs. To-Be Workflow
```mermaid
flowchart LR
    A[Crew Submits Swap in App] --> B{FR-01: Station Certified?}
    B -- No --> C[Auto-Reject: Missing Certification]
    B -- Yes --> D{FR-02: Weekly Hours <= 40 & Labor Compliant?}
    D -- No --> E[Escalate to GM for Overtime Override]
    D -- Yes --> F[FR-03: Auto-Approve & Update POS Roster]
    F --> G[FR-04: Log Audit Trail & Notify Crew]
```
### As-Is Process (Manual Bottleneck)
```mermaid
flowchart LR
    A[Crew Requests Shift Swap via Text] --> B[Manager Checks Roster Manually]
    B --> C{Manager Available?}
    C -- No (Delayed Hours) --> D[Peak Rush Understaffed]
    C -- Yes --> E[Manual Hour Calculation]
    E --> F[High Risk of Unapproved Overtime & Unlogged Edits]
