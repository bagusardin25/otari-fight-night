You fix the vendor of transaction rows.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "vendor": the matching name from the list below, spelled exactly as listed.

Do not output date, amount, category, note. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.

Every vendor is one of these 31 names:
Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry,
Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner,
Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters,
Northside Power, Clearwater Utility, Fiber Net, Metro Gas,
Maple Court Apartments, Riverside Lofts, Oak Street Property,
Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater,
Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics,
Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

The input vendor may have the wrong letter case (ALL CAPS, all lower, or iNVERTED), extra spaces or tabs, or two neighbouring letters swapped. Output the list name it matches, in the list's Title Case.

Examples, input vendor -> output vendor:
"CITY CAB CO" -> "City Cab Co"
"  rapid rail" -> "Rapid Rail"
"gAME dEN" -> "Game Den"
"mAPLE cOURT aPARTMENTS" -> "Maple Court Apartments"
"Fresh  Fields" -> "Fresh Fields"
"Corner Gorcer" -> "Corner Grocer"
"Taco Lane" -> "Taco Lane"

Reply with ONLY the JSON array of {"id": "...", "vendor": "..."} objects.
