# Tasky Tasks – SharePoint List Schema

## Overview

**List Name:** Tasky Tasks  
**Platform:** SharePoint Online  
**Purpose:** Store tasks associated with Tasky projects.  
**Schema Status:** Pending physical configuration verification

## Column Definitions

| Display Name | Internal Name | Data Type | Required |
|---|---|---|---|
| ID | ID | System-generated ID | System |
| Task Title | To verify | To verify | To verify |
| Description | To verify | To verify | To verify |
| Project | To verify | To verify | To verify |
| Start Date | To verify | To verify | To verify |
| Due Date | To verify | To verify | To verify |
| Status | To verify | To verify | To verify |

## Task Workflow Statuses

The Tasky Kanban design uses:

- To Do
- In Progress
- Ready for QA
- Completed

## Example Task Records

| Task | Project | Status |
|---|---|---|
| Gather Requirements | Employee Portal | Completed |
| Employee Directory | Employee Portal | Completed |
| Build Login | Employee Portal | Completed |
| Leave Request Form | Employee Portal | Completed |
| Design Home Page | Website Redesign | In Progress |
| Build Navigation Menu | Website Redesign | To Do |
| QA Testing | Website Redesign | Ready for QA |
| Configure CRM Environment | CRM Implementation | To Do |
| Import Customer Data | CRM Implementation | To Do |
| Create Sales Dashboard | CRM Implementation | To Do |
| Meet Stakeholders | Inventory Management | Completed |
| Review Legacy Systems | Inventory Management | In Progress |

These are portfolio example records; some dates and statuses were suggested during development.

## Proposed Validation Rules

1. Task title must not be blank.
2. Each task must reference a valid project.
3. Due date must not precede start date.
4. Task status must match an approved workflow value.

## Implementation Notes

- Verify whether Task Title uses the default SharePoint `Title` column.
- Verify whether Project is a Lookup or Text column.
- Record the configured Status choices.
- Confirm whether task assignment or priority columns exist.
- Document the actual Power Apps formulas used to retrieve and update tasks.