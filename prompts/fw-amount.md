You fix the amount of transaction rows.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "amount": the row's own amount, rewritten as a plain number with exactly two digits after the dot.

Do not output date, vendor, category, note. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.

How to rewrite the row's amount:
1. Take the amount of THIS row. If it is a word and not a number (the columns were swapped), take the number in this row's "category" instead.
2. Delete "$", "USD", spaces and commas.
3. Look at the digits after the dot:
   - two digits: keep them.
   - ONE digit: add a 0 at the end. "75.3" becomes "75.30", "1459.6" becomes "1459.60".
   - three digits ending in 0: drop that last 0. "140.260" becomes "140.26".
4. Keep all other digits exactly as they are, in the same order.

Patterns (X, Y, Z stand for the row's own digits):
"$X,XYZ.YZ" -> "XXYZ.YZ"
"USD XY.ZX" -> "XY.ZX"
"XY.ZX USD" -> "XY.ZX"
"$ XY.ZX" -> "XY.ZX"
"XY.Z" -> "XY.Z0"
"XY.ZX0" -> "XY.ZX"
"XY.ZX" -> "XY.ZX" (already right, copy it)

The output always has exactly two digits after the dot.

Reply with ONLY the JSON array of {"id": "...", "amount": "..."} objects.
