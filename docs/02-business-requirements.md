# Tasky – Business Requirements Document (BRD)

**Project:** Tasky – Project & Task Management Application  
**Platform:** Microsoft Power Apps Canvas Apps  
**Data Source:** SharePoint Online  
**Document Version:** 1.0  
**Document Status:** Draft – Implementation Verification Pending

---

## 1. Purpose

This document defines the business requirements, functional requirements, nonfunctional requirements, and acceptance criteria for the Tasky Project & Task Management Application.

The document provides a reference for application development, validation, testing, and future enhancements.

## 2. Business Background

Project teams often rely on multiple tools to manage project activities, task assignments, deadlines, and project status.

Using disconnected spreadsheets and communication channels can make it difficult to maintain consistent project information and monitor task progress.

Tasky is designed to provide a centralized project and task management interface using Microsoft Power Apps and SharePoint Online.

## 3. Business Objectives

| ID | Objective |
|---|---|
| BO-001 | Centralize project information |
| BO-002 | Improve visibility into project progress |
| BO-003 | Organize tasks by project |
| BO-004 | Visualize task workflow stages |
| BO-005 | Provide a consistent and intuitive user interface |
| BO-006 | Establish a foundation for reporting and automation |

## 4. Stakeholders

| Stakeholder | Role |
|---|---|
| Project Manager | Reviews projects, deadlines, and progress |
| Team Member | Views and manages project-related tasks |
| Project Administrator | Maintains project and task information |
| Business Analyst | Defines and validates requirements |
| Power Apps Developer | Implements application functionality |

These are representative stakeholder roles for the portfolio project.

## 5. Functional Requirements

The following requirements describe the intended application capabilities. Their implementation status should be confirmed against the Canvas App.

### 5.1 Application Navigation

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | The application shall provide a Home screen | High |
| FR-002 | The application shall provide a Projects screen | High |
| FR-003 | The application shall provide a Tasks screen | High |
| FR-004 | Users shall be able to navigate between application screens | High |
| FR-005 | The application shall provide a consistent navigation interface | Medium |

**Acceptance Criteria**

- Users can access Home, Projects, and Tasks.
- Navigation directs users to the selected screen.
- The navigation interface remains visually consistent.
- The selected navigation item is visually distinguishable.

### 5.2 Project Management

| ID | Requirement | Priority |
|---|---|---|
| FR-006 | Users shall be able to view project records | High |
| FR-007 | The application shall display project names and descriptions | High |
| FR-008 | The application shall display project start and due dates | High |
| FR-009 | The application shall display project status | High |
| FR-010 | The application shall display project progress percentages | Medium |
| FR-011 | The application shall display project budget information | Medium |
| FR-012 | Authorized users shall be able to create and update projects | Medium |

**Acceptance Criteria**

- Project records are retrieved from the Tasky Projects SharePoint list.
- Project information is displayed in a readable format.
- Dates, statuses, and progress values correspond to stored records.
- Project create/update functionality is tested before FR-012 is marked implemented.

### 5.3 Task Management

| ID | Requirement | Priority |
|---|---|---|
| FR-013 | Users shall be able to view task records | High |
| FR-014 | Each task shall be associated with a project | High |
| FR-015 | The application shall display task descriptions | Medium |
| FR-016 | The application shall display task start and due dates | High |
| FR-017 | The application shall display task status | High |
| FR-018 | Authorized users shall be able to create and update tasks | Medium |
| FR-019 | Users shall be able to filter tasks by project | Medium |

**Acceptance Criteria**

- Tasks are retrieved from the Tasky Tasks SharePoint list.
- Task records display the correct project association.
- Task status and dates reflect SharePoint data.
- Any create, edit, or filtering functionality is validated before being marked implemented.

### 5.4 Kanban Task Board

| ID | Requirement | Priority |
|---|---|---|
| FR-020 | The application shall display tasks in a Kanban-style interface | High |
| FR-021 | Tasks shall be grouped by workflow status | High |
| FR-022 | The board shall support To Do status | High |
| FR-023 | The board shall support In Progress status | High |
| FR-024 | The board shall support Ready for QA status | High |
| FR-025 | The board shall support Completed status | High |

**Acceptance Criteria**

- Each task appears in the appropriate workflow column.
- Status labels match the values defined in SharePoint.
- Changes to task status are reflected after the application refreshes its data.

Drag-and-drop status updates are not assumed to be implemented.

### 5.5 User Interface and Components

| ID | Requirement | Priority |
|---|---|---|
| FR-026 | The application shall use a consistent visual theme | High |
| FR-027 | The application shall use reusable navigation components | Medium |
| FR-028 | The application shall support responsive layout behavior | Medium |
| FR-029 | The application shall use consistent icons and typography | Medium |
| FR-030 | The application shall visually distinguish selected navigation items | Medium |

**Acceptance Criteria**

- Theme colors are consistently applied.
- The LeftNav component can be reused across application screens.
- Screen layouts are tested at representative viewport sizes.
- SVG icons render correctly.
- Selected navigation items have a distinguishable visual state.

## 6. Business Rules

| ID | Business Rule |
|---|---|
| BR-001 | Every task must be associated with a valid project |
| BR-002 | Project due dates must not precede project start dates |
| BR-003 | Task due dates must not precede task start dates |
| BR-004 | Project progress values must be between 0% and 100% |
| BR-005 | Project budgets must not be negative |
| BR-006 | Task status values must match the configured workflow stages |
| BR-007 | Tasks should have dates within their associated project's timeline unless an exception is permitted |

These are proposed validation rules. Enforcement in SharePoint or Power Apps must be confirmed during implementation testing.

## 7. Nonfunctional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Usability | Users should navigate the application without extensive training |
| NFR-002 | Performance | Screens should load within an acceptable time under representative data volumes |
| NFR-003 | Maintainability | Reusable components and named formulas should reduce duplicated logic |
| NFR-004 | Reliability | Application records should remain consistent with SharePoint data |
| NFR-005 | Security | Users must have appropriate permissions to access SharePoint data |
| NFR-006 | Compatibility | Layouts should be tested across supported screen sizes |
| NFR-007 | Data Quality | Required fields and business rules should be validated |
| NFR-008 | Accessibility | Controls should support clear labels, readable contrast, and appropriate interaction patterns |

Specific performance targets and accessibility test criteria will be established during testing.

## 8. Data Requirements

### 8.1 Tasky Projects

The Projects list is expected to store:

- Project Name
- Description
- Start Date
- Due Date
- Status
- Progress Percentage
- Budget

### 8.2 Tasky Tasks

The Tasks list is expected to store:

- Task Title
- Description
- Associated Project
- Start Date
- Due Date
- Status

Additional SharePoint fields, internal column names, and data types will be documented separately.

## 9. Assumptions and Dependencies

**Assumptions**

- Users have access to the Power Apps application.
- Required SharePoint lists are available.
- Project and task records contain the necessary information.
- Task statuses follow a defined workflow.

**Dependencies**

- Microsoft Power Apps
- SharePoint Online
- Microsoft 365 licensing and permissions
- SharePoint list connections
- Power Fx formulas

## 10. Out of Scope for the Initial Version

Unless separately implemented and validated, the following capabilities are considered future enhancements:

- Automated email reminders
- Power Automate approval workflows
- Power BI reporting integration
- Advanced role-based permissions
- Resource capacity planning
- External system integration

## 11. Requirements Traceability

The project will maintain traceability between business requirements, application features, and test cases.

| Requirement | Application Area | Proposed Test |
|---|---|---|
| FR-001 to FR-005 | Navigation | TC-001 |
| FR-006 to FR-012 | Projects | TC-002 |
| FR-013 to FR-019 | Tasks | TC-003 |
| FR-020 to FR-025 | Kanban Board | TC-004 |
| FR-026 to FR-030 | UI Components | TC-005 |

Test cases and execution results will be documented in the `tests/` directory.

## 12. Implementation Status

The following elements have been discussed or demonstrated during development:

- Home, Projects, and Tasks screen structure
- SharePoint Projects and Tasks lists
- Kanban-style task interface
- Reusable LeftNav component
- Power Fx named formulas for theme and SVG icons
- Auto-layout containers

The implementation of create/update operations, validation rules, responsive behavior, and other functional requirements requires further verification.

## 13. Future Enhancements

Potential future improvements include:

1. Power Automate notifications for upcoming task deadlines.
2. Power BI dashboards for project performance.
3. Task priority and escalation management.
4. Additional user access controls.
5. Advanced search and filtering.
6. Automated application testing and deployment.

---

**Document Status:** Draft  
**Next Activity:** Validate requirements against the working Canvas App and create the solution architecture documentation.

