# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## SMR Filler App

A Python CLI tool that automates filling a `.xlsm` billing workbook ("STANDARD Stats" sheet) from a plain-text input file for School-based Medical Reimbursement (SMR) weekly stats.

## Commands

```bash
python3 smr_filler.py <workbook.xlsm> <input.txt>   # Produces <workbook>_filled.xlsm
```

Dependency: `openpyxl` (`pip install openpyxl`).

## How It Works

1. **Parses a 3-section input file** (`## Sessions`, `## Comments`, `## Notes`)
2. **Builds lookup maps** from the existing workbook — student names (rows 6–49) and dates (row 5, columns G–V)
3. **Fills the workbook:** treatment codes into the grid, comments into column W, notes into A131+
4. **Calculates daily totals** (row 101) — billable session minutes from grid + durations from notes
5. **Saves** as `_filled.xlsm`, preserving VBA macros

## Workbook Layout (STANDARD Stats sheet)

| Region | Location | Purpose |
|---|---|---|
| A6–A49 | Student names | `Last, First` or `Last, First (suffix)` |
| Row 5, G–V | Date headers | `datetime` objects for the week |
| G6–V49 | Treatment code grid | Codes per student per day |
| W6–W49 | Comments column | Per-student comments |
| Row 101 | Daily totals | Billable minutes as Excel time (`h:mm`) |
| A131+ | Notes | Free-text grouped by date |

## Treatment Codes

- **Billable:** `T, G1, G2, G3, I, M, Y, S, R, D, C`
- **Non-billable (excluded from totals):** `A, O, H`
- **Scheduling code** `S` is always 15 minutes regardless of student base duration

## Code Modifiers

| Syntax | Meaning | Modifier |
|---|---|---|
| `T` | Full session | 1.0 |
| `T/` or `/T` | Half session | 0.5 |
| `T//` | Quarter session | 0.25 |
| `T/G1` | Mixed half (both codes at 0.5) | 0.5 each |
| `T T` | Two full sessions | 1.0 each |

## Student Name Matching

Flexible resolution in this priority order:
1. Exact full cell value (`folie, caleb (a)`)
2. Without commas (`folie caleb (a)`)
3. Last name only — if unambiguous across the roster

Ambiguous last names (duplicates) require first name or suffix to resolve.

## Input File Format

```
## Sessions
# CSV: date, student, code
10/1, Moret, T
10/1, Folie Caleb (A), T
10/2, Estrada, T/

## Comments
Estrada, 10/2: attempted to transition student...
Perez, Split with V.S.

## Notes
10/1, Consult re: caseload review (1hr) Treatment planning/prep (30 min)
10/2, Check and respond to emails (15 min) Documentation (1hr)
```

Sessions also support tab-separated grid format (from Apple Notes).

## Key Constants

All tunable values are at the top of `smr_filler.py`:
- `STUDENT_ROW_START/END` — row range for student names (6–49)
- `DATE_COL_START/END` — column range for dates (G–V)
- `COMMENT_COL` — column W (23)
- `TOTAL_ROW` — row 101
- `NOTES_ROW` — row 131
- `KNOWN_CODES`, `NON_BILLABLE`, `SCHEDULING_CODE`, `SCHEDULING_MINUTES`
