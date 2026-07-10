# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

TMS Herrera ("Prospetto Ore Mensili") is a single-file, client-only web app for tracking an employee's monthly work hours (time in/out per half-day, absences, overtime) and exporting the result as a PDF or CSV. The UI, styling, and logic are all in Italian. There is no backend — everything runs in the browser and persists to `localStorage`.

## Repository layout

- `index.html` — the entire application (~1400 lines): CSS in a `<style>` block, markup, and all JS in a single `<script>` block at the bottom. This is the only file to edit for any feature/UI/logic change.
- `vercel.json` — static deployment config (`@vercel/static` build of `index.html`, all routes rewritten to it).

There is no `package.json`, build step, bundler, test suite, or linter in this repo.

## Development workflow

- **Run locally**: just open `index.html` in a browser, or serve the directory (`npx serve` / `python3 -m http.server`) if you need proper relative-URL behavior.
- **No build/install step** — edits to `index.html` take effect on reload.
- **Deploy**: pushing to the branch Vercel is configured against triggers a static deploy per `vercel.json`. There is no separate deploy command to run locally.
- **No automated tests or linting exist.** Verify changes by exercising the UI directly in a browser (generate a month, edit times, toggle absences, export PDF/CSV).

## Script structure (inside the `<script>` block)

Sections appear in this order and are worth knowing before jumping in:
`AUTH` → `CONSTANTS` → `INIT` → `HELPERS` → `SAVE/LOAD` → `DIPENDENTI` (employee list/autocomplete) → `GENERA` (table generation) → `SELECTION` → `ASSENZE` (absences) → `CALCOLA` (calculations) → `PDF` → `CSV` → `KEYBOARD SHORTCUTS` → `BOOT`.

## Architecture notes

**DOM is the source of truth.** There is no in-memory data model for the current month — `calcola()` and the export functions all re-read values directly from the rendered table (`tbody.data-body tr[data-date]` and its child inputs) every time. Row attributes (`data-date`, `data-base`, `data-sat`, `data-assenza`) carry per-row state.

**Auth is a screen-lock, not real security.** `AUTH_USER` and `AUTH_HASH` (a SHA-256 hash of the password) are hardcoded constants in the JS source, so credentials are visible to anyone viewing page source — this only gates casual access via a full-screen overlay, with the unlocked state kept in `sessionStorage`. Don't treat it as an access-control boundary.

**Persistence is per-employee/month/year in `localStorage`.** Key scheme: `` `tms_${NOME_UPPERCASE}_${meseIndex}_${anno}` ``, storing an array of day objects (`date`, `assenza`, `note`, `inAM`/`outAM`/`inPM`/`outPM` for weekdays, or just `inAM`/`outAM` for Saturdays, `extra`). The list of known employee names (for autocomplete) is stored separately under the fixed key `tms_dipendenti`. Deleting an employee (`eliminaDipendente`) also wipes all `tms_{NOME}_*` keys.

**Contract hours are hardcoded in multiple places.** `ORE_WEEKDAY = 7` (Mon–Fri, 07:00–12:00 + 14:00–16:00) and `ORE_SAT = 5` (Sat, 07:00–12:00); Sunday is skipped entirely in `genera()`. The same schedule is also restated as static text in the PDF header, PDF summary, and inline in `scaricaPDF()` — if the contract schedule ever changes, update `buildRow()`'s default input values, the `ORE_*` constants, *and* every hardcoded "40h/sett · Lun-Ven 07-12/14-16 · Sab 07-12" string.

**Table generation groups days by ISO week** (`getWeekNum()`), rendering one `<table>` per week block with its own footer row (`weekFooterHtml`) summing that week's hours/overtime. Row click toggles selection (`selectedRows` Set) for bulk absence actions; inputs inside rows call `sp(event)` (`stopPropagation`) so clicking a time/number/text field doesn't also select the row.

**Any input change flows through `ic(el)` → `calcola()` + `salvaStato()`** — recompute all KPIs/week totals and persist to `localStorage` on every edit. `caricaStato()` is the inverse: repopulate inputs from saved data when `genera()` finds an existing localStorage entry for the current employee/month/year.

**Absences (F=Ferie/vacation, P=Permesso/leave, M=Malattia/sick)** are applied to the current `selectedRows` via toolbar buttons (`applicaAssenza`), setting `data-assenza` + a badge. Absence rows contribute their base contracted hours to the "Totale (incl. assenze)" KPI but not to "Ore lavorate"/worked hours.

**PDF and CSV export are independent, parallel implementations.** `scaricaPDF()` (using `html2pdf.js`, loaded from a CDN `<script>` tag) and `esportaCSV()` each separately re-read the same DOM rows and re-derive their own output markup/strings — they don't share a common extraction function. When adding/changing a tracked field (a new column, a new absence type, etc.), you generally need to touch `buildRow()`, `calcola()`, `salvaStato()`/`caricaStato()`, `scaricaPDF()`, and `esportaCSV()` together to keep them in sync.

## Conventions

- Domain-level function/variable names are Italian (`genera`, `calcola`, `salvaStato`, `dipendente`, `assenza`, etc.) and UI copy is Italian — match this when adding features rather than mixing in English domain terms.
- No modules, no framework, no build step: everything is a global function in one `<script>` tag. Follow this flat structure rather than introducing bundling/modules for a small change.
