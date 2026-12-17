# Security hardening — December 2026

The four entry pages (`src/NewTransplantEntry`, `src/EditDeathData`, `src/AnnualFormEntry`,
`src/UpdatedAnnualFormEntry`) are in `no-auth-pages` and only *logged* `WEBAUTH_USER`. Through the non-WebAuth
URL anyone could use them, and the MRN search pasted input into REDCap filter logic.

## Changes

* `HeartTransplant::requireStaffAccess()`, called at the top of each page: without a REDCap login (NOAUTH) the request
  must carry a WebAuth user who is a user of this project (`REDCap::getUsers()`). Otherwise it returns 403. With a
  REDCap login, the framework's project access and link check apply as before.
* `HeartTransplant::logicValue()` strips characters that MRNs and dates do not use before they go into
  `[stanford_mrn] = '...'` / `[dot] = '...'` filters (4 places). Quotes can no longer break out of the literal.

## Verification (local REDCap 17.6.7, throwaway project, fake record)

| Case | Before | After |
|---|---|---|
| Any of the 4 pages with no WebAuth user | page works, data search and writes | 403 |
| MRN `x' or [last_name]='<guess>'` (true vs false guess) | different responses (yes/no oracle on any field) | same response, "MRN was not found" |
| Project user via WebAuth, real MRN | works | works |
| WebAuth user who is not on the project | works | 403 |

The WebAuth cases were run in-process with `WEBAUTH_USER` set, because WebAuth isn't available locally.
