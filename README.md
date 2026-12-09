# Freshness nudge: scan, estimate, confirm, set nudge

A four-step interactive demo of the freshness part of a meal planner app for busy college students (team stories F1 to F3).

1. **Scan item.** The student adds an item from a (simulated) label scan.
2. **Estimate expiration dates.** Each item gets an estimate marked "Estimated." Soonest expiry is at the top. Items with no known shelf life ask for a date.
3. **Confirm.** The student confirms the list. Editing returns them to step 2.
4. **Set nudge time.** The student sets the time for one dinnertime nudge a day, or turns it off. Nudges use confirmed items only.


## What is real and what is simulated

- **Real:** the estimate rules for items in the lookup table, the "Estimated" label, soonest-first sorting, the rule that unknown items need a date before confirming, the confirm step, and the one-nudge-a-day setting.
- **Simulated:** the label scan (it adds the item you type, with no camera or OCR) and the kitchen, which resets on refresh.

## Notes

- Estimates are guides, not food safety checks. The app never says food is safe.
- Part of a group project for MPCS 51240 Product Management at UChicago
