# Production Order Module Pool Design

This document records design decisions for the production order program before implementation.

## Confirmed Decisions

- Program scope focuses on one SAP GUI module pool for production order management.
- Fiori integration is treated as a possible future extension, not the primary implementation target.
- Production result entry may be linked later, but this design prioritizes the module pool flow first.
- Screen layout uses the original single-screen mockup style.
- Screen `0100` contains search conditions, status counts, progress bars, main production order ALV, and lower mapped detail ALV.
- Popup detail screens are not part of the first implementation scope.
- Production order creation is not part of this program.
- Production orders are generated automatically from planned orders before this program handles them.

## Working Program Boundary

- Main program: `SAPMZC3PP0002`
- Local implementation workspace: `Workspace/zc3pp0004`
- Main screen: `0100`
- Primary purpose:
  - Production order inquiry
  - Production order status control
  - Material issue request
  - Production start/end control in SAP GUI for now
  - Finished goods receipt waiting status display
  - Display progress based on production result data when available
- Out of scope:
  - Creating production orders from planned orders

## Open Questions

- Fiori integration event shape
- Exact user-facing message texts for validation, warnings, and success messages
- Final main/lower ALV field catalog column list

## Reference Code

- Implementation reference list: `docs/design/REFERENCE_CODE.md`
- Use that file when handing this design to Claude or another developer.
- The references include local GitHub clone examples for splitter ALV, ALV events, toolbar flow, dual ALV, and production order display patterns.

## Screen 0100 Layout

- Top-left: input-style search conditions.
- Top-right: status count summary.
- Middle: `TOP OF PAGE` search summary.
- Middle: total and daily production progress bars.
- Toolbar: material request, production start, production end, receipt status display.
- Main ALV: production order list.
- Lower area uses a left/right splitter with two ALV grids.
- Lower-left splitter ALV: BOM and routing reference information.
- Lower-right splitter ALV: production result and batch status information.
- BOM and routing are grouped together because they are production reference/standard information.
- Result and batch are separated because they are actual execution/status information.
- Lower-left ALV uses a category column to distinguish `BOM` and `ROUTING`.
- Do not split lower-left into separate BOM and routing grids in the first implementation.
- Lower-right ALV shows multiple rows by production date/batch.
- Lower-right ALV is based primarily on `ZTC3PP0022` production batch and linked `ZTC3PP0016` result data.
- This supports daily production quantity input and cumulative result tracking.
- Main ALV production progress rate uses cumulative actual production quantity:
  - `progress_rate = SUM(ZTC3PP0016-REALPRODQTY by PRODID) / ZTC3PP0012-PRODQTY * 100`
- Inspection/good quantity based progress is not the main progress metric in this program.
- Daily production quantity input may exceed the production order quantity.
- If cumulative `REALPRODQTY` exceeds `ZTC3PP0012-PRODQTY`, allow save but show a warning message.
- Progress rate may display values above 100%.
- Main ALV row selection refreshes the lower splitter ALVs in the same screen.
- Production order hotspot is not required in the first implementation.
- Main ALV uses single-row selection for the first implementation.
- Toolbar actions operate on the currently selected production order row.
- Progress bars display values for the selected production order, not the whole ALV result set.
- Progress bars refresh when the selected main ALV row changes.
- Main ALV column texts use user-facing Korean labels.
- Internal field catalog still uses actual technical field names.
- Main ALV includes receipt status from `ZTC3PP0022-BSTATUS`.
- Receipt status display texts:
  - `01` production in progress
  - `02` inspection in progress
  - `03` receipt waiting
  - `04` receipt completed
  - `05` recall
  - `09` scrapped
- Search target radio buttons:
  - all
  - material request target
  - production target
  - receipt target
- Default search target is material request target.
- Finished product search condition uses `MATCODE`.
- Finished product input should use the existing finished-product search help.
- Finished product search help should restrict choices to finished goods, such as `ZTC3MM0001-MATTYPE = 'FERT'`.
- Work center search condition is included as optional `WCNTR`.
- Blank work center means all work centers.
- Work center filtering may use `ZTC3PP0022-WCNTR` when batch exists, or routing `ZTC3PP0007-WCNTR` for planned/routing reference.
- Status count summary is calculated after applying the current search conditions.
- Status count summary should match the same base result set used by the main ALV before the radio target filter narrows the display, unless the selected radio is explicitly intended to show only one subset.
- Status count summary displays:
  - total count
  - material request target count
  - production target count
  - production in-progress count
  - receipt target count
- Production in-progress count condition:
  - `ZTC3PP0012-PROGRESS = '2'`
  - or related `ZTC3PP0022-BSTATUS = '01'`
- All filter has no `PROGRESS` status restriction.
- Material request target filter:
  - `ZTC3PP0012-REQ_MSTATUS = '0'`
  - `ZTC3PP0012-PROGRESS = '1'`
- Production target filter:
  - `ZTC3PP0012-REQ_MSTATUS = '2'`
  - `ZTC3PP0012-MSTATUS = '2'`
  - `ZTC3PP0012-PROGRESS = '1'`
- Receipt target filter:
  - `ZTC3PP0012-PROGRESS = '3'`
  - related `ZTC3PP0022-BSTATUS = '03'`

## Status Source Decisions

- Do not use `ZTC3PP0015` in this program.
- Use `ZTC3PP0022-BSTATUS` for production batch receipt status.
- `ZTC3PP0022-BSTATUS = '03'` means finished goods receipt waiting.
- `ZTC3PP0022-BSTATUS = '04'` means finished goods receipt completed.
- `ZTC3PP0012-PROGRESS = '3'` means production completed at order level.
- Receipt waiting is interpreted as `ZTC3PP0012-PROGRESS = '3'` plus related batch `ZTC3PP0022-BSTATUS = '03'`.

## Production Start Decision

- Production start creates a `ZTC3PP0022` production batch.
- Production start updates `ZTC3PP0012-PROGRESS` to `'2'` production in progress.
- New `ZTC3PP0022-BSTATUS` starts as `'01'` production in progress.
- Batch key generation uses `ARRCODE = PB + YYMMDD + MATCODE + sequence`, adjusted to fit the table definition.
- Production start is allowed even if daily production quantity has not been entered yet.
- New batch initializes `ZTC3PP0022-BATCH_QTY = 0`.
- New batch initializes `ZTC3PP0022-GOOD_QTY = 0`.
- New batch uses production order unit as `ZTC3PP0022-UNIT`.
- Production start is allowed once per `PRODID + PROD_DATE`.
- If a batch already exists for the same `PRODID + PROD_DATE` with active status such as `'01'` or `'02'`, block duplicate production start.
- Production start always creates/checks the batch for `sy-datum`.
- Production start date is not user-editable.
- Batch number rule:
  - `ARRCODE = PB + YYMMDD + finished goods MATCODE + 01`
- The material code part uses the finished product material code from `ZTC3PP0012-MATCODE`.
- Finished goods material code is expected to be 10 characters, such as `MK-FT-0012`.
- The batch number fits `ZTC3PP0022-ARRCODE CHAR20` exactly:
  - `PB` 2 + `YYMMDD` 6 + `MATCODE` 10 + sequence `01` 2 = 20.
- The batch sequence suffix is fixed to `01` in the first implementation because production start is limited to one batch per `PRODID + PROD_DATE`.
- Production start requires material request and preparation completion.
- Required start condition:
  - `ZTC3PP0012-REQ_MSTATUS = '2'`
  - `ZTC3PP0012-MSTATUS = '2'`
- If materials are not ready, block production start and show a message.

## Production End Decision

- Production end does not enter production result quantities.
- Production end updates `ZTC3PP0012-PROGRESS` to `'3'` completed.
- Production end updates the active `ZTC3PP0022-BSTATUS` to `'02'` inspection in progress.
- `ZTC3PP0016` result quantities and inspection result are expected from a later result/Fiori flow.
- After result and inspection are accepted, `ZTC3PP0022-BSTATUS` can move to `'03'` receipt waiting.
- Finished goods receipt is owned by MM, not this PP module pool.
- This program only displays receipt waiting/completed status from `ZTC3PP0022-BSTATUS`.
- Do not create MM material documents in this program.
- If daily production quantity has not been entered when ending production, show a warning/confirmation message before continuing.
- Production end is allowed even if cumulative `REALPRODQTY` is below `ZTC3PP0012-PRODQTY`.
- If progress is below 100%, show a warning/confirmation message before ending production.
- Production end targets today's active batch:
  - selected `PRODID`
  - `ZTC3PP0022-PROD_DATE = sy-datum`
  - `ZTC3PP0022-BSTATUS = '01'`
- If no active batch exists for today, show a no-active-batch message.

## Daily Production Quantity Input Decision

- Keep daily production quantity input in `SAPMZC3PP0002`.
- This program may create or update preliminary `ZTC3PP0016` production result data.
- This program writes `ZTC3PP0016-REALPRODQTY` as the reported daily actual production quantity.
- This program does not finalize `GOODQTY`, `ERRORQTY`, inspection result, or backflush.
- Preliminary result status should remain inspection-before/in-progress, such as `ZTC3PP0016-STATUS = '0'` or `'1'`.
- Production result/inspection program is responsible for final `GOODQTY`, `ERRORQTY`, `STATUS`, and backflush.
- Daily quantity input should refresh total and daily progress bars in screen `0100`.
- Daily production quantity is entered through a small popup from screen `0100`.
- Popup displays:
  - `PRODID`
  - `MATCODE`
  - production date
  - daily target quantity `PLANQTY`
  - input field for `REALPRODQTY`
  - `QUNIT`
- Save creates or updates `ZTC3PP0016` preliminary result:
  - `PERFORMID`
  - `PRODID`
  - `MATCODE`
  - `PLANT`
  - `PRODQTY`
  - `PLANQTY`
  - `REALPRODQTY`
  - `QUNIT`
  - `STATUS = '0'` or `'1'`
- `ZTC3PP0016-STATUS` values follow the table definition:
  - `0` inspection not started
  - `1` inspection in progress
  - `2` passed
  - `3` failed
- Daily quantity input saves `ZTC3PP0016-STATUS = '0'`.
- Production end changes existing preliminary result status to `ZTC3PP0016-STATUS = '1'` when applicable.
- Daily target quantity `PLANQTY` comes from daily/line-level planning data.
- First source for `PLANQTY`:
  - `ZTC3PP0011-PRODID = ZTC3PP0012-PRODID`
  - `ZTC3PP0011-PLANQTY`
  - `ZTC3PP0011-UNIT`
- If needed for MPS tracing, `ZTC3PP0020-PLANQTY` can be referenced through MPS/MRP linkage, but first implementation should prefer `ZTC3PP0011` because it already contains `PRODID`.
- Daily production quantity is one preliminary result per production order per production date.
- Uniqueness rule: `PRODID + production date`.
- If a preliminary `ZTC3PP0016` record already exists for the same `PRODID` and date, update `REALPRODQTY` instead of creating another result line.
- Progress display uses the current saved value for that date and total saved `REALPRODQTY` for the order.
- Daily production quantity can be edited after production end until inspection/result confirmation.
- Editing is allowed while related batch `ZTC3PP0022-BSTATUS = '02'` and result `ZTC3PP0016-STATUS` is not final.
- After inspection/result confirmation, daily production quantity should no longer be editable in this program.
- Daily production quantity input requires today's batch to exist.
- Allowed batch statuses for daily quantity input:
  - `ZTC3PP0022-BSTATUS = '01'`
  - `ZTC3PP0022-BSTATUS = '02'`
- If today's batch does not exist, block input and ask user to start production first.
- Production date input in the daily quantity popup defaults to `sy-datum`.
- Production date remains editable by the user.
- Daily quantity save validates that a batch exists for the selected `PRODID + input production date`.

## Material Issue Request Decision

- Material issue request quantities are not recalculated from BOM in this program.
- MRP already calculates required material quantities before production order processing.
- Material issue request should use the MRP reservation result quantity as the source quantity.
- BOM and routing data remain display/reference data for selected production order mapping.
- Source quantity table is `ZTC3PP0023` stock reservation.
- `ZTC3PP0023` has no direct `PRODID`; connect through production order `PPLANID`.
- Lookup path:
  - `ZTC3PP0012-PPLANID`
  - `ZTC3PP0010-PPLANID`
  - `ZTC3PP0010-MRPNO`
  - `ZTC3PP0023-MRPNO`
- Material request line source:
  - `ZTC3PP0023-MATCODE` -> `ZTC3PP0014-MATCODE`
  - `ZTC3PP0023-RESV_QTY` -> `ZTC3PP0014-ISSUEQTY`
  - `ZTC3PP0023-UNIT` -> `ZTC3PP0014-UNIT`
  - `ZTC3PP0023-REQ_DATE` -> `ZTC3PP0014-NEEDBYDATE`
  - `ZTC3PP0012-PRODID` -> `ZTC3PP0014-PRODID`
- On material request creation, update `ZTC3PP0012-REQ_MSTATUS` to `'1'` request in progress.
- Prevent duplicate request lines by `ZTC3PP0014-PRODID + ZTC3PP0014-MATCODE`.
- If a request line already exists for the same production order and material, skip it.
- If all reservation lines already have request lines, show an already-created message and do not insert.
- Material request creation does not decrease actual inventory.
- Actual raw material inventory consumption is handled later by backflush at production result confirmation.
- Material request button processes one selected production order.
- For the selected production order, create all missing raw material request lines from the linked reservation rows at once.
- Multi-production-order batch request is out of first implementation scope.
- After material request creation, refresh the main ALV using the current search target filter.
- If current filter is material request target, the processed order disappears from the list because `REQ_MSTATUS` changes from `'0'` to `'1'`.
- After material request creation, update `ZTC3PP0012-REQ_MSTATUS = '1'`.
- Do not update `ZTC3PP0012-MSTATUS` in this program after material request creation.
- `MSTATUS` is updated later by MM material preparation processing.

## Transaction Decision

- Each toolbar action commits only its own completed business unit.
- Material request creation inserts all missing `ZTC3PP0014` lines and updates `ZTC3PP0012-REQ_MSTATUS`, then commits.
- Production start updates `ZTC3PP0012-PROGRESS` and creates `ZTC3PP0022`, then commits.
- Daily production quantity input creates or updates preliminary `ZTC3PP0016`, then commits.
- Production end updates `ZTC3PP0012-PROGRESS`, updates `ZTC3PP0022-BSTATUS`, and updates preliminary `ZTC3PP0016-STATUS` when applicable, then commits.
- If any DB operation in an action fails, roll back the whole action and show an error message.
- Do not commit inside ALV event methods; event methods delegate to FORM routines.

## Local Workspace Name

- Local development workspace/folder name: `zc3pp0004`.
- Keep implementation artifacts for this program under that local workspace when creating source files.

## MM Material Request Response

- MM treats `ZTC3PP0014` as the raw material issue request queue.
- MM program reads `ZTC3PP0014` where `ISSUEFLAG = 'N'`.
- MM checks available stock from MM inventory tables before confirming preparation.
- In the first design, MM preparation completion updates request status only, not inventory consumption.
- MM sets `ZTC3PP0014-ISSUEFLAG = 'Y'` for prepared/completed request lines.
- If some lines remain `ISSUEFLAG = 'N'`, keep `ZTC3PP0012-REQ_MSTATUS = '1'` and `ZTC3PP0012-MSTATUS = '1'`.
- If all request lines for a `PRODID` are `ISSUEFLAG = 'Y'`, update:
  - `ZTC3PP0012-REQ_MSTATUS = '2'`
  - `ZTC3PP0012-MSTATUS = '2'`
- This PP program displays the updated request/material preparation statuses but does not perform MM stock movement.

## Backflush Responsibility

- Backflush is not executed by `SAPMZC3PP0002`.
- Backflush should run at production result confirmation, not at material request creation.
- Raw material consumption should use production result quantity, generally `ZTC3PP0016-REALPRODQTY`.
- Finished goods receipt quantity should use good quantity, generally `ZTC3PP0016-GOODQTY`.
- After result confirmation and backflush completion, the batch may move to `ZTC3PP0022-BSTATUS = '03'` receipt waiting.
- Waste quantity still consumes raw material.
- Production result save/confirmation should validate or calculate:
  - `ZTC3PP0016-REALPRODQTY = ZTC3PP0016-GOODQTY + ZTC3PP0016-ERRORQTY`
- Backflush raw material consumption quantity should be based on `REALPRODQTY`, not `GOODQTY`.
- Finished goods receipt readiness should be based on `GOODQTY`.
- Recommended backflush quantity formula when using reservation:
  - `consume_qty = ZTC3PP0023-RESV_QTY * ZTC3PP0016-REALPRODQTY / ZTC3PP0012-PRODQTY`
- Production result save and backflush should be one transaction in the result program:
  - save `ZTC3PP0016`
  - create raw material issue documents / reduce MM inventory
  - update `ZTC3PP0022-BATCH_QTY`
  - update `ZTC3PP0022-GOOD_QTY`
  - update `ZTC3PP0022-BSTATUS = '03'`
  - commit only when all steps succeed

## Layout Alternatives

### Option A: Single Screen Detail

- Screen `0100` contains search conditions, status counts, main ALV, and lower detail ALV.
- Fewer screens and simpler demo flow.
- Main screen can become dense.
- Decision: selected for first implementation.

### Option B: Popup Detail

- Screen `0100` focuses on search conditions, status counts, and production order list.
- Detail, material request, and start/end actions open popup screen `0110`.
- Main screen is cleaner, but implementation needs popup PBO/PAI and GUI resource cleanup.
- Mockup: `production_order_popup_flow_mockup.html`
- Decision: reference only, not first implementation.
