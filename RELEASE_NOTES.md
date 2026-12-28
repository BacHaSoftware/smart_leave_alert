# Smart Leave Alert - Odoo 20

Module: `bhs_hr_leave_alert`
Version: `20.0.1.0.5`

## Changes

Use Odoo 20 work entry types/calendars; validate allocation periods and balances, including half days and batches.

20.0.1.0.5: the Time Off form no longer replaces a time off type that requires allocation when no allocation covers the chosen dates; saving shows the allocation message, which now names the employee and the time off type. An officer changing the employee still gets the type reselected (paid time off is kept).

This also fixes, on older Odoo 20 builds (e.g. 20.0.20260926), the Access Error on the employee field `country_id` that employees without HR rights got on such a request.

## Verification

20.0.1.0.5: 70 module tests (click-all included) passed on CE and EE; on CE build 20.0.20260926 they passed with the click-all browser steps skipped (no Chrome). Earlier, for 20.0.1.0.4: allocation/leave API checks passed on CE/EE, complete Free suite 203 tests per edition, zero failures or errors.

## Limits

No dedicated cron; real v19 upgrade unverified.
