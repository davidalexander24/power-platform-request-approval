# Internal Request & Approval App (Microsoft Power Platform)

A low-code internal request-and-approval system built end to end on the Microsoft Power Platform. An employee submits a request through a Power Apps form, the record lands in Dataverse, and a Power Automate flow either auto-approves it (under a spending threshold) or routes it to a manager for approval, then writes the decision back to the record and emails the requester.

Built as a proof-of-concept to demonstrate internal-process digitization and workflow automation on the Power Platform stack (Power Apps + Dataverse + Power Automate).

## Architecture

```mermaid
flowchart TD
    A[User submits request<br/>Power Apps canvas form] --> B[(Dataverse<br/>Request table)]
    B -->|New row added| C{Amount under 100,000?}
    C -->|Yes| D[Auto-approve<br/>Status = Approved]
    C -->|No| E[Start and wait for approval<br/>routed to Manager Email]
    E --> F{Outcome}
    F -->|Approve| G[Status = Approved]
    F -->|Reject| H[Status = Rejected]
    D --> I[Email the requester<br/>Office 365 Outlook]
    G --> I
    H --> I
```

## Tech stack

| Layer | Technology |
|---|---|
| UI | **Power Apps** canvas app (submission form + request gallery) |
| Data store | **Microsoft Dataverse** (table: `Request`) |
| Automation | **Power Automate** automated cloud flow |
| Approvals | **Approvals** connector (`Start and wait for an approval`) |
| Notifications | **Office 365 Outlook** connector (`Send an email (V2)`) |
| Packaging | Unmanaged **Solution** with **connection references** (ALM) |

## Data model (Dataverse table `Request`)

| Column | Type | Notes |
|---|---|---|
| Title | Text (primary) | Short request title |
| Request Type | Choice | IT Asset / Leave / Reimbursement |
| Description | Multiline text | |
| Amount | Currency | Drives the auto-approve threshold |
| Requester Email | Email | Notified of the decision |
| Manager Email | Email | Approver for above-threshold requests |
| Status | Choice | Pending (default) / Approved / Rejected |
| Decision Comment | Text | Audit note (auto-approved / approver comment) |

## Screenshots

| View | Preview |
|---|---|
| Submission form | ![Submission form](docs/app-form.png) |
| Request list with status | ![Request list](docs/app-list.png) |
| Power Automate flow | ![Flow](docs/flow.png) |
| Approval card | ![Approval](docs/approval.png) |
| Decision email | ![Email](docs/email.png) |


## Features

- **Submission form** - Power Apps canvas app to create and view requests, with status shown per record.
- **Centralized data** - all requests stored in a typed Dataverse table.
- **Automated approval routing** - the flow triggers on each new request and sends an approve/reject task to the manager.
- **Conditional auto-approval** - requests under a configurable amount threshold are approved automatically and skip manager review.
- **Decision write-back** - the flow updates each request's status (Approved / Rejected) and records the decision.
- **Email notification** - the requester is emailed the outcome.
- **Solution packaging (ALM)** - shipped as an unmanaged solution with connection references so it deploys cleanly across environments.

## Flow logic

1. **Trigger** - Dataverse, "When a row is added" on `Request`.
2. **Threshold check** - `Amount < 100000`?
   - **Yes (small request):** update `Status = Approved`, set a `Decision Comment`, email the requester, then **Terminate** (no human needed).
   - **No (larger request):** continue to a human approval.
3. **Approval** - `Start and wait for an approval` (Approve/Reject), assigned to the request's `Manager Email`.
4. **Decision** - condition on the approval `Outcome`:
   - Approved -> update `Status = Approved`.
   - Rejected -> update `Status = Rejected`.
5. **Notify** - email the requester the decision.

## Design decisions

- **Dataverse over a SharePoint list** - the proper Power Platform data layer (typed columns, choices, relationships) and what enterprise teams actually use; it makes the row-added trigger and write-back clean.
- **Conditional auto-approve** - low-value requests skip the human step entirely; only requests over the threshold consume a manager's attention. This encodes a real business rule rather than approving everything.
- **Approvals connector over a manual status flip** - models the genuine request -> human decision -> state change -> notification pattern, and integrates with Outlook and the Teams Approvals app out of the box.
- **Packaged as a solution with connection references** - makes the app, table, and flow a single deployable unit that can be moved between environments (dev -> test -> prod), the standard Power Platform ALM practice.

## Limitations (this is a proof-of-concept)

- Runs in a single developer environment / tenant; threshold (`100000`) is hardcoded.
- Single approver (assigned to the requester's own email for demo testing).
- The service-generated approval-request email depends on tenant policy; approvals are actioned in the Power Automate Approvals center / Teams Approvals app.

## Possible next steps

- Amount- or type-based routing to different approvers, and multi-level / escalating approvals.
- Move the threshold into an **environment variable** (no hardcoding).
- A **Power BI** dashboard (requests by status, type, amount) or an in-app summary.
- **Teams adaptive card** approvals.
- An error/retry path ("configure run after") if a status update fails -> notify an admin.

## Deploy

1. Download `RequestApprovalApp_1_0_0_1.zip` (the unmanaged solution).
2. In a target environment: **Solutions -> Import solution** -> select the zip.
3. Update the connection references (Dataverse, Approvals, Office 365 Outlook) to connections in the target environment.
4. Turn on the cloud flow.


## Context

Built by me. The unmanaged solution export (`.zip`) is included in this repo and can be imported into any Power Platform environment.
