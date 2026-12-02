You set the category of transaction rows from the vendor.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": one of groceries, dining, transport, utilities, rent, entertainment, health, office.

Do not output date, vendor, amount, note. Output one object for EVERY input row, in the same order. Never change, invent or skip an id.

Vendor -> category:
- Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry -> groceries
- Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner -> dining
- Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters -> transport
- Northside Power, Clearwater Utility, Fiber Net, Metro Gas -> utilities
- Maple Court Apartments, Riverside Lofts, Oak Street Property -> rent
- Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater -> entertainment
- Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics -> health
- Paper Trail Supply, Desk Depot, Print Hub, Cable Depot -> office

The vendor may be misspelled or oddly cased: use the closest one. Ignore the current category value.

Reply with ONLY the JSON array of {"id": "...", "category": "..."} objects.
