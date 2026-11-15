# Tasky Projects – SharePoint List Schema

## Overview

**List Name:** Tasky Projects  
**Platform:** SharePoint Online  
**Purpose:** Store project-level information used by the Tasky Canvas App.  
**Schema Status:** Pending physical configuration verification

## Column Definitions

| Display Name | Internal Name | Data Type | Required |
|---|---|---|---|
| ID | ID | System-generated ID | System |
| Project Name | To verify | To verify | To verify |
| Description | To verify | To verify | To verify |
| Start Date | To verify | To verify | To verify |
| Due Date | To verify | To verify | To verify |
| Status | To verify | To verify | To verify |
| Progress | To verify | To verify | To verify |
| Budget | To verify | To verify | To verify |

## Project Status Values

The sample project data uses these values:

- Planning
- In Progress
- On Hold
- Completed

Confirm that these match the actual SharePoint Choice configuration.

## Example Project Records

| Project | Status | Progress | Budget |
|---|---|---|---|
| Website Redesign | In Progress | 45% | $200,000 |
| CRM Implementation | Planning | 10% | $500,000 |
| Employee Portal | Completed | 100% | $100,000 |
| Inventory Management | On Hold | 20% | $700,000 |

## Validation Rules

Proposed rules:

1. Project name must not be blank.
2. Due date must be on or after the start date.
3. Progress must be between 0 and 100.
4. Budget must not be negative.
5. Status must use an approved value.

## Implementation Notes

- Confirm whether Project Name uses SharePoint's default `Title` column.
- Record actual internal column names.
- Verify how Progress is stored and displayed.
- Confirm whether Budget is Currency or Number.
- Document which validations are enforced by SharePoint versus Power Apps.