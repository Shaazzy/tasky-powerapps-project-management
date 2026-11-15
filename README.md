# Tasky – Project & Task Management Application

A project and task management application developed using **Microsoft Power Apps Canvas Apps, SharePoint Online, and Power Fx**.

## Project Overview

Tasky is a low-code application designed to centralize project information, organize tasks, and provide visibility into project progress.

The application demonstrates how Microsoft Power Platform can support project management workflows through a customized user interface and SharePoint-backed data storage.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power Apps | Canvas application development |
| SharePoint Online | Project and task data storage |
| Power Fx | Application logic and formulas |
| Microsoft 365 | Microsoft ecosystem integration |
| GitHub | Source control and technical documentation |

## Application Features

- Project records with descriptions, budgets, dates, status, and progress
- Task tracking with project associations
- Kanban-style task visualization
- Custom navigation using reusable components
- Responsive layouts using Power Apps containers
- Centralized theme configuration using Power Fx named formulas
- Custom SVG icons

## Application Screens

### Home Dashboard
The application's landing page and navigation entry point.

### Projects
Displays project information, including timelines, budgets, status, and completion progress.

### Tasks
Organizes tasks by workflow status using a Kanban-style interface.

## Solution Architecture

Tasky uses a Power Apps Canvas App as its user interface, Power Fx for application logic, and SharePoint Online lists for data storage.

The primary SharePoint lists are:

- **Tasky Projects** – Stores project information.
- **Tasky Tasks** – Stores tasks associated with projects.

See [Solution Architecture](docs/03-solution-architecture.md) for further details once completed.

## Repository Organization

| Directory | Description |
|---|---|
| `docs/` | Requirements, architecture, implementation, and design documentation |
| `powerapps/` | Power Apps exports and application source artifacts |
| `powerfx/` | Power Fx formulas and reusable logic |
| `sharepoint/` | SharePoint schemas and sample data |
| `assets/` | Application screenshots and diagrams |
| `tests/` | Functional test documentation |

## Project Status

**In Development** – Features and documentation are being developed and refined.

## Future Enhancements

Potential enhancements include automated task notifications, project reporting dashboards, and additional task management capabilities.

## Author

Power Platform portfolio project.