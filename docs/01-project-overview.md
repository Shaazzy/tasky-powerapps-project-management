# Tasky – Project Overview

## 1. Executive Summary

Tasky is a project and task management application developed using Microsoft Power Apps Canvas Apps, SharePoint Online, and Power Fx.

The application is designed to provide a centralized environment for managing projects, organizing project-related tasks, tracking progress, and visualizing task workflows.

Tasky also serves as a practical demonstration of low-code application development, SharePoint data integration, responsive user interface design, and reusable Power Apps components.

## 2. Business Problem

Organizations often manage project information and task assignments across spreadsheets, emails, and disconnected tracking systems.

This can create several operational challenges:

- Limited visibility into project progress and task status.
- Difficulty tracking tasks across multiple projects.
- Inconsistent project and task information.
- Manual effort required to monitor project timelines.
- Lack of a centralized interface for project and task management.

Tasky is designed to address these challenges through a SharePoint-backed Power Apps application.

## 3. Project Objectives

The primary objectives are to:

1. Centralize project and task records in SharePoint Online.
2. Provide an intuitive interface for viewing and managing projects.
3. Organize tasks by project and workflow status.
4. Visualize task progress using a Kanban-style board.
5. Establish a consistent and reusable application design.
6. Demonstrate Power Fx formulas for application behavior and user interactions.
7. Support future enhancements such as reporting and workflow automation.

## 4. Solution Overview

Tasky uses a low-code architecture built around Microsoft Power Platform.

### Presentation Layer

**Microsoft Power Apps Canvas App**

Provides the user interface through:

- Home screen
- Projects screen
- Tasks screen
- Custom left navigation component
- Responsive layout containers

### Application Logic Layer

**Microsoft Power Fx**

Supports application behavior such as:

- Named formulas for theme configuration
- Custom SVG icon definitions
- Navigation between application screens
- Project and task data presentation
- User interface state and styling

### Data Layer

**SharePoint Online**

Stores application data in two primary lists:

**Tasky Projects**

Maintains project-level information, including:

- Project name
- Description
- Start date
- Due date
- Project status
- Progress percentage
- Budget

**Tasky Tasks**

Maintains task-level information, including:

- Task title
- Description
- Associated project
- Start date
- Due date
- Task status

Additional fields and their data types will be documented in the SharePoint data model.

## 5. Project Scope

### In Scope

- Designing a Power Apps Canvas application.
- Connecting the application to SharePoint Online.
- Developing project and task screens.
- Displaying task workflow stages in a Kanban-style interface.
- Creating reusable navigation components.
- Implementing consistent UI styling through named formulas.
- Documenting the application architecture and data model.
- Maintaining project documentation and source artifacts in GitHub.

### Potential Future Enhancements

- Power Automate notifications and reminders.
- Role-based application access.
- Advanced project reporting using Power BI.
- Task prioritization and escalation workflows.
- Project performance dashboards.

These enhancements are proposed capabilities rather than confirmed implemented features.

## 6. Project Stakeholders

As a portfolio application, Tasky uses representative stakeholder roles.

| Stakeholder | Responsibility |
|---|---|
| Project Manager | Monitor project timelines, status, and progress |
| Team Member | View assigned tasks and track task activities |
| Project Administrator | Maintain project and task records |
| Application Developer | Develop and maintain the Power Apps application |
| Business Analyst | Define requirements, workflows, and acceptance criteria |

## 7. Expected Business Benefits

Tasky is intended to provide:

- Improved visibility into project and task information.
- More consistent task status tracking.
- Reduced reliance on disconnected spreadsheets.
- Easier navigation between projects and their associated tasks.
- A foundation for future workflow automation and reporting.

These are expected benefits; they have not been measured through a production deployment.

## 8. Technologies Used

| Technology | Role |
|---|---|
| Microsoft Power Apps | Canvas application and user interface |
| Power Fx | Application logic and named formulas |
| SharePoint Online | Data storage |
| Microsoft 365 | Application ecosystem |
| GitHub | Version control and project documentation |
| Visual Studio Code | Documentation and source file editing |

## 9. Development Approach

The project follows an iterative development approach:

1. Identify business requirements.
2. Design SharePoint data structures.
3. Develop application screens and navigation.
4. Implement Power Fx formulas and reusable components.
5. Connect and display SharePoint data.
6. Validate functionality and user experience.
7. Document implementation decisions.
8. Plan future enhancements.

## 10. Project Deliverables

- Power Apps Canvas application.
- SharePoint Projects and Tasks lists.
- Application navigation and reusable UI components.
- Power Fx formula documentation.
- Application screenshots.
- Solution architecture documentation.
- SharePoint data model documentation.
- Functional testing documentation.
- GitHub project repository.

Some deliverables may still be in development or awaiting export and documentation.