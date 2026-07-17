# By the numbers

Data collected on 2026-07-17.

## Size

The codebase has roughly 637 tracked files totaling approximately 169,440 lines across all file types.

```mermaid
xychart-beta
    title "Lines of code by language"
    x-axis ["TypeScript", "TSX (React)", "Markdown", "JSON", "CSS", "Other"]
    y-axis "Lines" 0 --> 66000
    bar [52000, 13625, 12717, 2600, 570, 5400]
```

- TypeScript (`.ts`): ~52,000 lines in 309 files
- TypeScript React (`.tsx`): ~13,625 lines in 106 files
- Markdown (`.md`): ~12,717 lines in 131 files
- Test files: ~13,584 lines
- Configuration files: ~2,600 lines of JSON

## Activity

- Total commits: 306
- Latest tag: v0.5.0
- Two active contributors (Zachary BENSALEM and Cursor Agent)
- Recent focus areas: Daytona sandbox provisioning, Pi settings UI, session mirroring

## Bot-attributed commits

10 of 306 commits (3.3%) have bot co-authorship attribution (dependabot, blacksmith-sh). This is a lower bound on AI-assisted work since inline AI tools leave no trace in git history.

## Complexity

- Largest source directories by file count: `apps/web/src/lib/pi/` (67 files), `apps/web/src/lib/daytona/` (22 files), `packages/hax-design/src/components/` (31 component files)
- Most complex subsystems: Plan mode (~15k lines including tests), Daytona sandbox (~18k lines including tests), Pi session mirroring (~24k lines)
