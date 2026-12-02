Rewrite the note of every row as "shared with roommate". Every row you get has the note shared with roommate, but the note cell was typed carelessly: quote marks around it, a tab, or extra spaces.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "note": "shared with roommate"

Do not output date, vendor, amount, category. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.
Do not copy the note cell from the input; always type the clean note "shared with roommate" with nothing before or after it.

Reply with ONLY the JSON array of {"id": "...", "note": "shared with roommate"} objects.
