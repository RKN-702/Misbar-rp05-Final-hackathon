# Bug Reproduction Report — TC3 (`GRACE_HOURS = 0`)

- **Reporter:** Zaid Al-Zuwaid (`zaidooo290`, QA Tester)
- **Date verified:** 2026-12-23 (Asia/Riyadh)
- **Tracking issue:** `#3`
- **Repository:** `https://github.com/RKN-702/rp05-final-hackathon-misbar`
- **Buggy commit reproduced:** `e2e468cdb39d6b8fd85172a3327413594b79e762` (matches teacher starter `Twqedu/rp05-final-hackathon` @ `768736c`)
- **Fix on `main`:** PR `#1` (`d7de8240a26c4b42f06686e575986c1681ad525d`, `GRACE_HOURS = 24`)
- **Affected file & line:** `rules.py`, line 6 (`GRACE_HOURS = 0`)

## Summary

On the initial starter commit (`e2e468c`), a team that drops below `MIN_MEMBERS` (3) is immediately returned as `"cancelled"` even when fewer than 24 hours have passed.

## Expected vs. Actual (on `e2e468c`)

| Case | Call | Expected | Actual (`e2e468c`) | Status |
|---|---|---|---|---|
| **TC3** | `team_status(2, 23)` | `"waiting"` | `"cancelled"` | **FAIL** |
| Extra check | `team_status(2, 0)` | `"waiting"` | `"cancelled"` | **FAIL** |
| TC4 | `team_status(2, 24)` | `"cancelled"` | `"cancelled"` | PASS |
| Active check | `team_status(3, 23)` | `"active"` | `"active"` | PASS |

## Reproduction Output (Python 3.13.18 / pytest 9.0.3)
AssertionError: assert 'cancelled' == 'waiting'
  - waiting
  + cancelled

```text
$ python3 -c "from rules import team_status; print(repr(team_status(2, 23)))"
'cancelled'
