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

## Second commit: Copilot follow-up (reject, don't strip)

Stripping characters could turn an invalid MRN into another patient's: `9000#0001` became `90000001`, matched that
patient, and `editDeathData()` would then write death data to the wrong record. Now an MRN or date containing a
character outside the allowlist is **rejected** with the usual "Please check your entry!" message
(`unsafeLogicInput()`, called in `editDeathData`, `saveNewEntry` and `determineDateOfTransplant`). `logicValue()` no
longer rewrites anything, and it throws if an unchecked value ever reaches it.

| MRN (the fake record has 90000001) | Commit 1 | Now |
|---|---|---|
| `90000001` | match | match |
| `9000#0001`, `9000'0001` | **matched 90000001** (lookup and death-data edit) | refused |
| `9000-0001` (allowed characters, no such MRN) | not found | not found |

(Tested in-process on local REDCap 17.6.7, project 387, fake record. The staff gate still denies a WebAuth user who is
not on the project.)

## Third commit: strict date parsing (Copilot)

Dates were parsed with `new DateTime($value)` before the allowlist check. `DateTime` also accepts relative
expressions and silently rewrites them: `2019-12-31 +1 day` became `2020-01-01`, which selected the 2020-01-01
transplant and hid the forbidden `+`. Overflow dates such as `2020-02-30` became 2020-03-01. All six date fields now
go through `strictDate()`, which accepts only what the date pickers send (`yyyy-mm-dd`, or `yyyy-mm` for month
fields) or a typed `m/d/yyyy` (`m/yyyy`). Anything else is refused with "Please check your entry! Dates must look
like 2024-01-31."

| DOT (fake record: MRN 90000001, DOT 2020-01-01) | Commit 2 | Now |
|---|---|---|
| `2020-01-01`, `01/01/2020` | match | match |
| `2019-12-31 +1 day`, `2020-01-01T00:00:00` | **match** | refused |
| `tomorrow`, `2020-02-30` | not found (rewritten to another date) | refused |
