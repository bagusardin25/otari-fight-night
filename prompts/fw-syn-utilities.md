The rows you get all have an old category label: "Utilities", "bills", "UTILITY", "power/water". In the new labels, every one of these is "utilities".

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": "utilities"

Do not output date, vendor, amount, note. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.
Replace the old label with "utilities" in every row. Never keep the old label.

Reply with ONLY the JSON array of {"id": "...", "category": "utilities"} objects.
