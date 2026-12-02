Every row you get has an empty note (it may hold only spaces or a tab).

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "note": ""

Do not output date, vendor, amount, category. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.
Do not copy the note cell from the input and never invent a note; always output the empty string "".

Reply with ONLY the JSON array of {"id": "...", "note": ""} objects.
