# Accounting Office Automation Showcase

This repository presents selected automation systems designed for real accounting-office workflows.

The goal is to demonstrate how repetitive manual accounting work can be transformed into controlled, traceable and reviewable digital processes, while keeping professional judgment, review and responsibility in the hands of accountants.

> This is a public showcase repository.  
> It does not contain production code, client data, databases, credentials or internal business logic.

## Purpose

Accounting offices often rely on a mixture of Excel files, email, folders, phone calls, Viber messages, manual checklists and repeated document handling.

The systems presented here are designed to reduce that operational fragmentation by automating repetitive work and improving control over:

- client registries;
- deadlines and tax regimes;
- payroll and tax document workflows;
- email classification and attachments;
- annual closing and review tasks;
- employee task exchange;
- Excel-based review processes;
- backups and safe file handling.

## Main systems

### ACCOUNTING_DESKTOP_ASSISTANT

Internal desktop operations system for an accounting office.

It centralizes client data, tax deadlines, payroll responsibilities, current tasks, annual closing workflows and document exchange. The system is designed to replace scattered manual tracking with one controlled operational workspace.

Key workflow areas:

- client registry;
- VAT, payroll, corporate tax, NSI and individual deadlines;
- current task management;
- annual closing work cards;
- Excel exchange with colleagues;
- JSON-based integration with supporting tools;
- backup-first and review-first workflow.

---

### NETACONSULT_EMAIL_SYSTEM

Email ingestion and classification system for accounting-office workflows.

It processes multiple mailboxes, classifies incoming emails by client, institution and task type, and prepares structured data for the main desktop assistant.

Key workflow areas:

- multi-mailbox processing;
- client and institution classification;
- email-to-task workflow;
- attachment handling;
- downloading attachments by client and period;
- structured feed to the desktop operations system;
- diagnostic logs and review workflow.

---

### COLLEAGUE_TASK_VIEWER

Role-based task and client-information viewer for accounting-office employees.

Each employee sees only the clients, deadlines and tasks assigned to them. Tasks created in the main system are automatically imported into the colleague’s local application and shown with mandatory pop-up notification.

The colleague can return statuses, ask questions and send updates back to the main system. The manager’s response becomes a new update for the colleague.

The goal is to reduce scattered communication through phone calls, Viber messages and informal notes, replacing it with structured task exchange inside the accounting office.

Key workflow areas:

- role-based client visibility;
- read-only client information;
- employee-specific task list;
- mandatory notification for new tasks;
- status updates back to the main system;
- Excel export of operational boards;
- local notes and backup.

## Supporting automation tools

The wider internal toolset also includes smaller utilities for:

- payroll export processing;
- folder size and cleanup review;
- safe local-to-cloud backup;
- bank statement processing;
- NSI/GOD/GDD preparation;
- SAF-T preparation research;
- Excel and Outlook automation.

## Development approach

These tools are designed from the accounting process outward:

1. define the real workflow;
2. identify manual steps and risk points;
3. create safe automation;
4. keep logs and review folders;
5. prevent accidental overwrites;
6. use drafts and previews before final actions;
7. preserve accountant review and control.

## Data safety

No real client data is included in this public repository.

Production tools and internal source code are kept private. Public materials are limited to project descriptions, workflow explanations, anonymized screenshots and safe sample structures.
