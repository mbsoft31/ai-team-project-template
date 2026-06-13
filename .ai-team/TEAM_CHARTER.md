# Team Charter

Fill this file before starting serious implementation.

## Project Name

`PROJECT_NAME`

## Project North Star

Write one short paragraph describing what this project is trying to become.

## Current Phase

Examples:

- discovery prototype;
- proof of concept;
- MVP;
- beta;
- production hardening;
- research validation;
- maintenance.

## Human Owner

Name:

Decision rights:

- priority;
- product direction;
- release approval;
- scope changes.

## AI Team

| Role | Chat / Folder | Branch Pattern | Responsibility |
| --- | --- | --- | --- |
| Manager | Main repo | `main` or `master`, plus `cdx/manager/*` | Planning, review, integration. |
| Backend A | `../PROJECT-backend-a` | `cdx/backend-a/*` | Replace with project-specific backend scope. |
| Backend B | `../PROJECT-backend-b` | `cdx/backend-b/*` | Replace with project-specific backend scope. |
| UI Dev | `../PROJECT-ui` | `cdx/ui/*` | Replace with project-specific UI scope. |

## Non-Negotiables

List project rules that agents must not violate.

- No secrets in repository.
- No destructive data operations without explicit approval.
- No unplanned framework changes.

## Quality Bar

Define what "good enough" means for this phase.

## Validation Commands

Fill these once the project has tooling.

```powershell
# example
dotnet test
npm test
pytest
```

## Project-Specific Notes

Add repo conventions, architecture boundaries, or domain constraints here.

