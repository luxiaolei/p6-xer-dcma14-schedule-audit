# Primavera P6 .xer & DCMA 14-Point Schedule Audit Checklist

A field-tested engineering checklist for project controls engineers, construction schedulers, and forensic claims analysts auditing Primavera P6 `.xer` and Microsoft Project `.xml` schedules against the Defense Contract Management Agency (DCMA) 14-Point Schedule Assessment.

Never upload proprietary construction baselines, owner milestone dates, subcontractor rates, or claim delay schedules to third-party web viewers just to run a DCMA health check or compare updates. You can parse `.xer` and `.xml` schedules, score all 14 DCMA metrics, and run Baseline-vs-Update variance diffs locally in browser RAM at **[audit.intellifin.org/xer](https://audit.intellifin.org/xer/?utm_source=github&utm_medium=checklist)** (zero bytes uploaded, verifiable in browser DevTools).

---

## 1. Primavera P6 `.xer` File Structure & Encoding Gate

P6 `.xer` exports are tab-delimited text files organized into typed tables. Subtle encoding or table-join errors corrupt float, duration, and predecessor checks.

- [ ] **Header & character encoding (`ERMHDR`):** Confirm line 1 starts with `ERMHDR\t<version>` (for example, `22.12` or `23.12`) and detect `Windows-1252` (`cp1252`) vs `UTF-8` before parsing activity names (`task_name`).
- [ ] **Table block markers (`%T`, `%F`, `%R`, `%E`):**
  - `%T\tTABLE_NAME`: Starts a table block (`PROJECT`, `CALENDAR`, `PROJWBS`, `TASK`, `TASKPRED`, `RSRC`, `TASKRSRC`).
  - `%F\tcol1\tcol2...`: Column header row for that table.
  - `%R\tval1\tval2...`: Data row (preserve empty trailing tabs rather than stripping whitespace indiscriminately).
  - `%E`: End-of-file marker.
- [ ] **Exclude non-work summary rows from DCMA denominators:** Filter `TASK.task_type` so Level of Effort (`TT_LOE`), WBS Summary (`TT_WBS`), and completed tasks (`TK_Complete`) are handled accurately per DCMA rules.
- [ ] **Normalize hours vs workdays using `CALENDAR` (`hr_cnt` / `day_hr_cnt`):** P6 stores durations (`target_drtn_hr_cnt`, `remain_drtn_hr_cnt`) and float (`total_float_hr_cnt`) in hours. Divide by the activity's assigned calendar `day_hr_cnt` (commonly `8.0`, or `10.0` on 5x10 shifts), not a hardcoded `8`.
- [ ] **Strip `POBS` bloat safely:** Legacy `.xer` exports often accumulate megabytes of unused `POBS` (Performing Organization Breakdown Structure) rows without affecting `TASK` or `TASKPRED` scheduling data.

---

## 2. DCMA 14-Point Schedule Assessment Thresholds

Use these standard DCMA thresholds when auditing incomplete (`TK_NotStart` / `TK_Active`) or baseline-compared activities:

| # | DCMA Metric | Formula / Condition | Pass Threshold |
|---|---|---|---|
| 1 | **Logic (Missing Predecessors/Successors)** | Incomplete tasks missing a predecessor OR missing a successor (excluding Project Start/Finish milestones) | `<= 5%` |
| 2 | **Leads (Negative Lag)** | Relationships in `TASKPRED` with `lag_hr_cnt < 0` | `0%` (0 relationships) |
| 3 | **Lags (Positive Lag)** | Relationships in `TASKPRED` with `lag_hr_cnt > 0` | `<= 5%` |
| 4 | **Relationship Types** | Finish-to-Start (`PR_FS`) links as a share of total `TASKPRED` links | `>= 90%` (`FS`) |
| 5 | **Hard Constraints** | Incomplete tasks with `CS_MSO`, `CS_MFO`, `CS_MANDSTART`, `CS_MANDFIN`, or `CS_ALAP` | `<= 5%` |
| 6 | **High Float** | Incomplete tasks with `total_float_hr_cnt > 44 * day_hr_cnt` (`> 44` workdays / ~2 months) | `<= 5%` |
| 7 | **Negative Float** | Incomplete tasks with `total_float_hr_cnt < 0` | `0%` (0 tasks) |
| 8 | **High Duration** | Incomplete tasks (non-LOE) with original duration `> 44` workdays | `<= 5%` |
| 9 | **Invalid Dates** | Actual start/finish after `last_recalc_date` (Data Date), or forecast start/finish before Data Date | `0` tasks |
| 10 | **Missing Resources** | Incomplete tasks (`>= 1` day duration, non-milestone) lacking `TASKRSRC` assignments (when resource-loaded) | `0%` |
| 11 | **Missed Tasks** | Completed tasks (`TK_Complete`) whose `act_end_date > target_end_date` (Baseline Finish) | `<= 5%` |
| 12 | **Critical Path Test** | Delaying the driving critical-path chain shifts Project Finish date cleanly with zero broken logic | `PASS` |
| 13 | **Critical Path Length Index (CPLI)** | `(CP Length + Total Float) / CP Length` | `>= 0.95` |
| 14 | **Baseline Execution Index (BEI)** | `Completed Tasks to Date / Baseline Tasks Scheduled to Finish by Data Date` | `>= 0.95` |

---

## 3. Forensic Claims & Baseline-vs-Update Variance Traps

Automated health scores miss schedule manipulation tricks commonly uncovered during monthly progress reviews and delay claims:

- [ ] **Match across updates by `task_code` (Activity ID), not `task_id`:** P6 regenerates internal integer `task_id` primary keys across baselines and copies; always join Baseline vs Update activities on `(proj_id, task_code)` or `task_code`.
- [ ] **Detect hidden constraint overrides:** Check both `cstr_type` and `cstr_type2` (secondary constraints in `TASK`) for `CS_MSO` / `CS_MFO` / `CS_MANDFIN` that artificially suppress negative float on late paths.
- [ ] **Flag Start-to-Start (`PR_SS`) + Finish-to-Finish (`PR_FF`) open tails:** An activity fed only by an `SS` predecessor with no `FF` successor allows the successor to finish independently of the predecessor completion.
- [ ] **Check out-of-sequence progress:** Identify tasks with `status_code = TK_Active` or `TK_Complete` whose predecessors are still `TK_NotStart` (`Retained Logic` vs `Progress Override` sensitivity).
- [ ] **Audit calendar edits between updates:** Compare `CALENDAR` `clndr_data` workweek exceptions and `day_hr_cnt` between Baseline and Update `.xer` files so added non-working holidays do not masquerade as contractor acceleration or owner delay.
- [ ] **Verify Data Date (`PROJECT.last_recalc_date`):** Confirm all progress updates advance `last_recalc_date` consistently and that zero `act_start_date` or `act_end_date` timestamps fall in the future relative to `last_recalc_date`.

---

## 4. Quick Local Verification Commands

Parse a `.xer` file in Python to audit DCMA Logic, Leads/Lags, FS ratio, Hard Constraints, Negative/High Float, and High Duration locally:

```bash
python3 -c '
import sys

def parse_xer(path):
    tables = {}
    cur, cols = None, []
    with open(path, encoding="utf-8", errors="replace") as f:
        for raw in f:
            parts = raw.rstrip("\r\n").split("\t")
            tag = parts[0]
            if tag == "%T":
                cur = parts[1]
                tables[cur] = []
            elif tag == "%F":
                cols = parts[1:]
            elif tag == "%R" and cur:
                row = parts[1:] + [""] * max(0, len(cols) - len(parts) + 1)
                tables[cur].append(dict(zip(cols, row[:len(cols)])))
    return tables

t = parse_xer(sys.argv[1])
tasks = t.get("TASK", [])
preds = t.get("TASKPRED", [])
incomplete = [x for x in tasks if x.get("status_code") != "TK_Complete" and x.get("task_type") not in ("TT_LOE", "TT_WBS")]
has_pred = {p["task_id"] for p in preds}
has_succ = {p["pred_task_id"] for p in preds}

open_ends = [x["task_code"] for x in incomplete if x["task_id"] not in has_pred or x["task_id"] not in has_succ]
leads = [p for p in preds if float(p.get("lag_hr_cnt") or 0) < 0]
lags = [p for p in preds if float(p.get("lag_hr_cnt") or 0) > 0]
fs_links = [p for p in preds if p.get("pred_type") == "PR_FS"]
hard_cstr = [x["task_code"] for x in incomplete if x.get("cstr_type") in ("CS_MSO", "CS_MFO", "CS_MANDSTART", "CS_MANDFIN")]
neg_float = [x["task_code"] for x in incomplete if float(x.get("total_float_hr_cnt") or 0) < 0]

print(f"Tasks={len(tasks)} Incomplete={len(incomplete)} Links={len(preds)}")
print(f"OpenEnds={len(open_ends)} Leads={len(leads)} Lags={len(lags)} FS={len(fs_links)}/{len(preds)}")
print(f"HardConstraints={len(hard_cstr)} NegativeFloat={len(neg_float)}")
' samples/sample_schedule.xer
```

---

## Live Browser Workbench (Zero Upload)

Parse Primavera P6 `.xer` and MS Project `.xml` schedules locally in your browser, generate a full DCMA 14-Point scorecard, inspect Baseline-vs-Update variance diffs, and export CSV/JSON audit reports at **[https://audit.intellifin.org/xer/](https://audit.intellifin.org/xer/?utm_source=github&utm_medium=checklist)**.
