# Handover — Iteration 8 · Screen Demo 10 (Module-Level Compact Standard)

- **Prototype HTML:** [COS_Screen_8_Module_Level_Compact.html](file:///C:/COS/COS_Shared/R&D/Screen%20Design/COS_Screen_8_Module_Level_Compact.html) (`initialDemo = "10"`)
- **Backup (Iteration 7):** [COS_Screen_7_Item_reorginazie.html](file:///C:/COS/COS_Shared/R&D/Screen%20Design/Backup/COS_Screen_7_Item_reorginazie.html)
- **Standards Guide:** [Screen_Design_Standards_Guide.md](file:///C:/COS/COS_Shared/R&D/Screen%20Design/Screen_Design_Standards_Guide.md)
- **Pilot 2 Implementation:** `C:\COS\COS_Pilot_2\src` (commit `cac5f15`)

---

## 1. Core Architectural Rules (Demo 10)

1. **Module-Level Scope Only (No `Component` Filter)**
   - Left sidebar contains 3 collapsible (`+` / `−`) groups:
     - **Organization Filter**: 6-level cascade (`Company → Region → City → Area → Location → Outlet`). Changing any parent clears/resets all descendants to `ALL`.
     - **Workspace Filter**: `Engine` (`HRMS`, `SYS`, `FIN`, `DM`), `Module` (`emp`, `dam`, `pay`, `uni`, `sys`), and `Role` selector (`COS Admin · HR admin`, `Domain Admin · HR manager`, `User · HR executive`). Role-based screen configuration remains deferred to the next step.
     - **Item Filter**: `Dashboard`, `Action`, `Review`, `Data`, `Settings`.
   - Topbar displays breadcrumb: `Company / Engine / Module › Item` (and `› Data Fact | Standard Report | Custom Report | History` when `Item = Data`), Theme picker (16 themes), Settings shortcut, Notifications badge, and User badge.

2. **Strict Module Isolation & Upstream Standard Data**
   - Each module (`EMP`, `DAM`, `PAY`, `UNI`, `SYS`) displays only its own tables, KPIs, actions, reviews, history, and `SYS_SETTING` rows.
   - Pending engines `FIN` (`/fin`) and `DM` (`/dm`) render isolated placeholder routes without leaking into `HRMS`.
   - **Custom Report Cross-Module Boundary (`<MOD>_UPSTREAM_STANDARD_TABLES`)**:
     - `EMP`: own `EMP_*` tables only.
     - `DAM`: own `DAM_*` tables + upstream `EMP_EMPLOYEE`, `EMP_SPELL`.
     - `PAY`: own `PAY_*` tables + upstream `EMP_EMPLOYEE`, `DAM_MONTH_SUMMARY`, `UNI_FACT_MONTH`.
     - `UNI`: own `UNI_*` tables + upstream `EMP_EMPLOYEE`.

3. **Brand-Neutral Control Styling**
   - Dark theme color (`--theme-panel`) is reserved for the sidebar and topbar chrome.
   - All buttons, tabs, filter pills, and chips inside the workspace use white (`bg-white`) or soft tinted (`bg-panel` / `bg-tint`) backgrounds with black text (`text-ink`) and `--theme-border` accents.

---

## 2. The 5 Workspace Items

| Item | Behaviour in Demo 10 & Pilot 2 |
|---|---|
| **1. Dashboard** | 4 module KPI cards, **Key Reports** (`Run` -> `?item=data&dtab=standard&report=<key>`, `Data` -> `?item=data&dtab=fact&dt=<dt>`), and **Favourites** quick-links scoped strictly to the active module. |
| **2. Action** | Compact action buttons grouped by sub-tab. Clicking any button opens a modal with **Parent & Field Checks** and 5 operations: **`+ Add`**, **`Edit`**, **`Import`**, **`Download Template`**, **`Export`** (plus module engine steps such as `Auto-Detect Default Roster` on `DAM_DUTY_SETUP` or `Check`/`Calculate`/`Lock` on `PAY`). `EMP` exposes `Details Sub-sections` (`SEC_*`) with `Edit`/`Import`/`Template`/`Export` (`Add` disabled). Record picker includes search when `> 6` rows. |
| **3. Review** | 4 KPI cards (`Approvals`, `AI Suggestions`, `Report Actions`, `Custom Reviews`), tab bar (`All`, `Approvals`, `AI Suggested`, `Report Actions`, `Custom Reviews`), **`+ Build Custom Review`** modal, and empty-section hiding on `All`. `DAM` adds **Queue** filter pills (`All Queues`, `Single-Day Absent (1d)`, `Long Absence (>=2d)`, `Missing Lifecycle`, `Single-Punch Mismatch`). |
| **4. Data** | 4 sub-tabs: **Data Fact** (table selector + `ScreenTable` + action bar), **Standard Report** (fixed DAM report blocker so standard reports render alongside `Roster Print (Coverage Grid)`), **Custom Report** (permitted source banner + Build/Run + Save), and **History** (`SYS_HISTORY` export). Reports allow **Download Template** & **Export**, while **Import** guides users to **Data Fact → Import** unless `REPORT_ALLOW_IMPORT=true`. |
| **5. Settings** | Module-scoped `SYS_SETTING` table with `Settings All` + group filter tiles, `Download Template`, `Import`, `Export`, and row-level `Edit` through maker-checker approval. |

---

## 3. Add vs Edit Dialog Contract

Implemented in [RowEditDialog.tsx](file:///C:/COS/COS_Pilot_2/src/components/forms/RowEditDialog.tsx):
- **`Add` (New Record):** Shows **User Input Columns Only** (`Field | New value`). Never shows `Current value` and never renders the lower `View Block`.
- **`Edit` (Existing Record):** Two-block layout:
  1. **Upper Edit Block:** `Field | Current value | New value` for user-input columns only.
  2. **Lower View Block (Collapsible):** Read-only calculated, system-generated, and lookup columns (`Hide view block` / `Show view block`).

---

## 4. Key Pilot 2 Implementation Files

| Area | Files |
|---|---|
| **Shell & Navigation** | [AppShell.tsx](file:///C:/COS/COS_Pilot_2/src/components/shell/AppShell.tsx), [shellConfig.ts](file:///C:/COS/COS_Pilot_2/src/lib/screen/shellConfig.ts), [shell.ts](file:///C:/COS/COS_Pilot_2/src/lib/server/shell.ts) |
| **Workspace Loader & Actions** | [moduleWorkspaceData.ts](file:///C:/COS/COS_Pilot_2/src/lib/server/moduleWorkspaceData.ts), [screen.ts](file:///C:/COS/COS_Pilot_2/src/app/actions/screen.ts), [customReport.ts](file:///C:/COS/COS_Pilot_2/src/lib/server/customReport.ts) |
| **Workspace UI Components** | [ModuleWorkspace.tsx](file:///C:/COS/COS_Pilot_2/src/components/screen/ModuleWorkspace.tsx), [WorkspaceActions.tsx](file:///C:/COS/COS_Pilot_2/src/components/screen/WorkspaceActions.tsx), [WorkspaceReview.tsx](file:///C:/COS/COS_Pilot_2/src/components/screen/WorkspaceReview.tsx), [WorkspaceDataShell.tsx](file:///C:/COS/COS_Pilot_2/src/components/screen/WorkspaceDataShell.tsx), [WorkspaceSettings.tsx](file:///C:/COS/COS_Pilot_2/src/components/screen/WorkspaceSettings.tsx), [ReportsView.tsx](file:///C:/COS/COS_Pilot_2/src/components/screen/ReportsView.tsx), [RowEditDialog.tsx](file:///C:/COS/COS_Pilot_2/src/components/forms/RowEditDialog.tsx) |
| **Module Definitions & Routes** | [emp.ts](file:///C:/COS/COS_Pilot_2/src/lib/screen/modules/emp.ts), [dam.ts](file:///C:/COS/COS_Pilot_2/src/lib/screen/modules/dam.ts), [pay.ts](file:///C:/COS/COS_Pilot_2/src/lib/screen/modules/pay.ts), [uni.ts](file:///C:/COS/COS_Pilot_2/src/lib/screen/modules/uni.ts), [sys.ts](file:///C:/COS/COS_Pilot_2/src/lib/screen/modules/sys.ts), [sys/page.tsx](file:///C:/COS/COS_Pilot_2/src/app/sys/page.tsx), [fin/page.tsx](file:///C:/COS/COS_Pilot_2/src/app/fin/page.tsx), [dm/page.tsx](file:///C:/COS/COS_Pilot_2/src/app/dm/page.tsx) |
| **Tests** | [shellAndWorkspace.test.ts](file:///C:/COS/COS_Pilot_2/src/tests/screen/shellAndWorkspace.test.ts) |

---

## 5. Verification Summary (Pilot 2)

- `tsc --noEmit`: 0 errors
- `eslint .`: 0 errors, 0 warnings
- `vitest run`: 30 test files passed, 156 tests passed
- `next build`: production build succeeded across all routes (`/`, `/hrms/*`, `/sys`, `/fin`, `/dm`)
