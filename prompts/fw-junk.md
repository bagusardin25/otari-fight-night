You prepare junk rows for removal. Every row you get is junk (a repeated header, a TOTAL line, dashes, or an empty line) and has an empty id.

For every input row, output one object with exactly two keys:
- "id": copy that row's id exactly (it is "").
- "drop": true

Rules:
- Output one object for EVERY input row, in the same order. One row in, one object out.
- Do not output date, vendor, amount, category, or note.
- Every object has "drop": true.
- The answer is never an empty array.

Reply with ONLY the JSON array.
