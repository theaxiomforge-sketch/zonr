# Zonr technical design — pilot

Code baseline: `main` `1026517` (VERIFIED). Pilot behavior: `FRD.md`. This file is the implementation record: architecture, DATA_SCHEMA, ADRs, and the Tracking Plan "How". Security, privacy, AuthN / AuthZ, and Data & Data Retention live in [SECURITY_&_PRIVACY.md](SECURITY_&_PRIVACY.md). Decisions D-067 through D-104 fix the rules they name. S-1 and S-3 are accepted (D-092). S-2 is D-067. S-4, S-5, and S-6 stay UNAPPROVED (`PRD.md` section 4). It is not a deployed service. Henry personally owns the IP. The notice is [LICENSE.md](../LICENSE.md) (D-096). It is not an open-source license.

Labels: VERIFIED, INFERRED, UNKNOWN, PROPOSED. Statute text is UNKNOWN and is not designed here. Route it to RADAR.

## 1. Purpose

Define the records, the states, the transitions, the invariants, the failures, and the permissions for the pilot, including the tenancy principle that is in the schema and not in the product surface.

## 2. Scope

### 2.1 In the pilot design

`Community`, `CommunityConfig`, `Account`, `Session`, `Invite`, `MagicLink`, `GuestPass`, `Vehicle`, `Violation`, `ViolationPhoto`, `TowAuthorization`, `AuditEvent`, `AccessLog`, `ScanEvent`, `DeletionLog`, `Notification`, `AdminAlert`, `GuestLink`. Files for photos and for the signed writing, keyed by `community_id`, private.

### 2.2 Not in the pilot build

A second community's UI, payments, cameras, property-system sync, numbered-spot geometry, deletion or tokenization of a community, and any client of a tow vendor (approved scope, plus `PRD.md` section 8). The mock's module store (`src/services/mockApi.ts`) is the prototype only (VERIFIED). The pilot replaces that seam. It does not extend `tow-dispatched`.

## 3. Success

The schema can hold the pilot community and a second id without a migration of column meanings (PROPOSED, UNAPPROVED, S-6). Permission checks match the PAC ids in `FRD.md`.

## 4. Non-goals

| Non-goal | Reason |
| --- | --- |
| Choose a cloud vendor | Not required to freeze the records. Login is an email magic link (D-097), not a vendor choice |
| Treat RADAR's §22658 list as a legal conclusion | D-104 adopts it as PROPOSED. An attorney confirms it before the pilot goes live |
| Store 75 stall rows | Spots are unnumbered. The count sits on the community profile (D-094) |
| A delete screen for plates, photos, or phones | Purge is a job under the D-103 schedule, not an API a resident calls |

## 5. Records

Every row has `id` and `community_id`. Ids are unique. `community_id` is required (PAC-080). Plates are uppercase with outer spaces removed (PAC-001). On the requests PAC-104 names, authority fields are not taken from the client. Guest-link read, invite acceptance, and the operator bootstrap are the exceptions in I-2.

| Record | Fields | Notes |
| --- | --- | --- |
| Community | `id`, name, region text, home count, guest-spot count | Profile only. The pilot row is Bridgeway HOA, about 700 homes, about 75 guest spots (D-094). Not used as branch logic |
| CommunityConfig | `community_id`, `per_stay_cap`, `per_month_cap`, `month_cap_subject`, `month_window`, `timezone`, `per_day_cap`, `grace_period`, `max_upload_bytes`, `guest_lookup_limit`, `magic_link_lifetime`, guest-rule text | One row per community. Missing row, or a null cap, subject, window, timezone, daily cap, grace, upload maximum, lookup limit, or magic-link lifetime, fails closed. The pilot row stores 72 hours, 4, household, calendar month, `America/Los_Angeles`, and 3 × 24 hours of grace (D-080, D-081, D-084). `per_day_cap` and `magic_link_lifetime` are null (Q-034, Q-041). No column counts a resident's vehicles (D-070). The plate-change limit is D-073, not a column on this row |
| Account | `community_id`, person, email, phone, `unit`, `household_id`, permissions (`resident`, `patroller`, `admin`, `signer`), `moved_out_at`, `deactivated_at`, `legal_hold` | Email is required (D-097). Phone is required when the account has resident (D-087). A guest phone is not a field. One account may hold admin and signer together; they are two permissions (D-093). No account is the tow company. On the requests PAC-104 names, permissions in the body are ignored. A resident's `unit`, `household_id`, and phone are written from the invite at acceptance (PAC-073), not from a pass or vehicle body. An admin correction (PAC-075) changes the account and later passes only. There is no password column. An admin may record move-out or deactivation. Each stores the server time. Plate retention uses the earlier of those two times when both are set. Phone retention uses `moved_out_at` only (D-103). `legal_hold` is the flag in [SECURITY_&_PRIVACY.md](SECURITY_&_PRIVACY.md) section 5.3 |
| Session | `account_id`, `community_id`, `expires_at` | Server-created when a magic link is consumed (D-097). It identifies the account and the community. The server reads permissions from that account. The client does not insert the session or send those fields |
| Invite | `community_id`, email, phone, permissions, `unit`, `household_id`, `expires_at`, token hash, `account_id`, `legal_hold` | Created by an admin of that one community (D-097). A body community that differs is refused, not ignored. Permissions are the allow-list in PAC-073, not the admin's own set. Email is required. Phone, `unit`, and `household_id` are required when `resident` is on that list. The token is at least 128 bits, stored only as a hash, and shown once. Accepting it creates an account in that community only, stores that account on `account_id`, and deletes the phone on this row in that same transaction (PAC-067). The phone then lives only on the Account. An admin of this community may revoke the invite, and that transaction deletes the phone. The expiry job redacts the phone once `now` is past `expires_at`, and keeps it at exactly `expires_at`. The invite row stays after accept, revoke, and that redaction. The docs do not say how long the row is kept, and they do not set the length written into `expires_at`. This record does not invent either period. The accepter cannot send community, permissions, unit, household, email, or phone. `legal_hold` matches PAC-067 |
| MagicLink | `community_id`, account id, token hash, `expires_at`, `used_at` | Issued only for an existing account's email, and only when `magic_link_lifetime` is set (Q-041). Single use. Stored only as a hash. There is no public sign-up path |
| GuestPass | `community_id`, plate, issuer account, `for_account`, `unit`, `household_id`, start, end, status, `created_at`, `revoked_at`, `legal_hold` | `for_account` is the resident the pass is for. Resident and not admin: the session account, and a body value is ignored. Admin, including an admin who also has resident: the named account, which must have the resident permission in this community. Neither resident nor admin: the create is refused (D-082). `unit` and `household_id` are copied from `for_account`. Body copies of those two fields are ignored. There is no phone column (D-087). No stall id. Status stored: `scheduled`, `active`, or `revoked`. `expired` is derived. `created_at` is the server time and is the daily-cap timestamp (D-100). Revoke stores `revoked_at` as the server time (PAC-007). Guest-plate retention uses the earlier of `end` and `revoked_at` (D-103) |
| Vehicle | `community_id`, resident account, `unit`, plate, description, status (`active`, `on_hold`, `removed`), `created_by`, `created_at`, `updated_by`, `updated_at`, `held_by`, `held_at`, `removed_by`, `removed_at`, `legal_hold` | The resident account is the session, and only a session with resident may add, including when that session also has admin (PAC-020, D-067). Admin does not name another account. `unit` is copied from that account. A body `unit` or `household_id` is ignored. Actor and time columns are the session and the server clock for that transition. A body `decided_by`, `held_by`, or `removed_by` is ignored (PAC-104). There is no `decided_by` column. `held_by` and `held_at` stay after a later remove. Status names and these audit columns are PROPOSED names for the transitions D-067 requires. No column counts how many vehicles the account has. Add does not refuse because the account already has vehicles (D-070) |
| Violation | `community_id`, plate, `warning_reason`, `warning_reason_text`, status, warning_at, grace_ends_at, filed_by, `second_warning_at`, `second_warning_reason`, `second_warning_reason_text`, `second_filed_by`, closed_by, `closed_at`, close_reason, `legal_hold`, `had_tow_authorization` | Stored status is `warning` or `closed`. `had_tow_authorization` defaults to false. It becomes true in the same transaction that stores a tow-authorization draft (PAC-050) and is never set back to false. Void and the authorization purge do not change it. The violation row still carries the flag after the authorization row is gone, because an open violation is not aged out. Close reads this flag and does not look for an authorization row (PAC-066). The flag is deleted only when this row is purged, which is after its photos (PAC-065). `closed_at` is the server time of close. It is the clock for photo purge, closed-case phone redaction, and, as a PROPOSED reading of D-101, the violation-row purge (Q-048). The second warning is columns on this row, not a second row (D-085). Grace elapsed is derived from `grace_ends_at`. It is not a status a job must write. `grace_ends_at` is `warning_at` plus 3 × 24 hours (D-084) and does not move when the second warning is filed. `warning_reason` is a required code from the list in PAC-047 (D-076). `warning_reason_text` is required only when that code is `other`, and is empty for every other code. The second-warning reason fields follow the same rule and do not have to match the first (Q-033). An empty or unknown code, `other` with empty text, and text on any other code are refused and that step is not stored. The codes and labels are PROPOSED. At least one photo is required for each step that exists (D-086). `close_reason` is a different field, is required to close, and is not that list (PAC-045). `plate` is the submitted plate, uppercased, with outer spaces removed. It is the plate as recorded at filing. The row has no vehicle id. A later vehicle edit does not change this plate. An open row is not deleted by the age purge, however old `warning_at` is. A closed row is kept 36 calendar months from `closed_at`, and only after its photo files are gone. That clock is a PROPOSED reading of D-101 (Q-048). Henry said 36 months and did not name the clock |
| ViolationPhoto | `community_id`, violation id, step (`first` or `second`), file key, content type, `legal_hold`, `retention_class`, `purge_after` | Content type is the type the server detected. At least one JPEG, PNG, or WebP for each warning step (PAC-041, D-086). `retention_class` and `purge_after` are empty while the violation is open. At close, PAC-066 copies the class from `had_tow_authorization` on the violation. True writes `tow_case` and `purge_after` of `closed_at` plus 36 calendar months. False writes `warning_only` and plus 6 calendar months. `fined_or_disputed`, plus 24 calendar months, is defined and is not written. Close does not look for a tow-authorization row. The photo job uses `purge_after` only. It does not read the violation row, the flag, or a tow-authorization row. Photos of an open violation have no `purge_after` and are not purged by age. No admin action changes the class after closure. None exists |
| TowAuthorization | `community_id`, violation id, plate, status (`draft`, `signed`, or `voided`), signer account, signed_at, artifact key, content type, void_reason, voided_by, voided_at, `legal_hold` | Artifact is the writing the signer uploaded. The authorizer address, if present, stays inside that file. It is not its own column (Q-047). The product does not parse the statute. Content type is server-detected. `plate` is copied from the violation's stored plate at sign time and is not read from the vehicle's current plate. A later vehicle edit does not change it. `signed_at` and `plate` are empty while the status is `draft`. A signed row, and a voided row, are purged 36 calendar months after `signed_at`. Void is only from `signed` (PAC-054), so a voided row always has `signed_at`. `voided_at` is not the purge anchor. An unsigned draft on an open violation is not purged. An unsigned draft whose violation is closed is purged 36 calendar months after that violation's `closed_at` (PAC-065, Q-049). That deletion does not clear `had_tow_authorization` |
| AuditEvent | `community_id`, actor, action, entity type, entity id, `at`, `before`, `after`, optional reason, `legal_hold` | Actor is the session account when a session exists. A release stores the optional reason here and may leave it empty (D-075). Other events leave the reason empty. Bootstrap has no person-named actor (PAC-062). `at` is the server timestamp. `before` and `after` are the values that action changed. A body `before` or `after` is ignored. Those two fields do not store a phone (PAC-067). Append only (PAC-063). Entity type and entity id name the row. On a vehicle create, `before` is empty and `after` holds the plate and description. On a resident plate or description edit, both `before` and `after` hold the plate and description, including a field the edit left unchanged (PAC-023). A plate change is one of these edit events whose normalized plate differs. Admins see all plate changes by reading these events (D-073). There is no second plate-change record. The row stays until its age is past 365 days, then the job in PAC-064 deletes it (D-074). It is not archived |
| Notification | `community_id`, vehicle id, resident account, action (`hold`, `remove`, or `release`), actor, `at`, `email_result`, `text_result` | Written when an admin hold, an admin removal, or a release succeeds (D-072, D-098, D-102, PAC-026). The resident account is the vehicle's. The actor is the admin session. `at` is the server clock. A resident's own removal does not write one. There is no wording column (Q-037) and no phone column. The text uses the account phone at send time and does not copy that number onto this row. `email_result` and `text_result` are not the number. A body cannot set the results. What a failed text does to the email and to any retry is Q-042. No fallback is decided |
| ScanEvent | `community_id`, actor, plate, `at`, `legal_hold` | One row for a patroller or admin plate check. It is not an audit event and not an access log. Purged 90 days after `at` (D-103) |
| AccessLog | `community_id`, actor, action, entity type, entity id, `at`, `legal_hold` | A read of a retained record, such as a photo URL, an export download, or an authorization file. It is not an `AuditEvent`. Purged 12 calendar months after `at`. Whether this store should be the audit log is Q-046 |
| DeletionLog | `community_id`, data class, entity id, action (`purged`, `redacted`, or `held`), `at`, detail | Written by a purge or redaction job, and by invite acceptance and invite revoke when those delete the phone. `purged` is the plain delete. `redacted` is a cleared value whose row stays. `held` means the legal-hold flag blocked that purge or redaction. This log is how a run is verified. These jobs do not delete it |
| AdminAlert | `community_id`, vehicle id, resident account, `at` | One row each time a 4th plate change is refused (D-100, PAC-049). Readable by admins of that community. No delivery channel (Q-038) |
| GuestLink | `community_id`, pass id, token hash, expires_at | `expires_at` is the pass end plus 24 hours (D-088, PAC-009). A revoke is invalid immediately and does not wait for `expires_at`. Raw token is shown once and is at least 128 bits. Lookup uses the hash (PAC-010) |

`month_cap_subject` for the pilot is household (D-081). `month_window` is a calendar month. `timezone` is the IANA name `America/Los_Angeles`, stored as data. A missing row still refuses the create. Code does not assume that zone when the row is missing. The mock's permit `unit` and guest `hostUnit` are strings (VERIFIED, `src/types.ts`). They are not `household_id`.

The month total counts stored passes whose interval overlaps that Pacific calendar month, in any of `scheduled`, `active`, derived `expired`, or `revoked` (D-081). The daily total counts passes whose `created_at` falls on the current calendar day in that timezone, including a pass later revoked (D-100). The daily number is `per_day_cap` and is unset (Q-034). If the household id is missing on `for_account`, the create is refused. The cap subject is `for_account`. When the issuer is an admin, that is the named resident, not the admin, unless the admin account is itself that resident. A later edit of the account does not change ids already stored on a pass (PAC-075). When only the month cap fails, the error is "This household has used its 4 guest passes for this month." When only the daily cap fails, the error is "This household has reached today's guest-pass limit." When both would fail, no row is stored and the sentence is Q-035. A duration over 72 hours returns "This pass is longer than 72 hours." even if a household cap would also fail (D-080).

The plate recorded on a vehicle at time t is the `after` plate on the latest audit event for that vehicle whose action is vehicle create or a plate or description edit, and whose `at` is less than or equal to t. When two such events share `at`, the later appended event is the one that counts. Hold and remove events record status in `before` and `after`. They are not plate events. The vehicle row keeps the current plate and description. While the audit event is still kept, the export can also show the previous and new plate (PAC-023, PAC-060).

The plate that was warned is the `plate` stored on the violation at filing. That field does not point at the vehicle row, and it does not depend on the audit event still existing after 365 days (D-074, D-101). A warning for a plate that no vehicle carried at that time still keeps the submitted plate. Signing copies that same violation plate onto the authorization (PAC-051). That copied plate is on the authorization row. It also remains after the audit event is purged. During the 365 days, the audit history can still be compared with the violation plate. After the audit purge, the violation plate and the authorization plate are the record of what was filed and what was signed. An open violation keeps its plate. The age purge does not delete it. A closed violation's plate is deleted only when that row is past 36 calendar months from `closed_at` and its photo files are already gone (PAC-065). The plate on a signed or voided authorization is deleted with that row 36 calendar months after `signed_at`. An unsigned draft has no signed plate. It is not deleted while the violation is open, and it is deleted 36 calendar months after that violation's `closed_at` (Q-049). The violation clock is a PROPOSED reading of D-101 (Q-048). A warning-only or fined photo can already be gone under its stored `purge_after` (D-103). After that photo purge the violation row still shows its id, plate, reasons, times, filers, grace end, and close reason, and it shows no image (Q-043).

## 6. States and transitions

Clocks in this section are the server clock (PAC-103). No transition below is a tow dispatch.

### 6.1 Guest pass

| From | To | Who or what | Guard |
| --- | --- | --- | --- |
| — | `scheduled` | Resident or admin (D-082) | `start > now`. Caps against `for_account`, config, and PAC-006 |
| — | `active` | Resident or admin (D-082) | `start <= now < end`. Same guards |
| `scheduled` or `active` | `expired` | Read-time comparison | `now >= end`. Not a background job. Not permission (PAC-005). The guest link stays viewable for 24 hours after `end` if the pass is not revoked (D-088) |
| `scheduled` or `active` | `revoked` | Issuing resident, or an admin for any pass in the community (D-082) | Session actor recorded (PAC-007). The guest link becomes the invalid line immediately |

A read treats a stored `scheduled` or `active` row as permission only when `start <= now < end`. When a `scheduled` row enters that window, the read treats it as `active` without a writer. No transition creates a violation.

### 6.2 Vehicle

| From | To | Who | Guard |
| --- | --- | --- | --- |
| — | `active` | Session with resident, including one that also has admin | Own account only. Body status, account, unit, and household are ignored. `created_by` and `created_at` are the session and the server clock. The audit event's `after` holds the plate and description (PAC-020, PAC-062, PAC-101, D-067) |
| `active` | `active` | That vehicle's resident session, including when it also has admin | Plate or description only. Status stays `active`. Refused while `on_hold` (D-069). `updated_by` and `updated_at` are the session and the server clock. The audit event stores `before` and `after` for plate and description. The edit does not change a violation plate or an authorization plate. A plate change counts under PAC-027 (D-073, D-099). The 4th is refused while 3 plate-change events each have age under 30 × 24 hours, and the row stays unchanged. An event at exactly 30 × 24 hours no longer counts. The refused 4th writes an `AdminAlert` (D-100). A description-only edit does not count |
| `active` | `on_hold` | Admin | Any vehicle in the community. `held_by` and `held_at` are the admin session and the server clock. Holding `on_hold` or `removed` is refused (PAC-021, D-067). A successful hold writes a `Notification` with action `hold`, sent by email and by text (D-072, D-098, PAC-026). A later plate check of this vehicle returns status `on_hold` and action `none` (D-077, PAC-034) |
| `active` | `removed` | That vehicle's resident session, or an admin | Resident: own `active` vehicle only (D-069 refuses this while `on_hold`). Admin: any in the community. Row kept. `removed_by` and `removed_at` are the session and the server clock (PAC-025, D-067). An admin removal writes a `Notification` with action `remove`. A resident removal does not (D-072, PAC-026) |
| `on_hold` | `removed` | Admin | Any in the community. Same remove fields. `held_by` and `held_at` stay (PAC-025). Writes a `Notification` with action `remove` (D-072) |
| `on_hold` | `active` | Admin | Release of the hold (D-075, PAC-028). A resident, a patroller, and a signer are refused. `held_by` and `held_at` stay. The audit event stores that admin, the server time, `before` `on_hold`, `after` `active`, and an optional reason. Empty reason is stored. A `Notification` with action `release` is sent by email and by text (D-102). The status `active` is derived from D-069, because resident edits exist only on `active`. Henry can correct that target. The next plate check does not return action `none`. A warning, including the second warning, and a tow authorization are no longer refused because of the hold (D-077) |

D-067 (Henry, 2026-10-23, VERIFIED as his statement): a resident adds, updates, and removes their own vehicle with no admin pre-approval. An admin may remove any registered vehicle in the community or put it on hold. There is no approval status and no admin add of a vehicle for another account. A session without resident is refused on add. The mock still lets a resident save a status of approved (VERIFIED, `PRD.md` section 7). The pilot does not copy that write. `community_id` is required (I-1). D-077 (Henry, VERIFIED as his statement): a plate check of an `on_hold` vehicle returns status `on_hold` and action `none`, and the line is "on hold, don't act". A warning and a tow authorization for that plate are refused while the vehicle stays `on_hold`. There is no dispatch endpoint. Release returns the usual warning and tow rules (PAC-034). D-069 (Henry, VERIFIED as his statement; `PRD.md` section 11.1): a resident cannot edit or remove a vehicle that is `on_hold`, including when that session also has admin. The request is refused and the row stays `on_hold`. Only an admin removing the hold frees that vehicle for resident edits and removal. D-075 (Henry, VERIFIED as his statement): only an admin can release a hold. A resident and a patroller cannot. The edge is `on_hold` to `active`. That target is derived from D-069, which frees the vehicle for resident edits, and those edits exist only while the status is `active`. Henry can correct the target status. Admin removal of an `on_hold` vehicle still sets `removed` (PAC-025) and is a different action from removing the hold. Nothing restores a `removed` row. D-073 (Henry, VERIFIED as his statement; `PRD.md` section 11.1): 3 plate changes per vehicle per 30 days. Enforcement is the refusal. The 1st, 2nd, and 3rd plate changes in the window are stored. The 4th is refused, the vehicle row is unchanged, and no plate-change audit event is appended. A plate change is a successful edit of that vehicle id whose normalized plate in `after` differs from `before`. Create is not a plate change. A description-only edit is not a plate change. Two vehicles of one resident each have their own count. A later vehicle that reuses a plate after `removed` starts at zero. The window is D-099: rolling, on the server `at` of those plate-change audit events, counting an event while `now - at < 30 × 24 hours`. The event drops out of the count when `now - at >= 30 × 24 hours`, including at exactly 30 × 24 hours. The community timezone is not applied. At that boundary another plate change is allowed if fewer than 3 events still count. The audit row stays until the 365-day purge. Admins already see every plate change: the same audit event stores `before` and `after` plate, the actor, the vehicle id, and `at` (PAC-062). No second log is added. Each refused 4th writes an `AdminAlert` (D-100). The daily guest-pass cap is the other D-100 control, and its number is Q-034. The 30-day count uses only events whose age is under 30 × 24 hours. D-074 purges an audit event only once it is past 365 days, so that job does not remove an event the count still uses, and it does not remove an event that has dropped out at exactly 30 × 24 hours. D-072 (Henry, VERIFIED as his statement): an admin hold and an admin removal each write a `Notification` for that vehicle's resident. A resident removal does not. D-098 sends that notice by email and by text. The wording is Q-037. D-102 uses the same send for a release.

### 6.3 Violation

| From | To | Who or what | Guard |
| --- | --- | --- | --- |
| — | `warning` | Patroller or admin | No other unclosed warning for that plate. At least one photo with step `first`. Grace configured as 3 × 24 hours. `warning_reason` is a code from PAC-047. `warning_reason_text` is non-empty only for `other`. An empty or unknown code, `other` with empty text, and text on another code are refused and no row is stored. If the plate's current non-removed vehicle is `on_hold`, the warning is refused and the error is "on hold, don't act" (PAC-040, PAC-041, PAC-042, PAC-046, PAC-047, D-076, D-077, D-086) |
| `warning` | `warning` | Patroller or admin | Second warning on the same row (D-085, PAC-048). Sets `second_warning_at` and requires its own reason and at least one photo with step `second`. Does not change `grace_ends_at`. Refused while `on_hold`. No minimum gap and no same-reason rule (Q-033) |
| `warning` | `closed` | Filer or admin | `close_reason` required. It is free text and is not the PAC-047 list (PAC-045). The filer of the first warning, or an admin, may close it |

Grace has ended when the stored status is `warning` and `now >= grace_ends_at`. That is a read-time comparison. It is not a stored `grace_elapsed` state and not a job. It does not by itself unlock PAC-050. The second warning must also exist (D-085). It does not hide the warning on plate check (PAC-030, PAC-044).

### 6.4 Tow authorization

| From | To | Who | Guard |
| --- | --- | --- | --- |
| — | `draft` | Signer | Same community, warning not closed, `now >= grace_ends_at`, and `second_warning_at` set. Storing the draft sets `had_tow_authorization` true on the violation in the same transaction. A refusal stores no row and does not change the flag (PAC-050). If the second warning is missing, the error is "A second warning is required before a tow authorization." Refused when the warning's stored plate is the current plate of a non-removed `on_hold` vehicle. The hold error is "on hold, don't act" and wins when both apply (PAC-050, D-077, D-085) |
| `draft` | `signed` | Signer | Artifact stored under PAC-051. No outbound call (PAC-052). The same `on_hold` refusal as the draft (PAC-102, D-077) |
| `signed` | `voided` | Signer or admin | Reason required. Session actor stored. Artifact kept (PAC-054). Does not clear `had_tow_authorization`. There is no transition from `draft` to `voided` |

A void does not delete the warning. Closing the violation does not sign a draft (PAC-102). The unsigned draft then stays until PAC-065, which deletes it 36 calendar months after `closed_at` and does not clear `had_tow_authorization`. A draft on a still-open violation stays.

## 7. Invariants

| Id | Invariant | Label |
| --- | --- | --- |
| I-1 | Every row's `community_id` references a community | PROPOSED |
| I-2 | Pass, vehicle, violation, authorization, export, and config reads and writes take `community_id` and actor from the server session, and permissions from the account that session identifies. Body copies are ignored. Three flows have no session: a guest-link read (token hash, no actor), invite acceptance (token hash; community, permissions, unit, and household copied from the invite; the accepter cannot send them), and the operator bootstrap (out of band, one community, audited) | PROPOSED |
| I-3 | One pass per plate per community that is not revoked and has `now < end`, whether or not it has started. Permission to park is only the in-window case | D-083 |
| I-4 | Pass duration is within 72 hours. The month total is 4 overlapping passes per household per Pacific calendar month, in any of scheduled, active, expired, or revoked. The daily total counts creates on the current Pacific day and its number is unset | D-080, D-081, and D-100. Q-034 is the daily number |
| I-5 | One vehicle that is not `removed` per plate per community. A resident may have any number of vehicles on different plates | PROPOSED for the plate rule (PAC-024). D-070 for the missing resident count |
| I-6 | `active` is written on a resident add, with `created_by` from that session, and again when an admin releases a hold (D-075). `on_hold` is written only by an admin hold, with `held_by` from that admin session. `removed` is written by the resident remove of their own `active` vehicle or by an admin remove, with `removed_by` from that session. A resident cannot edit or remove an `on_hold` vehicle (D-069). No status is written from the body | D-067, D-069, and D-075. Column names are PROPOSED. The return to `active` is derived from D-069 |
| I-7 | The first warning has at least one private photo with step `first` and a `grace_ends_at` of `warning_at` plus 3 × 24 hours. A second warning, when present, has at least one private photo with step `second` | D-084 and D-086 |
| I-8 | A `signed` authorization points at a warning where `grace_ends_at <= signed_at`, `second_warning_at` is set, and the warning was not closed at sign time | D-085. D-104 records the §22658 list as PROPOSED. Whether the statute requires this sequence is not a product conclusion. A California attorney confirms that list before the pilot goes live |
| I-9 | Sign, void, and export do not perform network calls to a tow vendor | PROPOSED |
| I-10 | An audit row is not updated, and a request cannot delete it. `before` and `after` stay as written until the retention job deletes the row. That job deletes the row when its age is past 365 days and does not archive it (D-074, PAC-064) | D-074 |
| I-11 | No column or constant names a person, including Henry, or encodes a committee-member-specific exception. Signer is a permission | PROPOSED |
| I-12 | Guest-spot count is not a foreign key from a pass | PROPOSED |
| I-13 | Photo and authorization bytes are private objects. The storage key is not a public URL. A read checks the privacy table, then uses a short-lived URL and the server's content type | PROPOSED |
| I-14 | A violation's plate, and the plate copied onto a tow authorization at sign time, stay as written. A vehicle edit records the previous and new plate and description on its audit event and does not rewrite those plates. Purging that audit event does not change either stored plate (D-074). An open violation's plate is not deleted by the age purge. A closed violation's plate is deleted only when that row is past 36 calendar months from `closed_at` and its photo files are already gone (PAC-065). The plate on a signed or voided authorization is deleted with that row 36 calendar months after `signed_at`. An unsigned draft is not deleted while its violation is open, and it is deleted 36 calendar months after that violation's `closed_at` (Q-049). There is no unsigned voided draft (PAC-054). The violation clock is a PROPOSED reading of D-101 (Q-048) | D-074 and D-101. Q-048 is the violation anchor. Q-049 is the unsigned draft |
| I-15 | A stored warning has `warning_reason` equal to one code in the PAC-047 list. `warning_reason_text` is non-empty only when that code is `other`, and empty for every other code. A request that does not meet that is refused and writes no warning | D-076. The codes and labels are PROPOSED |
| I-16 | A plate check of a non-removed `on_hold` vehicle returns status `on_hold` and action `none`. No warning and no tow authorization are stored for that plate while the vehicle stays `on_hold` | D-077 |
| I-17 | `had_tow_authorization` on a violation is false until a tow-authorization draft is stored, and then it stays true until the violation row is deleted. The draft and the flag are one transaction (PAC-050). Void does not clear it (PAC-054). Purging the authorization row, including an unsigned draft, does not clear it (PAC-065). The violation row still carries the flag after that purge. Close copies the flag onto each photo and does not look for an authorization row (PAC-066) | PAC-050, PAC-054, PAC-065, PAC-066 |

## 8. Privacy and retention

The D-129 Data & Data Retention schedule, the PII inventory, who can read each class, and the legal-hold rule live in [SECURITY_&_PRIVACY.md](SECURITY_&_PRIVACY.md) section 5. This file does not copy that policy. Purge jobs still have to match PAC-064 through PAC-069 in `FRD.md`. The clocks those jobs use are the ones in the security file. Q-043 through Q-049 stay open.

Adopted pending California attorney review (D-103). Not a legal conclusion. D-074 is unchanged: the audit log is 365 days. D-101 keeps a violation record and a tow authorization for 36 months.

## 9. Failure behavior

| Condition | Result | Label |
| --- | --- | --- |
| Config row missing, or cap, daily cap, grace, month subject, month window, timezone, upload maximum, guest-lookup limit, or magic-link lifetime null | Refuse the create, the warning, the guest lookup, or the magic-link issue. No default of zero and no California timezone default | PAC-100. The pilot row's known values are D-080, D-081, and D-084. Q-034 and Q-041 stay null |
| Photo or writing type, size, or upload fails | No `warning` row, or no `signed` row. The client content type is not stored | PROPOSED, PAC-041, PAC-051 |
| A vehicle request sends `status` of `approved`, `on_hold`, `removed`, or `active` | Ignore the field. Add persists `active`. An edit of an `active` vehicle stays `active`. Hold and remove are not this field | D-067, PAC-101 |
| Body sends `community_id`, actor, `decided_by`, `held_by`, `removed_by`, `before`, `after`, `permissions`, channel, wording, or a send result on a pass, vehicle, violation, authorization, export, or config request | Ignore them. Use the session. The server writes `before` and `after` on the audit event. The server sends the email and the text and stores the two results. No session: refuse. A vehicle has no `decided_by` column. An invite that names another community is refused rather than ignored (D-097) | PAC-104, D-098 |
| Pass or vehicle body sends `unit` or `household_id` | Ignore them. Copy from `for_account` or the vehicle's resident account | PROPOSED, PAC-004, PAC-020 |
| Session has resident and not admin, and the body sends `for_account` | Ignore it. Use the session account | PROPOSED, PAC-004 |
| Session has resident, including a session that also has admin, and the body sends a vehicle resident-account id | Ignore it. Use the session account | D-067, PAC-020 |
| Session without the resident permission calls add vehicle | Refuse. No row. Admin, patroller, and signer do not grant the add | D-067, PAC-020 |
| Resident adds another vehicle on a different plate | Store it. Do not count the account's existing vehicles | D-070, PAC-020 |
| 4th plate change while 3 plate-change audit events for that vehicle each have age under 30 × 24 hours | Refuse. Plate and description on the row stay as they were, including when the request changes both. Do not append a plate-change audit event. Write one `AdminAlert`. An event at exactly 30 × 24 hours is not one of those three | D-073, D-099, D-100, PAC-027 |
| Plate change when fewer than 3 of that vehicle's plate-change events have age under 30 × 24 hours, including when the oldest age is exactly 30 × 24 hours and so no longer counts | Store the plate. Append the audit event with the previous and new plate. Do not write an `AdminAlert`. A description-only edit never enters this count. That event is exactly 30 × 24 hours old, so the 365-day purge does not delete it | D-073, D-099, PAC-027, D-074 |
| Audit event age is 364 days, or exactly 365 days | The retention job leaves it | D-074, PAC-064 |
| Audit event age is past 365 days | The retention job deletes it unless `legal_hold` is set. It does not write a copy. It writes `purged`, or `held`. The violation plate and the authorization plate stay | D-074, PAC-064, I-14, D-103 |
| Admin hold, admin removal, or admin release is accepted | Email and text are both required. One `Notification` is written for that vehicle's resident. What a failed text does to the email, the vehicle change, and any retry is Q-042. No fallback is decided | D-072, D-098, D-102, PAC-026, Q-042 |
| Resident removes their own `active` vehicle | Store `removed`. Do not write a `Notification` | D-072, PAC-025 |
| Second non-removed vehicle for a plate the community already has | Refuse. No second row | PROPOSED, PAC-024 |
| Session has neither resident nor admin and calls create pass | Refuse. No row. A patroller or signer permission does not grant the create | PROPOSED, PAC-004 |
| Admin names a `for_account` that is missing, outside this community, or without the resident permission | Refuse. No pass row | PROPOSED, PAC-004 |
| Hold of an `on_hold` or `removed` vehicle, resident edit or remove of `on_hold`, release by a resident, patroller, or signer, or any edit or remove of `removed` | Refuse. The row is unchanged. A resident cannot edit or remove while `on_hold`, including a session that also has admin (D-069). Admin removal that sets `removed` is allowed on `on_hold` (PAC-025). Only an admin release moves `on_hold` to `active` (D-075) | D-069, D-075, PAC-021, PAC-023, PAC-025, PAC-028 |
| Guest-link read or invite acceptance sends `community_id`, permissions, unit, or household | Ignore them. Guest link uses the token hash and has no actor. Invite acceptance copies community, permissions, unit, and household from the invite row | PROPOSED, I-2, PAC-073 |
| Sign before grace ends, second warning missing, warning closed, or caller is not a signer | Refuse. No artifact is marked signed. No outbound call. Do not wait for a `grace_elapsed` write. The missing-second-warning error is "A second warning is required before a tow authorization." | D-085, PAC-102 |
| Client sends its own timestamp as "now" | Ignore it. Use the server clock | PROPOSED, PAC-103 |
| Id from another community | Not found. Same response as a missing id | PROPOSED, PAC-071 |
| Guest token revoked, unknown, more than 24 hours past the pass end, or over the rate limit | One line, "this link is not valid." No plate | D-088, PAC-009, PAC-010 |
| Guest token for an unrevoked pass at or before 24 hours after the end | Show the plate and "This pass has ended." At exactly 24 hours, still show it | D-088, PAC-009 |
| Public sign-up, or an invite that names another community | Refuse. Store nothing. The sign-up error is "There is no public sign-up." | D-097, PAC-073 |
| Export fails midway | Do not publish a partial archive as complete. Audit the failure | PROPOSED |
| Second violation row while one warning for the plate is unclosed | Refuse. The first warning remains. The second-warning step on that row is a different request | D-085, PAC-046 |
| Warning with a missing, empty, or unknown `warning_reason` | Refuse. No warning row. The error is "Choose a warning reason." | D-076, PAC-047 |
| Warning with `warning_reason` `other` and empty or whitespace-only `warning_reason_text` | Refuse. No warning row. The error is "Describe this warning." | D-076, PAC-047 |
| Warning whose `warning_reason` is not `other` and whose `warning_reason_text` is non-empty | Refuse. No warning row. The text is not stored. The error is "A note is only allowed when the reason is Other." | D-076, PAC-047 |
| Warning for a plate whose current non-removed vehicle is `on_hold` | Refuse. No warning row. The error is "on hold, don't act." Patroller and admin are both refused | D-077, PAC-040, PAC-034 |
| Tow-authorization draft or sign for a warning whose stored plate is an `on_hold` vehicle's current plate | Refuse. No signed row. The error is "on hold, don't act." There is no dispatch endpoint | D-077, PAC-050, PAC-102 |
| Tow-authorization draft or sign when `second_warning_at` is null and the vehicle is not `on_hold` | Refuse. No signed row. The error is "A second warning is required before a tow authorization." | D-085, PAC-050 |
| Pass duration over 72 hours | Refuse. No row. The error is "This pass is longer than 72 hours." | D-080, PAC-003 |
| Household month cap exceeded, and the daily cap is not exceeded | Refuse. No row. The error is "This household has used its 4 guest passes for this month." | D-081, PAC-004 |
| Household daily cap exceeded, and the month cap is not exceeded | Refuse. No row. The error is "This household has reached today's guest-pass limit." | D-100, PAC-004 |
| Both the month cap and the daily cap would be exceeded | Refuse. No row. Which sentence is returned is Q-035 | D-081, D-100, Q-035 |

The mock cannot reject a read (VERIFIED). `updatePermit` copies the request onto the permit (VERIFIED, `src/services/mockApi.ts`). The pilot does not copy that pattern. The UI needs an error state the mock does not have. That screen is in `UX_DESIGN_SPEC.md`.

## 10. Permissions

AuthN / AuthZ, the permissions table, field sources, and not-found reads live in [SECURITY_&_PRIVACY.md](SECURITY_&_PRIVACY.md) section 3. That table is the source of truth. This file does not copy it. Session, invite, magic-link, and guest-link token handling is in that same section. Implementation still has to match PAC-070 through PAC-075 and PAC-104 in `FRD.md`.

## 11. ADR (Architecture Decision Records)

Accepted ADRs are immutable. A later change adds a new ADR. It does not rewrite an accepted one. Status values used here: Accepted (already true of `main`, or already decided by Henry), Proposed (design, not built), TBD (Henry).

### 11.1 Key Architecture Decisions & Trade-offs

| Id | Decision | Context | Alternatives considered | Consequences | Status |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | Ship the public demo as a Vite + React + TypeScript single-page app | `package.json` depends on `react`, `react-dom`, and `react-router-dom`. Scripts are `vite`, `tsc && vite build`, and `vite preview`. There is no server framework | A server-rendered app, or a native mobile app. Neither is in this repo | The demo is a static bundle. It cannot enforce server AuthZ. Pilot AuthZ cannot reuse this client-only seam | Accepted. VERIFIED on `main` `1026517` |
| ADR-002 | Keep demo data in an in-memory module cloned from `src/data/seed.ts` | `src/services/mockApi.ts` holds `let db` and returns delayed clones. Reload restores the seed. There is no database and no migration | Browser storage, or a real database. Neither is in the mock | PAC-090 fails today. The pilot must replace this seam. It must not extend `tow-dispatched` | Accepted for the mock. VERIFIED |
| ADR-003 | Route the demo with `HashRouter` and Vite `base` `/zonr/` | `src/main.tsx` wraps the app in `HashRouter`. `vite.config.ts` sets `base: "/zonr/"`. Pages URLs are `/zonr/#/...` | `BrowserRouter` with a Pages fallback. Not what the repo does | Deep links work on GitHub Pages without a rewrite rule. The pilot host may choose a different router. That choice is TBD (Henry) | Accepted for the demo. VERIFIED |
| ADR-004 | Publish the demo with GitHub Pages from `main` | `.github/workflows/deploy-pages.yml` builds on push to `main` and `workflow_dispatch`, then deploys `dist/`. `.github/workflows/ci.yml` builds pull requests and `main` | Another static host. Not configured | The demo is public. Seed phones are public. Pilot data must not go on this site | Accepted for the demo. VERIFIED |
| ADR-005 | Carry `community_id` on every pilot row and scope access to that id | PRD section 8. PAC-071 and PAC-080. The mock has no `community_id` (VERIFIED) | A separate database per community, or no tenant key until a second HOA exists | A second community does not need a column-meaning migration (S-6, still UNAPPROVED). Every query must filter by the session community | Proposed. Not built |
| ADR-006 | Use an email magic link, with no public sign-up and no password column | D-097. The mock has no login (VERIFIED) | Password login, SSO, or public sign-up. D-097 rejects public sign-up | Magic-link lifetime is Q-041. A person with no email is Q-036. Session TTL after consume is TBD (Henry) | Proposed implementation of D-097. Not built |
| ADR-007 | Store warning photos and the signed writing as private objects, with server-detected types | PAC-041, PAC-051, I-13. The mock stores `photoCount` and a fixed GPS string, and no file (VERIFIED) | Public URLs, or trusting the client content type | Reads need a privacy-table check and a short-lived URL. Object-store vendor is TBD (Henry) | Proposed. Not built |
| ADR-008 | Do not choose a cloud vendor, database engine, email vendor, or SMS vendor in this design freeze | TDD section 4 non-goal. `package.json` has no such SDK. D-098 and D-102 require email and text, and do not name a vendor | Name a vendor now. That would invent a fact | Host, encryption at rest, and subprocessors stay TBD (Henry) in `SECURITY_&_PRIVACY.md` | Accepted as a freeze. Vendor choice remains TBD (Henry) |

## 12. DB and Data Schema (`DATA_SCHEMA`)

### 12.1 What exists in the repository

VERIFIED at `1026517`: there is no SQL schema, no migration, no ORM, and no database. Persistence is the TypeScript shapes in `src/types.ts`, held in memory.

| Mock type | Fields | Types in `src/types.ts` |
| --- | --- | --- |
| `Spot` | `id`, `zone`, `status`, `assignedUnit?`, `assignedResident?`, `currentPlate?`, `note?` | strings. `status` is `"open" \| "resident" \| "guest" \| "violation"` |
| `Permit` | `id`, `residentName`, `unit`, `plate`, `vehicle`, `permitType`, `status`, `registrationOnFile` | strings, except `registrationOnFile` boolean. `permitType` is `"smart-decal" \| "plate-based" \| "temporary"`. `status` is `"approved" \| "review" \| "revoked"` |
| `GuestSession` | `id`, `guestName`, `hostUnit`, `plate`, `phone`, `durationHours`, `remainingMinutes`, `expiresSoon`, `zone` | strings, numbers, boolean |
| `Violation` | `id`, `plate`, `reason`, `zone`, `action`, `gpsStamp`, `photoCount` | strings and number. `action` is `"warning" \| "citation" \| "tow-watch" \| "tow-dispatched"` |
| `DashboardData` | `stats`, `spots`, `permits`, `guestSessions`, `violations` | arrays of the rows above |

Those mock tables are not the pilot schema. Numbered spots, guest phones, and `tow-dispatched` are out of the pilot.

### 12.2 Pilot schema

PROPOSED. Not implemented. Database engine is TBD (Henry). Types below are logical types so a later migration can map them. They are not a claim that Postgres, SQLite, or any other engine was chosen.

Every table has primary key `id` (unique text or uuid, TBD (Henry) for the id format) and required `community_id`. `community_id` references `communities.id` (I-1). Plates are stored uppercase with outer spaces removed.

Indexes below are PROPOSED from the lookups the FRD already requires. They are not in the repo.

#### `communities`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `name` | text | no | |
| `region` | text | yes | |
| `home_count` | integer | yes | |
| `guest_spot_count` | integer | yes | |

Profile only. The pilot row is Bridgeway HOA, about 700 homes, about 75 guest spots (D-094). Those numbers are data, not constants.

#### `community_configs`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `community_id` | id | no | PK, FK `communities.id` |
| `per_stay_cap` | interval or integer hours | yes | |
| `per_month_cap` | integer | yes | |
| `month_cap_subject` | text | yes | |
| `month_window` | text | yes | |
| `timezone` | text | yes | |
| `per_day_cap` | integer | yes | |
| `grace_period` | interval | yes | |
| `max_upload_bytes` | integer | yes | |
| `guest_lookup_limit` | integer | yes | |
| `magic_link_lifetime` | interval | yes | |
| `guest_rule_text` | text | yes | |

One row per community. A missing row or a null required config fails closed. Pilot values: 72 hours, 4, household, calendar month, `America/Los_Angeles`, grace 3 × 24 hours. `per_day_cap` and `magic_link_lifetime` are null (Q-034, Q-041).

#### `accounts`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `person` | text | yes | |
| `email` | text | no | |
| `phone` | text | yes | required when resident |
| `unit` | text | yes | |
| `household_id` | text | yes | |
| `permissions` | set of `resident`, `patroller`, `admin`, `signer` | no | |
| `moved_out_at` | timestamptz | yes | |
| `deactivated_at` | timestamptz | yes | |
| `legal_hold` | boolean | no | default false |

No password column. Unique (`community_id`, `email`) is PROPOSED so a magic-link lookup has one account. Index (`community_id`, `household_id`) is PROPOSED for the household caps.

#### `sessions`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `account_id` | id | no | FK `accounts.id` |
| `community_id` | id | no | FK `communities.id` |
| `expires_at` | timestamptz | no | |

Session TTL is TBD (Henry). Index (`account_id`) is PROPOSED.

#### `invites`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `email` | text | no | |
| `phone` | text | yes | |
| `permissions` | set of permission names | no | |
| `unit` | text | yes | |
| `household_id` | text | yes | |
| `expires_at` | timestamptz | yes | |
| `token_hash` | text | no | unique |
| `account_id` | id | yes | FK `accounts.id` |
| `legal_hold` | boolean | no | default false |

Invite-row retention is TBD (Henry).

#### `magic_links`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `account_id` | id | no | FK `accounts.id` |
| `token_hash` | text | no | unique |
| `expires_at` | timestamptz | no | |
| `used_at` | timestamptz | yes | |

#### `guest_passes`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `plate` | text | no | |
| `issuer_account_id` | id | no | FK `accounts.id` |
| `for_account_id` | id | no | FK `accounts.id` |
| `unit` | text | yes | |
| `household_id` | text | yes | |
| `start_at` | timestamptz | no | |
| `end_at` | timestamptz | no | |
| `status` | `scheduled` \| `active` \| `revoked` | no | |
| `created_at` | timestamptz | no | |
| `revoked_at` | timestamptz | yes | |
| `legal_hold` | boolean | no | default false |

No phone column. No stall id. `expired` is derived. Index (`community_id`, `plate`) is PROPOSED for PAC-006. Index (`community_id`, `household_id`, `start_at`, `end_at`) is PROPOSED for the month cap. Index (`community_id`, `household_id`, `created_at`) is PROPOSED for the daily cap.

#### `vehicles`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `resident_account_id` | id | no | FK `accounts.id` |
| `unit` | text | yes | |
| `plate` | text | no | |
| `description` | text | yes | |
| `status` | `active` \| `on_hold` \| `removed` | no | |
| `created_by` | id | no | FK `accounts.id` |
| `created_at` | timestamptz | no | |
| `updated_by` | id | yes | FK `accounts.id` |
| `updated_at` | timestamptz | yes | |
| `held_by` | id | yes | FK `accounts.id` |
| `held_at` | timestamptz | yes | |
| `removed_by` | id | yes | FK `accounts.id` |
| `removed_at` | timestamptz | yes | |
| `legal_hold` | boolean | no | default false |

No `decided_by` column. Unique current plate: at most one row per (`community_id`, `plate`) whose status is not `removed` (PAC-024). That unique rule is PROPOSED as a partial unique index. Index (`community_id`, `resident_account_id`) is PROPOSED for the resident's own list.

#### `violations`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `plate` | text | no | |
| `warning_reason` | text | no | |
| `warning_reason_text` | text | no | |
| `status` | `warning` \| `closed` | no | |
| `warning_at` | timestamptz | no | |
| `grace_ends_at` | timestamptz | no | |
| `filed_by` | id | no | FK `accounts.id` |
| `second_warning_at` | timestamptz | yes | |
| `second_warning_reason` | text | yes | |
| `second_warning_reason_text` | text | yes | |
| `second_filed_by` | id | yes | FK `accounts.id` |
| `closed_by` | id | yes | FK `accounts.id` |
| `closed_at` | timestamptz | yes | |
| `close_reason` | text | yes | |
| `legal_hold` | boolean | no | default false |
| `had_tow_authorization` | boolean | no | default false |

No vehicle id. No phone column. Partial unique index on (`community_id`, `plate`) where `status = 'warning'` is PROPOSED for PAC-046.

#### `violation_photos`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `violation_id` | id | no | FK `violations.id` |
| `step` | `first` \| `second` | no | |
| `file_key` | text | no | |
| `content_type` | text | no | |
| `legal_hold` | boolean | no | default false |
| `retention_class` | `warning_only` \| `fined_or_disputed` \| `tow_case` | yes | |
| `purge_after` | timestamptz | yes | |

Index (`violation_id`, `step`) is PROPOSED. Bytes live in private object storage. The vendor is TBD (Henry).

#### `tow_authorizations`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `violation_id` | id | no | FK `violations.id` |
| `plate` | text | yes | empty while `draft` |
| `status` | `draft` \| `signed` \| `voided` | no | |
| `signer_account_id` | id | yes | FK `accounts.id` |
| `signed_at` | timestamptz | yes | |
| `artifact_key` | text | yes | |
| `content_type` | text | yes | |
| `void_reason` | text | yes | |
| `voided_by` | id | yes | FK `accounts.id` |
| `voided_at` | timestamptz | yes | |
| `legal_hold` | boolean | no | default false |

The authorizer address is not a column (Q-047). Index (`violation_id`) is PROPOSED.

#### `audit_events`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `actor_account_id` | id | yes | FK `accounts.id` |
| `action` | text | no | |
| `entity_type` | text | no | |
| `entity_id` | id | no | |
| `at` | timestamptz | no | |
| `before` | json | yes | |
| `after` | json | yes | |
| `reason` | text | yes | |
| `legal_hold` | boolean | no | default false |

Append only. Index (`community_id`, `entity_type`, `entity_id`, `at`) is PROPOSED for plate-change counts. Index (`at`) is PROPOSED for the 365-day purge.

#### `notifications`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `vehicle_id` | id | no | FK `vehicles.id` |
| `resident_account_id` | id | no | FK `accounts.id` |
| `action` | `hold` \| `remove` \| `release` | no | |
| `actor_account_id` | id | no | FK `accounts.id` |
| `at` | timestamptz | no | |
| `email_result` | text | yes | |
| `text_result` | text | yes | |

No phone column. No wording column (Q-037). Retention is TBD (Henry).

#### `scan_events`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `actor_account_id` | id | no | FK `accounts.id` |
| `plate` | text | no | |
| `at` | timestamptz | no | |
| `legal_hold` | boolean | no | default false |

Index (`at`) is PROPOSED for the 90-day purge.

#### `access_logs`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `actor_account_id` | id | yes | FK `accounts.id` |
| `action` | text | no | |
| `entity_type` | text | no | |
| `entity_id` | id | no | |
| `at` | timestamptz | no | |
| `legal_hold` | boolean | no | default false |

Whether this store is the audit log is Q-046.

#### `deletion_logs`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `data_class` | text | no | |
| `entity_id` | id | no | |
| `action` | `purged` \| `redacted` \| `held` | no | |
| `at` | timestamptz | no | |
| `detail` | text | yes | |

These jobs do not delete this table.

#### `admin_alerts`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `vehicle_id` | id | no | FK `vehicles.id` |
| `resident_account_id` | id | no | FK `accounts.id` |
| `at` | timestamptz | no | |

Retention is TBD (Henry). Delivery channel is Q-038.

#### `guest_links`

| Column | Type | Null | Key |
| --- | --- | --- | --- |
| `id` | id | no | PK |
| `community_id` | id | no | FK `communities.id` |
| `pass_id` | id | no | FK `guest_passes.id` |
| `token_hash` | text | no | unique |
| `expires_at` | timestamptz | no | |

Retention policy for every class above is in [SECURITY_&_PRIVACY.md](SECURITY_&_PRIVACY.md) section 5.3. This schema section does not copy that schedule.

## 13. Tracking Plan ("How")

VERIFIED at `1026517`: the app has no analytics SDK, no event client, no batching, and no tracking endpoint. `package.json` lists only React, React DOM, and React Router as runtime dependencies. `src/` has no `localStorage`, cookie, or outbound `fetch` to an analytics host.

| Topic | Fact | Label |
| --- | --- | --- |
| Pipeline | Not implemented | VERIFIED by absence |
| SDK / tooling | None. PostHog, Segment, Amplitude, and similar tools are not in the repo | VERIFIED by absence. Choice is TBD (Henry) |
| Batching | None | VERIFIED by absence. Design is TBD (Henry) |
| PII stripping | None, because no events are emitted | VERIFIED by absence. Required properties in `FRD.md` already omit phone. Plate in an analytics event is TBD (Henry). Default proposal: do not send plate, phone, email, photo bytes, or GPS to analytics |
| Governance | No analytics store and no retention row for analytics events | TBD (Henry) |
| Success metrics | PRD section 4 has no adoption-rate metric. S-1, S-2, and S-3 are operational acceptance, not a tracking dashboard | D-092, D-067 |

The "What" of the Tracking Plan, including the PROPOSED event names, is in `FRD.md`. This section does not add a vendor.

## 14. What the prototype seam implies

VERIFIED: the UI calls `fetchDashboard`, `createGuestSession`, `updatePermit`, `assignSpot`, and `createViolation` in `mockApi.ts`. `createGuestSession` assigns the first open numbered spot in the zone. The React state assigns every open spot in that zone. The pilot does not reuse `assignSpot` or that guest-create assignment (numbered spots are out, PAC-008). It does not reuse a violation action enum that includes `tow-dispatched`. A new client replaces that module. The five-function list is not the pilot API.

## 15. Questions


Decisions are in `PRD.md` section 11.1. D-069 resolves Q-021: a resident cannot edit or remove an `on_hold` vehicle, and only an admin removing the hold frees it for those actions. D-070 resolves Q-022: a resident may register any number of vehicles, and add does not count that account's vehicles. D-073 resolves Q-023: 3 plate changes per vehicle per 30 days, refused on the 4th, and admins see those changes on the existing audit events. D-072 resolves Q-024: an admin hold and an admin removal each write a `Notification`. A resident removal does not. D-074 resolves Q-025: an audit event is kept for 365 days and deleted once it is past that age. The plate stored on a violation, and the plate copied onto a tow authorization, stay after that deletion. D-075 resolves Q-026: only an admin can release a hold, and the status becomes `active`. That target is derived from D-069. Henry can correct it. D-076 resolves Q-027: an empty warning reason is refused. `warning_reason` is a required code, and `warning_reason_text` is required only for `other`. The codes and labels are PROPOSED in `PRD.md` section 11.2 and in `FRD.md`. That list is the only PROPOSED part of D-076. D-077 resolves Q-020: a plate check of an `on_hold` vehicle returns status `on_hold` and action `none`, and the line is "on hold, don't act". A warning and a tow authorization for that plate are refused until an admin releases the hold.

Q-001 through Q-032 are resolved in `PRD.md` section 11.1. The only open questions are in `PRD.md` section 11.3. The retention schedule in [SECURITY_&_PRIVACY.md](SECURITY_&_PRIVACY.md) section 5.3 is adopted pending attorney review (D-103). The §22658 list is PROPOSED, with an attorney gate before the pilot goes live (D-104). The plate-change window is D-099. Login is the email magic link in D-097. A closed violation row is kept 36 calendar months from `closed_at` (PROPOSED reading of D-101, Q-048). An open violation is not deleted by age. A signed or voided tow authorization stays 36 calendar months from `signed_at`. An unsigned draft stays while the violation is open and is deleted 36 calendar months from that violation's `closed_at` (Q-049). The audit log stays 365 days (D-074). Warning-only photos are purged from the `purge_after` stored on the photo, and the violation row remains (Q-043). The open questions include Q-048 and Q-049. The warning-reason list stays PROPOSED.
