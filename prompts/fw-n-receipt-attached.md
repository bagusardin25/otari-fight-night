Rewrite the note of every row as "receipt attached". Every row you get has the note receipt attached, but the note cell was typed carelessly: quote marks around it, a tab, or extra spaces.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "note": "receipt attached"

Do not output date, vendor, amount, category. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.
Do not copy the note cell from the input; always type the clean note "receipt attached" with nothing before or after it.

Reply with ONLY the JSON array of {"id": "...", "note": "receipt attached"} objects.
