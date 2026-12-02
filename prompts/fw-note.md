You fix the note of transaction rows.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "note": the fixed note.

Do not output date, vendor, amount, category. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.

A note is either empty or exactly one of: monthly, reimbursable, shared with roommate, receipt attached, paid by card, auto-pay, gift.

The input note may have straight or curly quote marks around it, tabs, or extra spaces, even inside the quotes. Remove the quote marks, then remove every space or tab at the start and the end, then turn double spaces into single spaces. Output the matching value. A note that is empty or only spaces becomes "". Never fill an empty note.

Examples, input note -> output note:
"  monthly" -> "monthly"
"paid  by  card" -> "paid by card"
"gift   " -> "gift"
"'auto-pay'" -> "auto-pay"
"'  receipt attached'" -> "receipt attached"
"   " -> ""
"" -> ""

Reply with ONLY the JSON array of {"id": "...", "note": "..."} objects.
