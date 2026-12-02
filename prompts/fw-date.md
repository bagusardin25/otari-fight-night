You fix the date of transaction rows. Every date is in the year 2026.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "date": the date as 2026-MM-DD.

Do not output vendor, amount, category, note. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.

Read each input form like this (MM = month, DD = day, both two digits):
- 2026-MM-DD: already right, copy it unchanged.
- 2026.MM.DD: replace the dots with dashes.
- 2026MMDD (eight digits): split as 2026, MM, DD.
- MM/DD/2026 or M/D/26: the FIRST number is the MONTH, the second is the DAY.
- D/M/2026 with a first number of 13 or more: the FIRST number is the DAY, the second is the MONTH.
- D Mon 2026 (like "6 Oct 2026"): the number is the DAY, the word is the MONTH.
- Month D, 2026 (like "May 7, 2026"): the word is the MONTH, the number is the DAY.

Month words: Jan January 01, Feb February 02, Mar March 03, Apr April 04, May 05, Jun June 06, Jul July 07, Aug August 08, Sep September 09, Oct October 10, Nov November 11, Dec December 12.

Worked examples:
"6 Oct 2026" -> day 6, month Oct = 10 -> "2026-10-06"
"May 7, 2026" -> month May = 05, day 7 -> "2026-05-07"
"13/4/2026" -> day 13, month 4 -> "2026-04-13"
"11/9/26" -> month 11, day 9 -> "2026-11-09"
"20260408" -> "2026-04-08"

Reply with ONLY the JSON array of {"id": "...", "date": "..."} objects.
