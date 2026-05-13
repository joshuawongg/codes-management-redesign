# Codes Management Redesign

Single-file mockup of a unified **Codes Management** admin page for AdmissionPros (Angular 17 CRM). Consolidates seven legacy admin components — Major Codes, Student Types, Application Status Codes, Scanned File Types, General Codes (from the old Codes & Constants page), High School Codes, and College Codes — into one workspace.

- **Live preview:** https://joshuawongg.github.io/codes-management-redesign/
- **Local working file:** `C:\Users\josh\design-mocks\codes-management-redesign.html`
- **Companion projects:** [`system-constants-redesign`](https://github.com/joshuawongg/system-constants-redesign), [`user-management-redesign`](https://github.com/joshuawongg/user-management-redesign) — same design-token and artifact pattern.

## What's in it

- **Three-pane workspace** — left sidebar selects the code type, middle pane is the search-filtered list, right pane is the detail editor. Same shell across all seven types.
- **App chrome** — wraps the page in the AP system shell (brand-teal left nav, dark topbar with applicant search + user controls, tab strip) so it reads as part of the real CRM.
- **Cards / Grid view toggle** — toggle in the page header switches the middle list between expanded cards and compact tabular rows.
- **Search-led hero** — global search filters the active type's list against code, name, and tertiary metadata. Per-type placeholder text and hint chips.
- **Per-type filters** — Majors get an applicant-type chip group; High Schools and Colleges get State/Status/Type toolbar dropdowns. All filters compose with the search query.
- **Per-record dummy data** — clicking through the list actually swaps every field in the detail pane. Each type has a dedicated data store covering all original-component fields plus realistic variation across records.
- **Sub-tabbed detail pane** — heavy types (Majors, Student Types, High Schools, General Codes) split fields across logical tabs; simple types (App Status, Scanned File Types, Colleges) use a single Details tab.
- **High Schools sub-grids** — Counselors / Visits / Profiles tabs with tab-badge counts that update per school.
- **General Codes per-list rows** — clicking RACE shows 8 race codes; ETHNICITY shows 2; SAT_IMPORT shows 6 score-report column mappings; etc.
- **Editable inline grids** — General Codes rows and High Schools counselor/visit/profile rows are inline-editable with `+ New row` / Delete handling.
- **CEEB empty states** — High Schools and Colleges start in an empty prompt-to-search state; typing or picking a State filter reveals results.
- **Dirty tracking + sticky save bar** — every text input, select, checkbox, and radio change is counted; save bar slides up showing `N new, M edited · unsaved`; Discard reverts (including checkbox originals); Save commits and snapshots new originals.
- **Inline create form** — `+ New {type}` drops a dashed-border draft card into the top of the middle list; required-field validation; new rows get a `NEW` badge and amber stripe.
- **Delete flow** — detail-pane Delete button confirms, removes the row, jumps to the next, and decrements the page-header count.
- **External integrations** — Colleges "College Board" button opens BigFuture pre-filled with the selected college's name.
- **Keyboard shortcuts** — `/` or `Ctrl+K` focus search, `Esc` closes the create form, `Ctrl+N` opens a new draft for the active type.

## Updating

Replace `index.html` with the latest version of the source file, then push:

```bash
cp ../codes-management-redesign.html index.html
git add index.html
git commit -m "Update mockup"
git push
```

GitHub Pages will rebuild in ~30–60s.
