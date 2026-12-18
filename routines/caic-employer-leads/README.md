# CAIC employer leads routine

A daily cloud scheduled task (09:17 IST) that finds 5 to 7 companies hiring "AI generalist" style roles
(Kolkata first, then remote India), finds a way to contact them, and prepares a pitch asking them to post
on the Calcutta AI Club jobs board. It never contacts anyone itself.

- `PROMPT.md` is the source of truth for the routine's instructions. Edit it here first, then paste it into the routine.
- **Store:** a Google Drive folder, "CAIC Employer Leads". The routine writes one new Sheet per day ("YYYY-MM-DD leads").
  It never edits old Sheets, so a `status` you set there is never overwritten.
- **Duplicate check:** a Drive full-text search inside the folder for each company (O(candidates), not O(history)).
  The `00 - Already on board or flagged` Sheet seeds the companies that must never be pitched.
- **Outputs:** Gmail drafts for leads with a HIGH or MEDIUM email, WhatsApp text for the rest, and one digest email to the owner.
- **Connectors needed:** Indeed, Gmail, Google Drive.

## Known limits
- The Drive connector can create files but not edit their contents. That's why there's one file per day instead of a single master sheet.
- The cloud sandbox blocks arbitrary websites, so contacts come from WebSearch, not page fetches. Every contact carries its source and a confidence.
- No fee figures go in outreach. Fee and terms wording goes through the club partners.

Placeholders: `<OWNER_EMAIL>` (digest recipient) and `<LEADS_FOLDER_ID>` (Drive folder id) are filled in on the live routine only, not committed.
