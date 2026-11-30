# VPAT Conformance Calculator (v7)

Per-criterion VPAT conformance from an axe Auditor Test Run or CSV export. Part of the
[VPAT Tools Suite](https://bharadwaj027.github.io/RWD-Platform-coverage/suite.html#calc).

**Live:** https://bharadwaj027.github.io/vpat-conformance-calculator/

Built on [Adithya's VPAT Conformance Calculator v6](https://adithyads007.github.io/vpat-conformance-calculator-v6/)
(the first commit in this repo is v6 as published). In the suite its tab is **Adithya's repo Conformance calculator**.

**What shows where:** opened from the link (or the suite link), only the Conformance Calculator shows, with CSV upload.
Opened from A11y Helper's **VPAT** add-on card, the Test Run loader and the Accuracy Checker and VPAT Changelog tabs
(unchanged from v6) show too. The page
tells the two apart by `location.ancestorOrigins`: inside A11y Helper an ancestor frame is a `chrome-extension://` page.

**Sections:** 1. Load a Test Run or upload CSV(s) · 2. Set target, applicability & page count · 3. Project-wide /
app-wide pages · 4. Conformance results · 5. Failures by page. The v6 component-mapping section is gone.

## What changed from v6

### The conformance rule

Components are no longer used in the page count.

| Verdict | When |
|---|---|
| **Does Not Support** | a **blocker** issue is present anywhere (on a page or a component), **or** the criterion fails on **more than 50%** of in-scope pages |
| **Partially Supports** | findings on **50% of in-scope pages or fewer**, with no blocker (a finding only on a component counts here too) |
| **Supports** | no findings |

- **Pages failing %** = pages where the criterion fails directly ÷ in-scope pages. Project-wide issues count on the
  real pages they are mapped to (section 3), as before.
- **Components are not mapped to pages** and have no section of their own; they appear in the results' Failed on column.
  A component finding still keeps a criterion from Supports, and a component blocker still makes it Does Not Support.
- Exactly 50% is **not** over half, so it stays Partially Supports.
- Remarks name the affected pages and, separately, the shared components
  ("… on the following pages: A; B, and in the following shared component: Header.").
- The Accuracy Checker already used this rule, so the two tabs now agree.

### Load a Test Run by URL

Inside A11y Helper (VPAT add-on), section 1 takes an axe Auditor Test Run URL (or its ID) as well as CSV uploads. It reads:

- the run's issues (axe Auditor's own CSV export), and
- the run's **Components** and **Pages** lists, so components are recognised even when the export has no
  Unit Type column, and **pages with zero issues are counted** in the denominator automatically.

Load several runs (Desktop, Mobile…) to combine them, as with several CSVs. Loading the same run again replaces it.
`index.html?run=<url or id>` pre-fills the field.

**This needs A11y Helper with its VPAT add-on** in the same browser, with you signed in to axe Auditor. A web page
can't read axe Auditor itself, so A11y Helper does it with the same reader as its QA Tool. Without it, the
field explains that and CSV upload works as before.

How the page talks to A11y Helper (`window.postMessage`, same window and origin only):

```
page -> A11y Helper  {source:'vpat-suite', type:'hello' | 'loadRun' (id, text) | 'cancel' (id)}
A11y Helper -> page  {source:'a11y-helper-bridge', type:'ready' | 'progress' | 'done' (run) | 'error' (code, message)}
run = {runId, name, csv, via, missing, origin, components, pages}
```

A11y Helper answers only on `bharadwaj027.github.io`, `localhost` and `127.0.0.1`, and only reads from axe Auditor.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole tool: markup, styles, scripts and the VPAT text data (`window.VDATA`). No build step. |
| `.nojekyll` | Serve the files as they are on GitHub Pages. |

Nothing is stored in the browser: refreshing or **Start new VPAT** gives a clean slate.
