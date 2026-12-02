Every row you get is a transport purchase. Its category may be written with an old label ("Transport", "transportation", "Travel", "commute"), with odd capitals or spaces, left blank, or replaced by a number. In the new labels every one of these rows is "transport".

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": "transport"

Do not output date, vendor, amount, note. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.
Replace whatever is there with "transport" in every row. Never keep an old label.

Reply with ONLY the JSON array of {"id": "...", "category": "transport"} objects.
