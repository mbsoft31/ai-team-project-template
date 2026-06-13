# Branch Register

Every active task branch must be listed here before coding starts.

| Branch | Owner | Task ID | Base | Status | Started | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `main` | Manager | Integration | N/A | Active | YYYY-MM-DD | Stable integration branch. Replace with `master` if needed. |
| `cdx/backend-a/proj-be-a-001-short-slug` | Backend A | PROJ-BE-A-001 | `main` | Planned | TBD | Replace with real branch. |
| `cdx/backend-b/proj-be-b-001-short-slug` | Backend B | PROJ-BE-B-001 | `main` | Planned | TBD | Replace with real branch. |
| `cdx/ui/proj-ui-001-short-slug` | UI Dev | PROJ-UI-001 | `main` | Planned | TBD | Replace with real branch. |

## Branch Rules

- One owner per branch.
- One task per branch.
- Branch must start from current integration branch unless manager says otherwise.
- Status values are `Planned`, `Created`, `Active`, `Review`, `Merged`, or `Abandoned`.
- Branch owner updates status to `Active` when coding starts and `Review` when ready for manager review.
- Manager updates merge status.

