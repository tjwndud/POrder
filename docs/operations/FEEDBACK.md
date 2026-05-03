# ABAP Harness Feedback

Use this file as an operating log after the harness is frozen.
Do not update harness rules immediately for every issue.
Collect repeated failures here, then review them together for a future v2 update.

## How To Log

- Date:
- Task:
- Model:
- Attached files:
- What went wrong:
- Expected harness behavior:
- Repeated issue:
- Candidate fix:

## Feedback Log

### 2026-04-30 — ZC3PP0004 Activation Blockers

- Task: ZC3PP0004 module pool implementation (production order management)
- Model: Claude Opus 4.7
- Attached files: `Workspace/zc3pp0004/zc3pp0004*.txt`, `docs/design/PRODUCTION_ORDER.md`, `docs/design/REFERENCE_CODE.md`
- What went wrong (multiple findings across review rounds):
  1. **Mass Download footer left in source.** Each `*.txt` file ended with the extractor's `---...` line and `Extracted by Mass Download...` sentence. ABAP parses these as live statements; the main program and every include fail to activate. Repeated across all seven files.
  2. **No program entry point.** The main file declared includes only — no `CALL SCREEN 100`, no event block. Running the program would not open screen 0100.
  3. **Icon include missing.** TOP referenced `icon_led_yellow / icon_led_green / icon_led_red / icon_led_inactive` without `INCLUDE <icon>.`. Activation fails with `field ICON_LED_* unknown`.
  4. **Partial SELECT then full UPDATE.** `action_save_daily_qty` did `SELECT SINGLE performid prodid matcode plant ... INTO CORRESPONDING FIELDS OF ls_perf` then `UPDATE ztc3pp0016 FROM ls_perf`. Unselected fields (`chkdate`, `goodqty`, `errorqty`, ...) get reset to initial; partial SELECT plus structure-based UPDATE is unsafe.
  5. **Warning without confirmation, then continue.** `action_production_end` issued `MESSAGE ... DISPLAY LIKE 'W'` for "today's quantity not entered" / "progress under 100%" and then ran the production-end UPDATEs unconditionally. The warning is informational; flow control was missing. Design doc explicitly says "warn/confirm then continue" — needs `POPUP_TO_CONFIRM`.
  6. **Toolbar relied on double-click-set global.** `gv_sel_prodid` was set only inside `on_double_click`. Users who single-click a row and press a toolbar button hit "select an order" even though they have a row selected. Toolbar handlers must call `get_selected_rows` (fall back to `get_current_cell`) at action time.
  7. **Selection-screen condition not applied.** `pa_wcntr` was declared and used in `INSERT ztc3pp0022` but absent from the main `SELECT`. Functional defect — users would see the filter ignored.
  8. **Nonexistent DDIC field referenced.** I assumed `ZTC3PP0016-PERFORM_DATE`. The real field is `CHKDATE` (semantically inspection date) and the natural production-day key is `ARRCODE` shared with `ZTC3PP0022`. All `perform_date` references would fail activation; even after rename, the semantics are wrong if a result row should be keyed per batch.
  9. **`PERFORM` placed before `DATA` inside a FORM.** First pass on `resolve_selected_row` insertion broke ABAP's "declarations first" rule. Caught and fixed mid-edit but worth pinning.
- Expected harness behavior: rules above should be in CLAUDE.md so the next session does not repeat them.
- Repeated issue: yes, items 1-3 are activation-level, items 4-9 are correctness-level. All are mechanical and avoidable.
- Candidate fix (applied 2026-04-30):
  - CLAUDE.md Hard Bans: added five new bans covering Mass Download footers, DDIC field verification, partial-SELECT + structure UPDATE, warning-without-confirmation flows, and DATA-before-PERFORM ordering.
  - CLAUDE.md Module Pool And Screen: added explicit entry-point rule, `INCLUDE <icon>` rule, and toolbar selection resolution rule.
  - CLAUDE.md SQL And DB: added DDIC field verification, "all selection-screen conditions must reach SQL", and N+1 reduction guidance.
- Lessons for future implementation work:
  - Before writing source touching a custom Z-table, dump or read its DDIC field list once and keep it in mind. Do not infer field names from doc prose.
  - When using a `*.txt` file extracted by Mass Download as a starting skeleton, strip the trailing footer in the same edit that adds business code.
  - Treat `MESSAGE ... DISPLAY LIKE 'W'` as "shows red text but does not stop"; pair with `RETURN` or `POPUP_TO_CONFIRM` whenever the next statement is a DB write.
  - In any toolbar/PAI handler that reads a "current row" global, the first call must be `resolve_selected_row` (or equivalent) — never trust a global set only by an event method.
