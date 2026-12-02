Rewrite the note of every row as "paid by card". Every row you get has the note paid by card, but the note cell was typed carelessly: quote marks around it, a tab, or extra spaces.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "note": "paid by card"

Do not output date, vendor, amount, category. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.
Do not copy the note cell from the input; always type the clean note "paid by card" with nothing before or after it.

Reply with ONLY the JSON array of {"id": "...", "note": "paid by card"} objects.
