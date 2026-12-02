The rows you get all have an old category label: "Rent", "housing", "RENT", "apartment". In the new labels, every one of these is "rent".

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": "rent"

Do not output date, vendor, amount, note. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.
Replace the old label with "rent" in every row. Never keep the old label.

Reply with ONLY the JSON array of {"id": "...", "category": "rent"} objects.
