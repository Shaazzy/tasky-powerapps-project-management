# Tasky – SharePoint Data Model

**Project:** Tasky – Project & Task Management Application  
**Document Version:** 1.0  
**Status:** Draft – Schema Verification Pending  
**Data Platform:** SharePoint Online

---

## 1. Purpose

This document describes the logical data model used by the Tasky Project & Task Management Application.

It covers the SharePoint lists, expected columns, project-task relationship, data validation rules, sample records, and Power Apps integration considerations.

The physical SharePoint schema, including internal column names and exact data types, must be verified against the deployed lists.

## 2. Data Model Overview

Tasky uses two primary SharePoint lists:

1. **Tasky Projects** – Stores project-level information.
2. **Tasky Tasks** – Stores tasks associated with projects.

The intended relationship is one-to-many: one project can contain multiple tasks.

## 3. Entity Relationship Diagram

```mermaid
erDiagram
    PROJECTS ||--o{ TASKS : contains

    PROJECTS {
        int ID PK
        string ProjectName
        string Description
        date StartDate
        date DueDate
        string Status
        number Progress
        number Budget
    }

    TASKS {
        int ID PK
        string TaskTitle
        string Description
        int ProjectReference
        date StartDate
        date DueDate
        string Status
    }
```

**Note:** `ProjectReference` represents the logical project association. It is not a confirmed SharePoint internal column name.

## 4. Tasky Projects List

### 4.1 Purpose

The Tasky Projects list maintains information about projects tracked in the application.

### 4.2 Logical Data Dictionary

| Column | Expected SharePoint Type | Description |
|---|---|---|
| ID | Number (system-generated) | Unique SharePoint item identifier |
| Project Name | Single line of text | Project name |
| Description | Multiple lines of text | Project summary |
| Start Date | Date and Time | Planned start date |
| Due Date | Date and Time | Planned completion date |
| Status | Choice | Project lifecycle status |
| Progress | Number | Project completion percentage |
| Budget | Currency or Number | Planned project budget |

The types above are expected types, not verified physical schema details.

### 4.3 Project Status Values

The sample project records use the following statuses:

- Planning
- In Progress
- On Hold
- Completed

The configured SharePoint Choice values should be verified before finalizing the schema.

### 4.4 Sample Project Records

The following records were previously used when discussing the Tasky application.

| Project | Start Date | Due Date | Status | Progress | Budget |
|---|---|---|---|---|---|
| Website Redesign | 2026-07-10 | 2026-10-02 | In Progress | 45% | $200,000 |
| CRM Implementation | 2026-07-10 | 2026-11-13 | Planning | 10% | $500,000 |
| Employee Portal | 2026-03-06 | 2026-06-22 | Completed | 100% | $100,000 |
| Inventory Management | 2026-07-10 | 2026-12-25 | On Hold | 20% | $700,000 |

These are example records, not live status confirmations.

## 5. Tasky Tasks List

### 5.1 Purpose

The Tasky Tasks list maintains individual work items associated with projects.

### 5.2 Logical Data Dictionary

| Column | Expected SharePoint Type | Description |
|---|---|---|
| ID | Number (system-generated) | Unique SharePoint task identifier |
| Task Title | Single line of text | Task name |
| Description | Multiple lines of text | Task details |
| Project | Lookup or other reference type | Associated project |
| Start Date | Date and Time | Planned task start date |
| Due Date | Date and Time | Planned task completion date |
| Status | Choice | Task workflow stage |

The Project column type must be verified in SharePoint.

### 5.3 Task Status Values

The Kanban workflow uses:

- To Do
- In Progress
- Ready for QA
- Completed

### 5.4 Sample Task Records

| Task | Project | Start Date | Due Date | Status |
|---|---|---|---|---|
| Gather Requirements | Employee Portal | 2026-03-06 | 2026-03-13 | Completed |
| Employee Directory | Employee Portal | 2026-03-16 | 2026-04-10 | Completed |
| Build Login | Employee Portal | 2026-04-13 | 2026-05-08 | Completed |
| Leave Request Form | Employee Portal | 2026-05-11 | 2026-05-29 | Completed |
| Design Home Page | Website Redesign | 2026-07-10 | 2026-07-24 | In Progress |
| Build Navigation Menu | Website Redesign | 2026-07-27 | 2026-08-07 | To Do |
| QA Testing | Website Redesign | 2026-09-14 | 2026-09-25 | Ready for QA |
| Configure CRM Environment | CRM Implementation | 2026-07-10 | 2026-07-31 | To Do |
| Import Customer Data | CRM Implementation | 2026-08-03 | 2026-08-28 | To Do |
| Create Sales Dashboard | CRM Implementation | 2026-09-07 | 2026-09-25 | To Do |
| Meet Stakeholders | Inventory Management | 2026-07-10 | 2026-07-17 | Completed |
| Review Legacy Systems | Inventory Management | 2026-07-20 | 2026-08-07 | In Progress |

Task dates and some statuses were suggested as portfolio sample data. They should not be presented as confirmed production records.

## 6. Project-Task Relationship

### 6.1 Relationship Type

**One-to-Many**

- One project can contain multiple tasks.
- Each task should be associated with one valid project.

### 6.2 Recommended SharePoint Implementation

A SharePoint Lookup column is a suitable way to associate tasks with projects.

Recommended configuration:

| Property | Recommended Value |
|---|---|
| Source List | Tasky Projects |
| Destination List | Tasky Tasks |
| Column | Project |
| Column Type | Lookup |
| Lookup Source | Tasky Projects |
| Display Field | Project name/title |
| Multiple Values | No |

This configuration is a recommendation and must not be assumed to match the existing list.

### 6.3 Relationship Integrity

The application should validate that:

- A task references an existing project.
- Required project references are populated.
- Project deletion does not unintentionally orphan task records.
- Project and task dates remain logically consistent.

## 7. Data Validation Rules

| Rule ID | Field | Proposed Validation |
|---|---|---|
| DV-001 | Project Name | Required |
| DV-002 | Project Start/Due Date | Due date must not precede start date |
| DV-003 | Progress | Value between 0 and 100 |
| DV-004 | Budget | Value greater than or equal to zero |
| DV-005 | Task Title | Required |
| DV-006 | Task Project | Must reference a valid project |
| DV-007 | Task Start/Due Date | Due date must not precede start date |
| DV-008 | Task Status | Must match a configured workflow value |

These are proposed rules. Enforcement in SharePoint and Power Apps requires verification.

## 8. Power Apps Integration

Power Apps connects to the SharePoint lists through the SharePoint connector.

The intended application behavior includes:

- Retrieving project records.
- Displaying task records.
- Organizing tasks by workflow status.
- Displaying project and task dates.
- Supporting future record creation and updates.

### 8.1 Example Power Fx Formula

If the data source is named `'Tasky Projects'`, a gallery can retrieve its records using:

```powerfx
'Tasky Projects'
```

### 8.2 Example Status Filter

If the Tasky Tasks Status column is a single-select SharePoint Choice column:

```powerfx
Filter(
    'Tasky Tasks',
    Status.Value = "In Progress"
)
```

The formula must be adjusted if the actual SharePoint schema or data source names differ.

### 8.3 Example Project Lookup Filter

If the Project column is a single-value SharePoint Lookup column:

```powerfx
Filter(
    'Tasky Tasks',
    Project.Id = galProjects.Selected.ID
)
```

This example assumes a gallery named `galProjects` and a SharePoint Lookup column named `Project`. Verify both before implementation.

## 9. SharePoint System Columns

SharePoint automatically maintains metadata such as:

- ID
- Created
- Modified
- Created By
- Modified By

These fields can support auditing, record identification, and troubleshooting.

## 10. Data Quality Considerations

### Date Consistency

Project and task dates should be reviewed for chronological consistency.

### Status Accuracy

Statuses should reflect the current state of work. For example, a project with a past due date may require an overdue indicator or status review.

### Referential Integrity

Task records should remain associated with valid project records.

### Data Completeness

Required fields should be populated before records are saved.

## 11. SharePoint and Power Apps Performance Considerations

The following should be considered as the application grows:

- SharePoint delegation support for Power Fx expressions.
- Indexed SharePoint columns for frequently filtered fields.
- SharePoint list view threshold behavior.
- Lookup column usage.
- Efficient gallery queries.
- Avoiding unnecessary data retrieval.

Power Fx expressions should be evaluated for delegation warnings against the actual data source.



---