# Tasky – Solution Architecture

**Project:** Tasky – Project & Task Management Application  
**Document Version:** 1.0  
**Status:** Draft – Implementation Verification Pending

---

## 1. Architecture Overview

Tasky is a low-code project and task management application built using Microsoft Power Apps Canvas Apps, Power Fx, and SharePoint Online.

The application follows a logical three-layer architecture:

1. Presentation Layer – Power Apps Canvas App
2. Application Logic Layer – Power Fx
3. Data Layer – SharePoint Online

These are logical responsibilities within the solution, not necessarily independently deployed services.

## 2. High-Level Architecture Diagram
![alt text](image.png)

```mermaid
flowchart TD
    U["Application Users"]
    A["Power Apps Canvas App: Tasky"]
    H["Home Screen"]
    P["Projects Screen"]
    T["Tasks Screen"]
    F["Power Fx Application Logic"]
    C["Reusable LeftNav Component"]
    SP["SharePoint Online"]
    PL["Tasky Projects List"]
    TL["Tasky Tasks List"]

    U --> A
    A --> H
    A --> P
    A --> T
    A --> F
    A --> C

    F <--> SP
    SP --> PL
    SP --> TL
```

## 3. Presentation Layer

### Technology
Microsoft Power Apps Canvas Apps

### Purpose
Provide a centralized user interface for accessing project and task information.

### Application Screens

| Screen | Power Apps Name | Purpose |
|---|---|---|
| Home | `scrHome` | Application landing page |
| Projects | `scrProjects` | Display project information |
| Tasks | `scrTasks` | Display tasks and Kanban workflow |

### Layout Components

Tasky uses Power Apps auto-layout containers to organize the interface.

Components discussed during development include:

- `conHome`
- `conHeader`
- `conBody`
- `conLayout`
- `conNavigation`
- `conContent`
- `conLogo`
- `conMenu`
- `conFooter`

The exact nesting and screen placement should be confirmed from the Canvas App tree view.

### Reusable Navigation

The `LeftNav` component provides a reusable navigation interface.

Its design supports:

- Consistent navigation across screens
- Custom SVG icons
- Active navigation styling
- Centralized menu configuration

## 4. Application Logic Layer

### Technology
Microsoft Power Fx

Power Fx is used to define application behavior, formulas, styling, and data interactions.

### Named Formulas

Tasky uses named formulas configured through `App.Formulas`.

| Named Formula | Purpose |
|---|---|
| `MyTheme` | Centralized application color palette |
| `MyIcons` | Custom SVG icon definitions |
| `MenuItems` | Navigation menu configuration |
| `CurrentUser` | Current user context |

### Theme Configuration

The application uses a purple-based visual theme.

| Theme Element | Hex Color |
|---|---|
| Primary | `#5B3FD4` |
| Primary Hover | `#6D52E8` |
| Primary Selected | `#7C5CFA` |
| Primary Dark | `#4529B5` |
| Background | `#F6F8FB` |
| Surface | `#FFFFFF` |
| Border | `#E5E7EB` |

The final `MyTheme` formula will be documented separately in the `powerfx/` directory.

### SVG Icon Management

The `MyIcons` named formula stores SVG markup for application icons.

Icons discussed during development include:

- Home
- HomeFill
- List
- ListFill
- Hamburger

The icon definitions can be reused in image controls and navigation components.

### Navigation Logic

Navigation is implemented through Power Fx formulas associated with navigation controls.

The exact formulas, selected-state behavior, and component properties will be captured in the Power Fx documentation.

## 5. Data Layer

### Technology
SharePoint Online

SharePoint lists provide the underlying project and task data storage.

### 5.1 Tasky Projects

The Projects list contains project-level information.

| Logical Field | Description |
|---|---|
| Project Name | Project identifier or display name |
| Description | Project summary |
| Start Date | Planned project start |
| Due Date | Planned completion date |
| Status | Current project status |
| Progress | Project completion percentage |
| Budget | Planned project budget |

### 5.2 Tasky Tasks

The Tasks list contains task-level information.

| Logical Field | Description |
|---|---|
| Task Title | Task name |
| Description | Task details |
| Project | Associated project |
| Start Date | Planned task start |
| Due Date | Planned task completion |
| Status | Current task workflow stage |

These are logical field names. SharePoint internal names, column types, required-field settings, and lookup configuration will be documented in `docs/04-data-model.md`.

## 6. Data Relationships

The intended relationship between the SharePoint lists is:

- One project can have multiple tasks.
- Each task is associated with one project.

```mermaid
erDiagram
    PROJECTS ||--o{ TASKS : contains

    PROJECTS {
        int ProjectID PK
        string ProjectName
        date StartDate
        date DueDate
        string Status
        number Progress
        number Budget
    }

    TASKS {
        int TaskID PK
        int ProjectID FK
        string TaskTitle
        date StartDate
        date DueDate
        string Status
    }
```

This diagram represents the logical relationship. It does not assert that the SharePoint Project column has already been configured as a Lookup column or that its internal name is `ProjectID`.

## 7. Application Data Flow

### Project Retrieval

1. A user opens the Projects screen.
2. Power Apps evaluates the screen's data formulas.
3. The SharePoint connector retrieves the relevant project records.
4. Power Apps displays the project information.

### Task Retrieval

1. A user opens the Tasks screen.
2. The application accesses the Tasky Tasks data source.
3. Task records are organized according to workflow status.
4. The Kanban interface displays the corresponding task groups.

### Data Modification

Project and task creation, editing, and status updates are intended capabilities.

The actual write-back formulas and validation behavior must be confirmed before documenting these operations as implemented.

## 8. Security and Access

Tasky relies on Microsoft 365 authentication and the access controls available through Power Apps and SharePoint Online.

Security considerations include:

- Users must be authorized to access the application.
- SharePoint list permissions govern access to underlying data.
- Sharing the Canvas App does not automatically guarantee access to every connected data source.
- Any role-specific restrictions must be explicitly designed and tested.
- Application-level visibility rules should not be treated as a substitute for data-source security.

## 9. Design Considerations

### Maintainability
Reusable components and centralized named formulas reduce duplication.

### Responsiveness
Auto-layout containers support adaptive screen arrangements, subject to viewport testing.

### Data Integrity
Project-task associations, date rules, and required fields should be validated.

### Performance
SharePoint delegation limitations should be considered when designing filters, sorting, and data retrieval for larger lists.

### Extensibility
The architecture can be extended to support Power Automate, Power BI, and additional application functionality.

## 10. Deployment and Version Control

The Canvas App is developed within Microsoft Power Apps.

GitHub is used for:

- Technical documentation
- Power Fx formula references
- SharePoint schema documentation
- Application screenshots
- Exported solution or source artifacts
- Testing documentation

The `powerapps/` folder is reserved for exported application artifacts.

Deployment automation has not yet been documented or validated.

## 11. Future Architecture Enhancements

Potential enhancements include:

- Power Automate notifications
- Power BI project dashboards
- Application lifecycle management using Power Platform solutions
- Environment variables and connection references
- Automated deployment pipelines
- Enhanced access controls



---

