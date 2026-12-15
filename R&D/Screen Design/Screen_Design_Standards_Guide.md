# COS Pilot 2 — Shared Screen Standard

**Status:** Learning draft, based on the Pilot 2 design documents inspected on 14-Dec-2026. This is not an owner-approved project standard.

## 1. Purpose and scope

This document turns Pilot 2's shared HRMS screen rules into a reusable baseline. It is based on `HRMS_DESIGN.md` and the EMP example, not on COS Express screen standards.

Pilot 2 currently designs HRMS. Apply the shared rules to EMP and DAM. PAM and UFM can use the baseline when designed, with their own actions and workflow added then. Finance and Data Management are not designed in Pilot 2 yet; their screen-specific rules must be added from their future designs rather than guessed here.

Pilot 2's project page says its design standards are read from COS Express rather than copied into the project. This file is a learning reference in `COS_Learning`; it does not change or replace the authoritative standards or any Pilot 2 source document.

## 2. Shared screen rules

### 2.1 Navigation and settings

- Keep users, roles and permissions on a separate System page, not inside individual modules.
- Put a **Settings** button on every page. It opens the settings relevant to that page or sub-tab.
- Do not add a separate Configuration tab to each module.
- Keep limits, bands and lists in settings; changes to them follow the approval process.

### 2.2 Views for stored tables

Every sub-tab backed by a stored table provides these views:

| View | Purpose |
|---|---|
| Overview | Key figures, charts, standard reports and saved reports; reports have a Run action |
| Data | The table's rows |
| History | Field-level change history |
| Custom report | A user-built report from available HRMS tables |

A sub-tab may add a task-specific view, such as **Load review** for the EMP ID map. Report sub-tabs do not have a Data view.

### 2.3 Actions by view

| View | Actions |
|---|---|
| Overview | Refresh, Export, Print, Settings |
| Data | Add, sub-tab-specific actions, Import, Export, Settings |
| History | Export, Settings |
| Custom report | Run report, Save report, Export |

Loading occurs when a view opens; do not add separate **Load** or **View** buttons. Each row has an **Edit** action in the Data view.

### 2.4 Table editing

- Display the table as read-only; edit a row through its **Edit** action.
- Open the row in a field/value form showing the current value and an input for the new value.
- Keep keys and fields derived from another table or a calculation read-only.
- Mark changed fields. Run validation on save.
- Apply the approval rule: a pending change must not affect facts or reports until approved.

### 2.5 Filtering and sorting

- Provide filter and sort controls on every table column.
- Show active filters as chips above the table, with a **Clear all** action.
- For value filters, show the column's actual values with search, **Select all**, and **(Blank)**. Available values respond to other active filters.
- Keep filters and sort choices per user and screen.
- Mask sensitive values in filter choices and displayed data where the user's role does not permit viewing them.
- Use the shared date-filter panel for date columns.

The date panel uses **DD-Mon-YYYY**, shows two calendar months side by side, and offers these presets: Today, Yesterday, This week, Last week, Last 7 days, Last 14 days, Last 30 days, This month, Last month, This financial year and Custom. It has **Clear filter**, **Cancel** and **Apply** actions. The maximum date range is a setting; presets exceeding it are disabled. The current Pilot 2 draft sets that limit to 62 days.

### 2.6 History and sensitive data

History records one row per changed field, with when, user, row, field, old value, new value, reason and batch. Mask sensitive values in history.

### 2.7 Shared organization scope — prototype proposal

This section documents an interaction being explored in the demo; it is **not an approved Pilot 2 requirement**. The Pilot 2 designs remain the source of truth.

- Use a single-select hierarchy: Company → Region → City → Area → Location → Outlet. Company also matches the workspace company selector.
- Child choices depend on the selected parent. Changing a parent clears its lower selections; geographic levels can be set to “All”.
- Retain the selected scope while switching views. The demo exposes Dashboard (an Overview concept), Actions, Review, Data, Reports, Custom reports, History and Settings so the shared-filter behaviour can be compared. This does not replace the view set in section 2.2.
- The learning demo compares eight placements:
  1. Company–Outlet in the top filter bar; Engine, Module, Component and Role in a fixed Workspace Filter; Item in a fixed Item filter in the side panel.
  2. Company–Location in top bar 1; Engine, Module, Component, Role and Item in top bar 2.
  3. Company–Location in top bar 1; Engine, Module, Component and Role in top bar 2; Item is static side navigation.
  4. Company–Location in top bar 1; Engine, Module, Component and Role in a fixed Workspace Filter; Item is static side navigation.
  5. Company–Location in an expandable Organization Filter in the side panel; Engine, Module, Component, Role and Item stay in top bar 2.
  6. Organization Filter and Workspace Filter (Engine, Module, Component and Role) are expandable side-panel groups; Item remains static side navigation.
  7. Organization Filter, Workspace Filter (Engine, Module, Component and Role) and Item filter are all expandable side-panel groups.
  8. The Demo 7 layout with multi-select checkbox filters and **Select all** for Company, Region, City, Area, Location, Engine, Module, Component, Role and Item.
- Demos 1 and 4 keep their sidebar filters fixed open; Demos 5–8 use expandable sidebar filter groups. Demo 7 remains the preferred single-select layout; Demo 8 is the checkbox-filter comparison. The prototype still opens on Demo 1.
- The top-right **Screen Demo** selector switches between the eight placements. In this demo, Item means one of the Dashboard, Actions, Review, Data, Reports, Custom reports, History or Settings views. Use **Filters** as the compact top-bar heading; use **Organization Filter**, **Workspace Filter**, **Role** and **Item filter** for the relevant controls.
- The Role filter values are **COS Admin**, **Company Admin**, **Domain Admin** and **User**. The prototype selector lets the same demo person choose an active role label, but does not yet change the screen, permissions or authentication.
- Offer these 16 themes. The side and top panels use the same dark theme color with white text. Filter cards use the theme's light color; filter controls and buttons are white with black text and theme-light borders. The light swatches are the prototype's `--theme-soft` (8% theme color mixed with white); border swatches are `--theme-border` (36% theme color mixed with white).

  | Theme | Dark color sample | Dark hex | Light color sample | Light hex | Border sample | Border hex |
  |---|---|---|---|---|---|---|
  | COS Blue | <span style="display:inline-block;width:38px;height:18px;background:#4268D5;border:1px solid #555"></span> | `#4268D5` | <span style="display:inline-block;width:38px;height:18px;background:#F0F3FC;border:1px solid #555"></span> | `#F0F3FC` | <span style="display:inline-block;width:38px;height:18px;background:#BBC9F0;border:1px solid #555"></span> | `#BBC9F0` |
  | COS Green | <span style="display:inline-block;width:38px;height:18px;background:#238263;border:1px solid #555"></span> | `#238263` | <span style="display:inline-block;width:38px;height:18px;background:#EDF5F3;border:1px solid #555"></span> | `#EDF5F3` | <span style="display:inline-block;width:38px;height:18px;background:#B0D2C7;border:1px solid #555"></span> | `#B0D2C7` |
  | MFC Orange | <span style="display:inline-block;width:38px;height:18px;background:#985300;border:1px solid #555"></span> | `#985300` | <span style="display:inline-block;width:38px;height:18px;background:#FEF6ED;border:1px solid #555"></span> | `#FEF6ED` | <span style="display:inline-block;width:38px;height:18px;background:#FCD8AF;border:1px solid #555"></span> | `#FCD8AF` |
  | MFC Red | <span style="display:inline-block;width:38px;height:18px;background:#C1282D;border:1px solid #555"></span> | `#C1282D` | <span style="display:inline-block;width:38px;height:18px;background:#FAEEEE;border:1px solid #555"></span> | `#FAEEEE` | <span style="display:inline-block;width:38px;height:18px;background:#E9B2B3;border:1px solid #555"></span> | `#E9B2B3` |
  | MFC Brown | <span style="display:inline-block;width:38px;height:18px;background:#2E1012;border:1px solid #555"></span> | `#2E1012` | <span style="display:inline-block;width:38px;height:18px;background:#EEECEC;border:1px solid #555"></span> | `#EEECEC` | <span style="display:inline-block;width:38px;height:18px;background:#B4A9AA;border:1px solid #555"></span> | `#B4A9AA` |
  | Teal | <span style="display:inline-block;width:38px;height:18px;background:#0F766E;border:1px solid #555"></span> | `#0F766E` | <span style="display:inline-block;width:38px;height:18px;background:#ECF4F3;border:1px solid #555"></span> | `#ECF4F3` | <span style="display:inline-block;width:38px;height:18px;background:#A9CECB;border:1px solid #555"></span> | `#A9CECB` |
  | Navy | <span style="display:inline-block;width:38px;height:18px;background:#1D3557;border:1px solid #555"></span> | `#1D3557` | <span style="display:inline-block;width:38px;height:18px;background:#EDEFF2;border:1px solid #555"></span> | `#EDEFF2` | <span style="display:inline-block;width:38px;height:18px;background:#AEB6C3;border:1px solid #555"></span> | `#AEB6C3` |
  | Indigo | <span style="display:inline-block;width:38px;height:18px;background:#4F46E5;border:1px solid #555"></span> | `#4F46E5` | <span style="display:inline-block;width:38px;height:18px;background:#F1F0FD;border:1px solid #555"></span> | `#F1F0FD` | <span style="display:inline-block;width:38px;height:18px;background:#C0BCF6;border:1px solid #555"></span> | `#C0BCF6` |
  | Purple | <span style="display:inline-block;width:38px;height:18px;background:#6D28D9;border:1px solid #555"></span> | `#6D28D9` | <span style="display:inline-block;width:38px;height:18px;background:#F3EEFC;border:1px solid #555"></span> | `#F3EEFC` | <span style="display:inline-block;width:38px;height:18px;background:#CAB2F1;border:1px solid #555"></span> | `#CAB2F1` |
  | Plum | <span style="display:inline-block;width:38px;height:18px;background:#7E2D63;border:1px solid #555"></span> | `#7E2D63` | <span style="display:inline-block;width:38px;height:18px;background:#F5EEF3;border:1px solid #555"></span> | `#F5EEF3` | <span style="display:inline-block;width:38px;height:18px;background:#D1B3C7;border:1px solid #555"></span> | `#D1B3C7` |
  | Burgundy | <span style="display:inline-block;width:38px;height:18px;background:#7F1D2D;border:1px solid #555"></span> | `#7F1D2D` | <span style="display:inline-block;width:38px;height:18px;background:#F5EDEE;border:1px solid #555"></span> | `#F5EDEE` | <span style="display:inline-block;width:38px;height:18px;background:#D1AEB3;border:1px solid #555"></span> | `#D1AEB3` |
  | Forest | <span style="display:inline-block;width:38px;height:18px;background:#286749;border:1px solid #555"></span> | `#286749` | <span style="display:inline-block;width:38px;height:18px;background:#EEF3F0;border:1px solid #555"></span> | `#EEF3F0` | <span style="display:inline-block;width:38px;height:18px;background:#B2C8BD;border:1px solid #555"></span> | `#B2C8BD` |
  | Olive | <span style="display:inline-block;width:38px;height:18px;background:#65712D;border:1px solid #555"></span> | `#65712D` | <span style="display:inline-block;width:38px;height:18px;background:#F3F4EE;border:1px solid #555"></span> | `#F3F4EE` | <span style="display:inline-block;width:38px;height:18px;background:#C8CCB3;border:1px solid #555"></span> | `#C8CCB3` |
  | Aqua | <span style="display:inline-block;width:38px;height:18px;background:#087E8B;border:1px solid #555"></span> | `#087E8B` | <span style="display:inline-block;width:38px;height:18px;background:#EBF5F6;border:1px solid #555"></span> | `#EBF5F6` | <span style="display:inline-block;width:38px;height:18px;background:#A6D1D5;border:1px solid #555"></span> | `#A6D1D5` |
  | Gold | <span style="display:inline-block;width:38px;height:18px;background:#9A6700;border:1px solid #555"></span> | `#9A6700` | <span style="display:inline-block;width:38px;height:18px;background:#F7F3EB;border:1px solid #555"></span> | `#F7F3EB` | <span style="display:inline-block;width:38px;height:18px;background:#DBC8A3;border:1px solid #555"></span> | `#DBC8A3` |
  | Charcoal | <span style="display:inline-block;width:38px;height:18px;background:#303844;border:1px solid #555"></span> | `#303844` | <span style="display:inline-block;width:38px;height:18px;background:#EEEFF0;border:1px solid #555"></span> | `#EEEFF0` | <span style="display:inline-block;width:38px;height:18px;background:#B4B7BC;border:1px solid #555"></span> | `#B4B7BC` |

- MFC Orange `#F79421` (C0 M50 Y98 K0), MFC Red `#C1282D` (C17 M98 Y93 K7) and MFC Brown `#2E1012` (C54 M78 Y67 K78) are the exact brand palette values. Orange retains the darker panel value `#985300` so white text remains readable. Buttons are white with black text, not filled with the brand color.
- The entire sidebar and top panel use the theme's dark color and white text. Their separators use the theme border color: a 4px full-width bottom border on the top panel and a 2px right border on the sidebar. Filter cards use the theme light color; child controls, buttons, and text-entry boxes are white with black text and a theme-light border. Dashboard and settings cards are also white with theme-light borders. Pending approval and Needs attention retain distinct light amber/red backgrounds with black labels.
- **Screen element inventory:**

  | Element name | Purpose / surface | Text color | Fill | Border |
  |---|---|---|---|---|
  | Side panel | Brand and navigation rail | White | Theme dark | 2px theme-light right border |
  | Top panel | Breadcrumb, demo/theme selectors, utilities | White on panel; black inside white controls | Theme dark | 4px theme-light bottom line, full width |
  | Brand mark | COS Pilot 2 mark | White | Theme dark | None |
  | Navigation item | Side-panel navigation | White | Transparent on dark; active item uses theme dark | None |
  | Organization / Workspace / Item filter card | Filter group container | Black | Theme light | 1px theme-light |
  | Filter card heading | Group title / expand control | Black | Theme light | Theme-light divider when expanded |
  | Filter box | Dropdown, checkbox list, or text entry | Black | White | 1px theme-light |
  | Filter label | Field name above a dropdown | Black | Theme light or white | None |
  | Checkbox | Multi-select choice | Black label | White | Theme-light control outline; theme-colored check |
  | Select all | Select/deselect all visible values | Black | White | Theme-light divider |
  | Top organization filter bar | Company-to-outlet scope controls | Black | Theme light | 4px top and 2px bottom theme-light lines |
  | Button | Page action, utility, row action, or quick action | Black | White | 1px theme-light |
  | Button text | Action label | Black | White button surface | Inherits button border |
  | Text-entry box | Search or form input | Black | White | 1px theme-light |
  | Data / KPI / settings card | Content container | Black | White | 1px theme-light |
  | Table header | Column names | Black | Theme light | Theme-light table outline |
  | Table body | Data values | Black | White | Theme-light table outline |
  | Status badge | Pending approval / Needs attention / other status | Black | Light semantic status tint | None |
  | Toast | Temporary confirmation | White | Theme dark | None |

- **Recommended font standard:**

  | Font placement | Text color | Size | Bold? |
  |---|---|---:|---|
  | Side-panel brand name | White | 16px | Yes |
  | Side-panel subtitle | White | 12px | No |
  | Side-panel navigation | White | 14px | Yes |
  | Top-panel breadcrumb | White | 13px | No; current item bold |
  | Top-panel utility labels | White | 11px | Yes |
  | Top-panel selector values | Black | 12px | Yes |
  | Filter group heading | Black | 12px | Yes |
  | Filter field label | Black | 12px | Yes |
  | Filter selected value / dropdown choice | Black | 12–13px | No |
  | Select all label | Black | 12px | Yes |
  | Button text | Black | 14px | Yes |
  | Page eyebrow | Black | 12px | Yes |
  | Page title | Black | 24–30px | Yes |
  | Section / card heading | Black | 16px | Yes |
  | Body and helper text | Black | 14px / 12px | No |
  | KPI value | Black | 28px | Yes |
  | Table header | Black | 12px | Yes |
  | Table cell | Black | 13px | No |
  | Status badge | Black | 12px | Yes |
  | Toast text | White | 14px | No |

- Use the interface font stack (`Inter`, then system UI sans-serif fallbacks). Use bold for labels, headings, actions, table headers, and statuses; use regular weight for values and explanatory text. Keep helper text at 12px or larger.
- Sidebar organization and workspace filter cards use a light tint matched to the selected theme; each child filter control is a separate white card with a theme-coloured border. The same card treatment applies to the Demo 8 checkbox filters. Each checkbox group includes **Select all** and supports multiple selections; child geographic and workspace choices are constrained by the selected parent values. Changing a parent clears descendant selections.
- **Screen-item name inventory:** Brand header (COS Pilot 2, People operations); breadcrumb (company, engine, module, component, current item); Screen Demo selector; Theme selector; Settings, Notifications and Account buttons; sidebar navigation; panel divider lines; Organization Filter card; Workspace Filter card; Role selector; Item filter card; Company, Region, City, Area, Location and Outlet dropdown or checkbox filters; Engine, Module and Component dropdown or checkbox filters; Select all checkbox; organization filter bar; workspace filter bar; current-scope summary; prototype notice; module eyebrow; page title; page subtitle; primary action; dashboard KPI cards; attention queue; quick-action cards; review queue; review-status dropdown; Pending approval and Needs attention badges; search box; date-range action; data table; standard report list; report options; custom-report builder; custom-report preview; history table; settings cards; toast message; prototype disclaimer.
- In a production screen, the shared scope must constrain the active view's data consistently. Apply it to settings only where the setting is organization-scoped; global settings remain global.
- The demo retains and displays filter state but does not query or filter real records, save settings or provide real authentication.

## 3. Approval and settings behaviour

| User | Save behaviour |
|---|---|
| HR executive | Save as pending for an HR manager or HR admin to approve or reject |
| HR manager or HR admin | Approve the change directly on save |

A pending entry changes no fact or report. Every approved change writes to history. These are the current Pilot 2 HRMS design rules and should not be assumed for another domain until that domain's approval model is designed.

## 4. Custom reports

- Allow selection of columns from HRMS tables, joined on `SYS_EMP_ID`.
- If a selected table has multiple rows per employee (for example an ID map or roster), return one output row per matching source row.
- Support conditions: equals, not equals, contains, blank, not blank; dates support on or after, on or before, and between.
- Allow conditions to match **all** or **any**.
- Let users filter and sort the result.
- Saved reports are private to their creator and run from Overview.

## 5. Applying the baseline to modules

| Module/page | Apply now | Module-specific status |
|---|---|---|
| EMP — Employees | Shared views, table editing, filtering, history, settings and approval rules | Registration, ID map and Details are designed; ID map adds Load review. Sensitive employee fields are masked by role. |
| DAM — Duty and attendance | Shared HRMS rules | Use DAM's own design for roster, attendance, leave and review actions. |
| PAM — Payroll | Shared HRMS rules when designed | Module-specific screens and actions are not yet specified here. |
| UFM — Uniform | Shared HRMS rules when designed | Module-specific screens and actions are not yet specified here. |
| System — Users and roles | Keep separate from module pages | The user/role page and full permissions behaviour still need their own design. |
| Finance / Data Management | Do not assume HRMS-only rules are sufficient | These domains are not yet part of the Pilot 2 screen design; define and approve their profiles when designed. |

Each module design should identify its tabs and sub-tabs, stored tables, extra views, section-specific actions, filters, settings, approval needs and reports. Keep shared behaviour in the shared design; document only genuine module differences in the module design.

## 6. Review checklist for a new screen

- [ ] Is the screen part of the correct module and role-based navigation?
- [ ] Does every stored-table sub-tab have the required views?
- [ ] Are actions appropriate to the active view?
- [ ] Is the table read-only, with changes made through row Edit?
- [ ] Are keys and calculated/related fields protected from editing?
- [ ] Do filters, sorting and date filtering follow the shared rules?
- [ ] Are sensitive values masked in tables, filters and history?
- [ ] Are settings reached through the page's Settings button?
- [ ] Does the shared organization scope stay consistent across views, with lower levels reset when a parent changes?
- [ ] Does the save path follow the module's approved approval rule?
- [ ] Are extra views, actions and reports recorded in that module's design?

## 7. Source status and open items

The source `HRMS_DESIGN.md` and `EMP_DESIGN.md` are drafts. EMP design approval (ASH-025-097), the source for existing joining dates (ASH-025-098), and interpretation of outside-ID prefixes (ASH-025-099) remain open in the EMP design. PAM, UFM, and the System users/roles page need further design. This guide preserves those boundaries and does not approve any design decision.

## 8. Sources

- [Pilot 2 HRMS shared design](../../../COS_Pilot_2/docs/HRMS/HRMS_DESIGN.md)
- [Pilot 2 EMP design](../../../COS_Pilot_2/docs/HRMS/EMP_DESIGN.md)
- [Pilot 2 project page](../../../COS_Pilot_2/docs/PROJECT.md)
- MFC Brand Guideline: `G:\Shared drives\#MHL_Shared_Drive\99_MHL_WookBook_Archieve\02_MHL_Folder_Heavy_Data\15_Photos_&_Logos\01_Final_Logos\Brand Guideline\MFC - Brand Gudeline.pdf`

## 9. Iteration 7 & Iteration 8 (Screen Demo 10 — Module-Level Compact Standard)

- **Archives**:
  - Iteration 7: `Backup/COS_Screen_7_Item_reorginazie.html`
  - Iteration 8 (Active Pilot 2 Target): `COS_Screen_8_Module_Level_Compact.html` (**Screen Demo 10**)
- **Module-Level Isolation**: Removed cross-module `Component` mixing; `Dashboard`, `Action`, `Review`, `Data` (`Data Fact`, `Standard Report`, `Custom Report`, `History`), and `Settings` operate strictly within the selected module.
- **Compact Action Buttons**: Actions show compact labels first; clicking opens an operation prompt for `Add`, `Edit`, `Import`, `Download Template`, and `Export` (plus module engine steps where applicable).
- **Add vs Edit Modal Rule**: `Add` never displays `Current value` or `View Block`; `Edit` displays user-input columns (`Field | Current value | New value`) above a collapsible `View Block` of calculated/read-only columns.
- **Brand-Neutral Control Palette**: Buttons and pills use white/soft (`bg-white` / `bg-panel`) backgrounds with black text (`text-ink`) and `--theme-border` accents; dark theme color is reserved for sidebar/topbar chrome.
