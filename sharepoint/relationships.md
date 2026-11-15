# Tasky – Project and Task Relationships

## Relationship Overview

The Tasky data model is designed around a one-to-many relationship between projects and tasks.

One project can have multiple tasks, while each task is expected to belong to one project.

## Logical Relationship

```mermaid
erDiagram
    PROJECTS ||--o{ TASKS : contains

    PROJECTS {
        int ID PK
        string ProjectName
    }

    TASKS {
        int ID PK
        string TaskTitle
        int ProjectReference FK
    }
```

`ProjectReference` is a logical placeholder, not a confirmed SharePoint column name.

## Physical Implementation

**Current configuration:** To be verified.

If the Tasky Tasks list uses a SharePoint Lookup column:

- Source list: Tasky Projects
- Destination list: Tasky Tasks
- Lookup column: Project
- Referenced field: Project display name
- Multiple values: No (recommended)

## Power Fx Examples

### Filter tasks for a selected project

For a single-value SharePoint Lookup column named `Project`:

```powerfx
Filter(
    'Tasky Tasks',
    Project.Id = galProjects.Selected.ID
)
```

For a plain text Project column storing project names:

```powerfx
Filter(
    'Tasky Tasks',
    Project = galProjects.Selected.Title
)
```

These are alternative examples. Use only the formula matching the actual SharePoint column type and app control names.

## Referential Integrity

The following should be verified:

- Task records reference existing projects.
- Required project associations are enforced.
- Project deletion behavior is defined.
- Task filtering returns the expected records.
- Lookup-based filters are checked for delegation behavior.

## Verification Status

- [ ] Confirm Project column type
- [ ] Confirm referenced list
- [ ] Confirm referenced display field
- [ ] Confirm single-value or multi-value configuration
- [ ] Confirm required-field setting
- [ ] Test project-based task filtering
- [ ] Document project deletion behavior