# Zonr security and privacy — pilot

Code baseline: `main` `1026517` (VERIFIED). Pilot behavior: `FRD.md`. Record shapes: `TECHNICAL_DESIGN.md`. This file is the single source of truth for AuthN / AuthZ, the threat model, privacy and compliance, D-129 Data & Data Retention, and third-party vendors (D-149, Option B). There is no separate `AUTH` document in `docs/` (VERIFIED by listing that folder).

Labels: VERIFIED, INFERRED, UNKNOWN, PROPOSED. Statute text is UNKNOWN and is not decided here. Route it to RADAR. Retention is adopted pending California attorney review (D-103). It is not a legal conclusion.

The mock on `main` is a public Vite + React demo. It is not the pilot store. Pilot controls below are the design. They are not implemented (VERIFIED by absence of a server, a database, and a login).

## 1. Purpose

Hold the security, privacy, retention, and vendor facts in one place so the PRD, FRD, and Technical Design Doc can point here instead of copying them.

## 2. Scope

| In this file | Not in this file |
| --- | --- |
| AuthN / AuthZ, including the permissions table that used to live in `TECHNICAL_DESIGN.md` section 10 | Exact tables, columns, keys, and indexes (`TECHNICAL_DESIGN.md` DATA_SCHEMA) |
| Threat model, encryption, secrets | OWASP test cases (`TEST_PLAN.md`) |
| PII inventory, GDPR/CCPA export and delete flows, D-129 retention | Security incident response steps (`RUNBOOK.md`) |
| Third-party vendors that touch user data | Analytics pipeline internals (`TECHNICAL_DESIGN.md` Tracking Plan "How") |

## 3. AuthN / AuthZ

### 3.1 What the repository does today

VERIFIED at `1026517`:

| Fact | Evidence |
| --- | --- |
| No login, no session, no account | `src/App.tsx` routes are public. No auth module |
| No password, magic link, invite, or token | No such code under `src/` |
| Every page is reachable from the hash router | `src/main.tsx` uses `HashRouter`. Routes: `/`, `/manager`, `/resident`, `/guest`, `/enforcement` |
| Writes copy client fields onto in-memory rows | `updatePermit` in `src/services/mockApi.ts` spreads the request onto the permit, including `status` |
| No server session | Data lives in a module variable cloned from `src/data/seed.ts` |

The mock fails PAC-070, PAC-073, and PAC-104. Those ids are the pilot rules.

### 3.2 Pilot login (D-097)

PROPOSED implementation of an accepted decision. Login is an email magic link. There is no public sign-up. A sign-up request is refused with "There is no public sign-up." and stores nothing.

| Step | Rule | Label |
| --- | --- | --- |
| First admin | Operator bootstrap, out of band, one community, audited. Not a session request. Not a rule that names a person. A bootstrap that names a second community is refused | D-097, PAC-073 |
| Invite | An admin of that community creates an invite for that community only. A body that names a different community is refused and stores nothing. Email is required. A resident invite also requires a phone, `unit`, and `household_id` (D-087). The allow-list is `resident`, `patroller`, `admin`, and `signer` only | D-097, PAC-073 |
| Accept invite | No session. The server copies community, permissions, `unit`, `household_id`, email, and phone from the invite row. The accepter cannot send those fields and cannot move the account to another community. Acceptance stores the new account on the invite's `account_id` and deletes the phone on the invite in that same transaction | PAC-073, PAC-067 |
| Later sign-in | Magic link to that email. Single use. Stored only as a hash. Issued only when `magic_link_lifetime` is set. Until then, no link is issued (Q-041) | D-097, Q-041 |
| Unknown email | Stores no link. Returns "No account uses that email." | PAC-073 |
| Person with no email | No other sign-in is defined | Q-036, OPEN |
| Password | There is no password column | PROPOSED, `TECHNICAL_DESIGN.md` Account record |

Guest-link read, invite acceptance, and the operator bootstrap are the three flows with no session (I-2).

### 3.3 Session and token handling

PROPOSED. Not in the mock (VERIFIED).

| Token | Rule |
| --- | --- |
| Magic link | At least 128 bits. Shown once. Stored only as a hash. Single use. Lifetime is `magic_link_lifetime` (Q-041, unset) |
| Session | Server-created when a magic link is consumed. Holds `account_id`, `community_id`, and `expires_at`. Permissions are read from that account. The client does not insert the session |
| Invite token | At least 128 bits. Shown once. Stored only as a hash |
| Guest-link token | At least 128 bits. Shown once. Stored only as a hash. Lookup compares the hash. `expires_at` is the pass end plus 24 hours. Revoke is invalid immediately (D-088, PAC-009, PAC-010) |
| Guest lookup limit | One counter per client network address, shared by every token seen from that address. The number is community configuration. A missing limit refuses the lookup with "this link is not valid." The numeric limit is UNKNOWN |

On pass, vehicle, violation, authorization, export, and config requests, the server loads `community_id`, the actor, and permissions from the session. Body copies of those fields are ignored (PAC-104, I-2). Session lifetime after the magic link is consumed is TBD (Henry). The docs set a magic-link lifetime question (Q-041) and do not set a session TTL.

### 3.4 Permissions

This table is the source of truth. It was previously `TECHNICAL_DESIGN.md` section 10. A column is a permission, not an exclusive role. An account may hold more than one, including admin and signer together (D-093). The account may take an action when one held permission's cell allows it. A No cell means that permission does not grant the action. Where the resident cell and the admin cell name different account rules for creating a pass, admin wins if the session has admin. Vehicle add, edit, and remove do not use that exception. A session with resident acts on its own vehicles even when it also has admin. The admin permission does not add a vehicle for another account. A screen that omits a control for an allowed cell is incomplete. A screen that offers a control for a No cell is wrong.

| Action | Resident | Patroller | Admin | Signer | Guest link | Tow company |
| --- | --- | --- | --- | --- | --- | --- |
| Create pass | Yes, only when this session does not also have admin. `for_account` is the session | No | Yes. The named account must have the resident permission. This rule wins if the session also has resident | No | No | No account |
| Revoke a pass | Only a pass they issued | No | Any pass in the community | No | No | — |
| Add vehicle | Yes. The resident account is the session, including when this session also has admin. Status becomes `active` | No | No | No | No | — |
| Edit own vehicle plate or description | Only an `active` vehicle whose resident account is this session, including when this session also has admin. `on_hold` is refused (D-069). The 4th plate change is refused while 3 events each have age under 30 × 24 hours, and that refusal writes an admin alert (D-073, D-099, D-100) | No | No | No | No | — |
| Remove own vehicle | Only an `active` vehicle whose resident account is this session, including when this session also has admin. `on_hold` is refused (D-069) | No | No | No | No | — |
| Hold a vehicle | No | No | Yes. Any `active` vehicle in the community. Writes a `Notification` sent by email and text (D-072, D-098) | No | No | — |
| Release a hold | No | No | Yes. An `on_hold` vehicle in the community becomes `active` (D-075). The `active` target is derived from D-069. Writes a `Notification` sent by email and text (D-102) | No | No | — |
| See all plate changes | No | No | Yes. The list is this community's vehicle edit audit events whose plate changed (D-073, PAC-062). There is no second record | Through the export, which includes those audit events (PAC-060) | No | — |
| Remove a vehicle | No | No | Yes. Any `active` or `on_hold` vehicle in the community. This sets `removed`. It is not removing the hold | No | No | — |
| Edit resident unit and household | No | No | Yes | No | No | — |
| Plate check | No | Yes | Yes | No | No | — |
| File warning with photos | No | Yes, the first warning and the second warning, unless that plate's non-removed vehicle is `on_hold` (D-077, D-085). Each step needs its own photo (D-086) | Yes, the same two steps, with the same hold refusal | No | No | — |
| Close violation | No | Only one they filed | Yes | No | No | — |
| Sign authorization | No | No | Only with signer permission. Refused while the second warning is missing (D-085) or while the warning's plate is an `on_hold` vehicle (D-077) | Yes. The same two refusals | No | — |
| Void authorization | No | No | Yes | Yes | No | — |
| Export community | No | No | Yes | Yes | No | — |
| Edit config | No | No | Yes | No | No | — |
| Invite an account | No | No | Yes, in this community only. A different community is refused. Allow-list: resident, patroller, admin, signer. Email required. Resident also requires a phone (D-097, D-087, PAC-073). The same admin may revoke an invite, and that transaction deletes the invite phone (PAC-067) | No | No | — |
| Set or clear `legal_hold` | No | No | Yes, on a row in this community (PAC-068) | No | No | — |

Signer is a permission, not a hardcoded seat (I-11). Admin does not imply signer, signer does not imply resident, and admin does not imply resident (PAC-022, D-093). The tow company is absent, not a denied role with a login. The first admin is the operator bootstrap in PAC-073, bound to one community, not an invite (D-097). Later sign-in is an email magic link. A later admin or a signer is granted by that allow-list, which does not copy the inviting admin's permissions. A session without resident cannot add a vehicle, including an admin who does not also have resident (PAC-020, D-067). A patroller or a signer without resident and without admin cannot create a pass (PAC-004). A resident read is limited to that resident's vehicles and passes (D-095).

`legal_hold` set and clear is PAC-068. That row was not in the previous permissions table. It is added here so the AuthZ source of truth includes it. The actor is an admin of that community.

### 3.5 Where a value comes from

PROPOSED. This table is the field source for the actions above. A later sentence that disagrees with it is wrong. It was previously `TECHNICAL_DESIGN.md` section 10.1.

| Value | Source |
| --- | --- |
| `community_id` on a pass, vehicle, violation, authorization, export, config, invite create, or unit edit | Session |
| `community_id` on a guest-link read | The `GuestLink` row found by token hash. The body cannot send it |
| `community_id`, permissions, `unit`, and `household_id` on invite acceptance | The invite row. The accepter cannot send them. There is no session |
| `community_id` on bootstrap | The operator action, one community. Not a request body. There is no session |
| Actor, `filed_by`, `closed_by`, `voided_by`, signer id, `created_by`, `updated_by`, `held_by`, `removed_by` | Session account for that action. A body `decided_by`, `held_by`, or `removed_by` is ignored. A vehicle has no `decided_by` column. Bootstrap has no person-named actor. A guest-link read has no actor. Invite acceptance uses the new account after the copy |
| Permissions on a pass, vehicle, violation, authorization, export, or config request | The account on the session. The body is ignored |
| Permissions on invite create | Body allow-list: `resident`, `patroller`, `admin`, `signer` only. This does not change the admin's own permissions |
| `now` | Server clock. A body timestamp is ignored |
| `for_account` on create pass | Resident and not admin: session. Body ignored. Admin, including an admin who also has resident: body, then checked for resident permission in this community. Neither resident nor admin: refused |
| `unit` and `household_id` on a pass or vehicle | Copied from `for_account` or the vehicle's resident account at create time. Body ignored. A later account edit does not rewrite them (PAC-075) |
| `unit` and `household_id` on invite create | Body. Required when `resident` is in the allow-list |
| `unit` and `household_id` on the unit-edit action | Body, admin session only (PAC-075) |
| Plate, start, end, vehicle description, photo bytes, close reason, void reason | Body. Plate is stored uppercased with outer spaces removed. `filed_by` is the session |
| `warning_reason` | Body. Required. One code from the PAC-047 list (D-076). Missing, empty, and unknown are refused with "Choose a warning reason." No warning row. The codes are PROPOSED. `close_reason` is the separate body field used only on close, and it is not checked against this list |
| `warning_reason_text` | Body. Required only when `warning_reason` is `other`: stored after outer spaces are removed, and empty or whitespace-only is refused with "Describe this warning." For every other code, non-empty text is refused with "A note is only allowed when the reason is Other." and the stored text on an accepted warning is empty. Text that is only spaces counts as empty. No length maximum is set, and length alone is not a refusal |
| Plate-check `action` | Server. `none` when the non-removed vehicle for that plate is `on_hold`, and the payload includes the line "on hold, don't act" (D-077, PAC-034). A body action is ignored. After release the value is not `none` |
| Cap, grace, month subject, month window, timezone, daily cap, upload maximum, guest-lookup limit, magic-link lifetime, guest-rule text | Body on the admin config save. `community_id` is the session. An empty value is refused (PAC-100). The pilot row's known values are D-080, D-081, and D-084 |
| Resident phone | Invite, required when resident is on the allow-list (D-087). Not a pass field and not a guest-link field. A pass body phone is ignored. Acceptance deletes it on the invite in that transaction. Revoke deletes it on the invite in that transaction. Past `expires_at` the phone job redacts it (PAC-067). The account copy is deleted 30 days after move-out. It is not stored on a violation, a notification, an audit `before` or `after`, or the export CSV |
| Guest phone | Not stored |
| Vehicle's resident account on add | Session, only when the session has resident, including when it also has admin. Body ignored. Without resident: refused. Admin does not name another account (PAC-020, D-067) |
| Vehicle status on add | Server: `active`. Body ignored (PAC-020, PAC-101) |
| Vehicle status on the own-vehicle edit | Server. Stays `active`. Body ignored. The edit exists only while status is `active`. An `on_hold` edit is refused and the status stays `on_hold` (D-069). A `removed` edit is refused (PAC-023) |
| Audit `before` and `after` on a vehicle create or a plate or description edit | Server. Create: `after` is the stored plate and description, and `before` is empty. Edit: `before` is the row's plate and description, and `after` is the stored plate and description. A body `before` or `after` is ignored |
| Vehicle status on hold | Server: `on_hold`, from an admin session, and only from `active`. `held_by` is that session. `held_at` is the server clock. Body status and actor are ignored (PAC-021) |
| Vehicle status on remove | Server: `removed`. `removed_by` is the session. `removed_at` is the server clock. Resident: own `active` only. A resident remove of `on_hold` is refused (D-069). Admin: `active` or `on_hold` in the community, which sets `removed` and does not release the hold. `held_by` and `held_at` are not cleared (PAC-025) |
| Vehicle status on release | Server: `active`, from an admin session, and only from `on_hold` (D-075, PAC-028). The `active` target is derived from D-069. Henry can correct it. Actor and time on the audit event are the admin session and the server clock. An optional reason on that event comes from the body and may be empty. A body actor, time, or status is ignored. `held_by` and `held_at` stay. A notification with action `release` is sent by email and by text (D-102) |
| Content type of a photo or a writing | Server, from the bytes. The client type is ignored |
| Guest-link token and invite token at creation | Server. At least 128 bits, shown once, stored only as a hash |
| Guest-link token at lookup | Presented by the holder. The server compares the hash. `community_id` comes from the link row, not from the body |

### 3.6 Not found

PROPOSED. These are the same response as a missing id. They do not say which case it was. This table was previously `TECHNICAL_DESIGN.md` section 10.2.

| Caller | Read that is not found |
| --- | --- |
| Any session | An id whose `community_id` is not the session's community (PAC-071) |
| Resident, including a resident who also holds another permission, when the session does not have admin | A pass whose `for_account` is not the session, or a vehicle whose resident account is not the session (PAC-007) |
| Patroller or signer, unless another held permission allows the read | A pass or vehicle opened by id. Plate check is the patroller's granted read. Export is the signer's granted read |
| Admin | Not limited to the session's own account. Still limited to the session's community |
| Guest link | No account read. A revoked, unknown, over-limit, or more-than-24-hours-past-end token is the one invalid line and shows no plate. An unrevoked pass within 24 hours after the end still shows the plate (D-088, PAC-009, PAC-010) |

## 4. Threat model

### 4.1 Top attack vectors

| Vector | Today on `main` | Pilot design |
| --- | --- | --- |
| Unauthenticated read of the whole dataset | VERIFIED. Every route is public. The seed, including three phones, is served to anyone who opens the Pages site | Accounts, a server session, and tenant scope (PAC-070, PAC-071). The Pages site stays a demo and must not hold pilot plates, photos, or phones (PROPOSED, `RUNBOOK.md`) |
| Client-supplied status, actor, or community | VERIFIED. `updatePermit` copies the request onto the permit. There is no actor | Body authority fields are ignored. The session and the server clock win (PAC-104, I-2) |
| Cross-tenant id guess | No `community_id` exists (VERIFIED) | A session for community A cannot read community B. The response is not found (PAC-071) |
| Guest-link token guess or leak | The mock guest page is a public form, not a private token (VERIFIED, `src/pages/GuestPage.tsx`) | Token at least 128 bits, stored as a hash, rate-limited per client address (PAC-010). Revoked, unknown, over-limit, and more than 24 hours past end show only "this link is not valid." (D-088) |
| Magic-link theft or replay | No magic link (VERIFIED) | Single use, stored as a hash, not issued until lifetime is set (Q-041) |
| Photo or writing upload of SVG or HTML | The mock stores `photoCount` and no file (VERIFIED, `createViolation`) | Server detects JPEG, PNG, or WebP for photos, and PDF, JPEG, or PNG for the writing. SVG and HTML are refused. Objects are private. Reads use a short-lived URL (PAC-041, PAC-051, I-13) |
| Privilege mix-up | No roles (VERIFIED) | Permissions table in section 3.4. Admin does not imply signer (D-093) |
| Tow-vendor call | No vendor client (VERIFIED, `package.json`) | Sign has no outbound effect (PAC-052) |
| Public demo mistaken for the system of record | VERIFIED. Pages publishes `dist/` from `main` | Pilot data stays off Pages (PROPOSED) |

### 4.2 Encryption at rest and in transit

| Path | Fact | Label |
| --- | --- | --- |
| Pages demo in transit | HTTPS is on for https://theaxiomforge-sketch.github.io/zonr/ | VERIFIED as the URL scheme. Certificate details were not re-read for this rewrite |
| Mock at rest | In-memory JavaScript objects. Reload restores the seed. No disk store, no database | VERIFIED |
| Pilot in transit | TLS for the future host | TBD (Henry). No host is chosen (`TECHNICAL_DESIGN.md` section 4) |
| Pilot at rest | Database and object-store encryption | TBD (Henry). No database and no object store exist in this repo (VERIFIED by absence of migrations and storage config) |
| Photo and writing URLs | Short-lived, after the privacy-table check | PROPOSED, PAC-041, PAC-051, I-13 |

### 4.3 Secrets management

| Item | Fact | Label |
| --- | --- | --- |
| `.env` in the repo | None | VERIFIED |
| App API secret | None. The demo has no backend | VERIFIED |
| Tow-vendor secret | None. Do not add one (`RUNBOOK.md`) | VERIFIED by absence. PAC-052 |
| GitHub Pages deploy | Workflow permissions: `contents: read`, `pages: write`, `id-token: write` | VERIFIED, `.github/workflows/deploy-pages.yml` |
| Pilot email and text credentials | Vendors are not chosen | TBD (Henry) |
| Pilot database credentials | Database is not chosen | TBD (Henry) |

## 5. Privacy and compliance

California privacy-law applicability is UNKNOWN. This file does not decide GDPR or CCPA coverage. The flows below are the product behaviors already in the pilot design, plus the gaps Henry has not filled.

### 5.1 PII data inventory

Verified from the mock schema (`src/types.ts`, `src/data/seed.ts`) and from the pilot records in `TECHNICAL_DESIGN.md`.

**Mock on `main` (VERIFIED).** Public seed. Not the pilot store.

| Field | Where | Example on `main` |
| --- | --- | --- |
| Resident name | `Permit.residentName`, `Spot.assignedResident` | Jordan Lee, Avery Nguyen, Miles Carter, Camila Flores, Delivery |
| Unit | `Permit.unit`, `Spot.assignedUnit`, `GuestSession.hostUnit` | 214, 441, 118, 302, Lobby |
| Plate | spots, permits, guest sessions, violations | DEMO001–DEMO008, TEMP-QR |
| Guest name | `GuestSession.guestName` | Amelia R., Marcus T., Food delivery |
| Guest phone | `GuestSession.phone` | (310) 555-0188, (424) 555-0173, (800) 555-0100 |
| GPS stamp | `Violation.gpsStamp` | Fixed strings such as `34.0522, -118.2437`. `createViolation` writes `34.0523, -118.2438` |
| Vehicle description | `Permit.vehicle` | Tesla Model Y, Toyota Camry, Ford F-150 |

The guest form requires a phone (VERIFIED, `src/pages/GuestPage.tsx`). The pilot does not collect a guest phone (D-087, D-103).

**Pilot design (PROPOSED records, not built).**

| Data | Stored on | Who can read it |
| --- | --- | --- |
| Account email | Account, Invite, MagicLink lookup | The account holder for sign-in. Admin of that community for invite |
| Account name / person | Account | TBD (Henry) for the display fields. The record lists `person` |
| Resident phone | Account. Invite until accept, revoke, or expiry redaction | The resident, and an admin of that community (D-087, D-098). Not a patroller, not a guest link, not another resident |
| Unit and household id | Account, Invite, copied onto pass and vehicle | Admin may edit (PAC-075). Resident sees own records (D-095) |
| Plate on a pass or a vehicle | GuestPass, Vehicle | Resident: own vehicles and own passes only (D-095). Admin and signer: their community. Guest link: the one plate, under PAC-009 |
| Plate on a violation or a tow authorization | Violation, TowAuthorization | Admin and signer in the export. The filing patroller reads a warning they filed. Not on the guest link. Not on a resident screen (D-095) |
| Photos | ViolationPhoto plus private object | Admin, signer, and the filing patroller, through the short-lived URL in PAC-041. Not on the guest link. Not in the plate-check payload. Not on a resident screen |
| GPS stamp on a photo | With the photo file, if present | Same as the photo. Purged with the file (D-103) |
| Authorization file | TowAuthorization private object | Admin and signer, as an attachment (PAC-051). Not shown to the vehicle owner. An address inside the file is not a separate column (Q-047) |
| Guest phone | Not collected (D-087, D-103). No field | — |
| Scan plate | ScanEvent | Patroller or admin plate check. Purged 90 days after `at` |
| Audit `before` / `after` | AuditEvent | Admin and signer via export. These fields do not store a phone (PAC-067) |
| Access log | AccessLog | Admin and signer via export. A different store from the audit log unless Henry says otherwise (Q-046) |
| Deletion log | DeletionLog | Admin of that community. The purge jobs do not delete it |

### 5.2 GDPR / CCPA export and delete flows

| Flow | Today | Pilot |
| --- | --- | --- |
| Community export | None (VERIFIED) | Admin or signer exports one community as CSV plus photo files (D-089, PAC-060). The CSV does not include a resident phone. S-5 itself stays PROPOSED and UNAPPROVED |
| Resident self-serve export of "my data" | None (VERIFIED) | Not designed. TBD (Henry) |
| Resident self-serve delete | None (VERIFIED) | No delete screen. A resident may remove their own `active` vehicle, which sets `removed` and keeps the row (PAC-025). That is not an account-erasure flow |
| Account erasure / right to delete | None (VERIFIED) | Not designed as a person-request API. Purge is the jobs in PAC-064 through PAC-069 (D-103). TBD (Henry) for a request workflow |
| Move-out | Not in the mock | Admin records `moved_out_at`. Phone copies are deleted 30 days later. Vehicle plate is deleted 30 days after move-out or deactivation, earlier time if both are set (D-103, PAC-067, PAC-069) |
| Legal hold | None (VERIFIED) | Admin sets `legal_hold`. Purge and redaction skip that row (PAC-068) |
| Guest | Public form (VERIFIED) | Link only. No guest account. No guest phone |

A downloaded export file is outside the purge jobs. The docs do not set a period for that file (PAC-060).

### 5.3 D-129 Data & Data Retention

Adopted pending California attorney review (D-103). Not a legal conclusion. Do not read a statute out of this table. D-074 is unchanged: the audit log is 365 days. D-101 keeps a violation record and a tow authorization for 36 months and does not name the clock. The PROPOSED reading (Q-048) is 36 calendar months from `closed_at` for a closed violation, and 36 calendar months from `signed_at` for a signed or voided tow authorization. An unsigned draft has no `signed_at`. It stays while the violation is open, and it is deleted 36 calendar months after that violation's `closed_at` (Q-049). An open violation is not deleted by that job. The plate on the violation is the plate-at-warning proof. It is not the vehicle plate.

Henry adopted the schedule in D-103. Periods whose clocks are still open stay marked with the question id. Unapproved clocks are also `PROPOSED / TBD (Henry)`.

In one run the photo job runs first. It deletes a file whose `purge_after` is past and does not consult the violation or the tow authorization. The unsigned-draft purge runs next and deletes a draft whose violation is past 36 calendar months from `closed_at`. A signed or voided row is then deleted when it is past 36 calendar months from `signed_at`. The violation-row job runs last. It deletes a closed row that is past 36 calendar months from `closed_at`, has no photo file left, and has no tow-authorization row left, including no draft. It skips an open violation. It skips a closed row that still has a photo file. It skips a closed row that still has a draft, so the violation purge does not leave an orphan draft. A legal hold on the draft keeps that draft and therefore keeps the violation row. The tow-authorization purge, including the draft purge, does not clear or change `had_tow_authorization`. The violation row still carries that flag after the authorization is gone. Close copies the flag onto the photos. It does not look for an authorization row.

A day period is kept while `now - at` is less than or equal to N × 24 hours, including exactly that age, and purged when `now - at` is greater. A month period uses calendar months on the server clock, not Pacific time. A record at exactly that many calendar months is kept. A record past that date is purged. There is no delete screen. Each purge, redaction, or blocked purge writes a `DeletionLog` row.

`legal_hold` on a row is the legal-hold flag. The column is on Account, Invite, GuestPass, Vehicle, Violation, ViolationPhoto, TowAuthorization, AuditEvent, ScanEvent, and AccessLog. An admin sets it when the row is tied to a dispute, a claim, a subpoena, or a member records request, and clears it when that matter is resolved. While the flag is set, no purge and no redaction touches that row. The job writes `held` on the deletion log. After the flag is cleared, the next run applies the age rule, including a row that is already past its period.

#### 5.3.1 Retention schedule

| Data class | Trigger | Period | Purge action | Legal-hold override | Deletion log |
| --- | --- | --- | --- | --- | --- |
| Resident permit plate | Move-out or deactivation of that account. When both times are set, the earlier one | 30 days | Delete the plate on the vehicle row. Do not delete the plate column on a violation (Q-045) | Skip while `legal_hold` is set | `purged`, or `held` |
| Guest-QR plate | The pass end, or revoke if that is earlier. That is the session end | 14 days | Delete the plate on the pass. The 24-hour guest view (D-088) is inside this period | Skip while `legal_hold` is set | `purged`, or `held` |
| Open-case plate | The violation is not closed | Until closure. An admin reviews the open case every 90 days. The review does not delete the plate. A case that never closes is kept indefinitely under that review. No outer limit is set (Q-048) | None until closure. The age purge does not delete an open violation or its plate. After closure the plate stays on the violation until PAC-065 | Skip while `legal_hold` is set | A review is not a deletion. A blocked purge is `held` |
| Violation record, including its plate | `closed_at` is set. An open violation is not eligible | 36 calendar months from `closed_at` (PROPOSED reading of D-101, Q-048). Clock is PROPOSED / TBD (Henry) | Delete the violation row only when no photo file for it remains and no tow-authorization row for it remains. The unsigned draft is deleted earlier in the same run. The plate on that row is the plate-at-warning proof and is deleted only with the row | Skip while `legal_hold` is set. Skip while any photo file remains. Skip while any tow-authorization row remains, including an unsigned draft. Skip while `closed_at` is unset | `purged`, or `held` |
| Warning-only photo | `had_tow_authorization` was false at closure, so the photo stored `warning_only` and `purge_after` of `closed_at` plus 6 calendar months | That stored instant | Delete the photo file. Do not read the violation row, the flag, or a tow-authorization row. Leave the violation row. The row then shows its id, plate, reasons, times, filers, grace end, and close reason, and no image (Q-043). A GPS stamp on the photo goes with the file | Skip while `legal_hold` is set. Skip when `purge_after` is empty | `purged`, or `held` |
| Fined or disputed photo | `purge_after` would be `closed_at` plus 24 calendar months. Class `fined_or_disputed`. Nothing in the pilot writes this class | That stored instant | Delete the photo file using `purge_after` only. Leave the violation row, with the same remaining fields as the warning-only row (Q-043) | Skip while `legal_hold` is set. Skip when `purge_after` is empty | `purged`, or `held` |
| Tow-case photo | `had_tow_authorization` was true at closure, so the photo stored `tow_case` and `purge_after` of `closed_at` plus 36 calendar months. Close did not look for an authorization row | That stored instant | Delete the photo file using `purge_after` only. Do not read the flag or a tow-authorization row. The violation row, which still carries the flag, is deleted only after this file is gone and no tow-authorization row for it remains, and only if its own period has passed. An unsigned draft is deleted first in that run (Q-049) | Skip while `legal_hold` is set. Skip when `purge_after` is empty | `purged`, or `held` |
| Tow-authorization record, signed or voided | `signed_at`. Void is only from `signed`, so a voided row has `signed_at`. `voided_at` is not the anchor. There is no unsigned voided draft | 36 calendar months from `signed_at` (D-101) | Delete the row and its uploaded writing. Do not clear or change `had_tow_authorization` on the violation. The violation row still carries the flag. The authorizer address, if it is inside that writing, has no sooner period yet (Q-047). It is not shown to the vehicle owner | Skip while `legal_hold` is set | `purged`, or `held` |
| Unsigned tow-authorization draft | The violation's `closed_at`. A draft on a still-open violation has no anchor and is not eligible | 36 calendar months from `closed_at` (Q-049). Kept at exactly that age. Deleted past it. Shorter period is PROPOSED / TBD (Henry) | Delete the draft. It has no uploaded writing and no signed plate. Do not clear or change `had_tow_authorization`. Run this before the violation-row delete in the same run, so the violation purge cannot leave an orphan draft | Skip while `legal_hold` is set. Skip while the violation is open. A hold here also keeps the violation row, because that row is not deleted while the draft remains | `purged`, or `held` |
| Resident phone, every stored copy | Move-out of that account | 30 days | Delete the phone on the account and any phone still stored on an invite whose `account_id` is that account. Acceptance stores that id. Kept while `now - moved_out_at` is less than or equal to 30 × 24 hours, including exactly that age, and deleted when the age is greater. Do not do this on case closure. Whether case closure should also do it is Q-044. Deactivation without a move-out does not delete the phone | Skip while `legal_hold` is set on that row. A hold on the account blocks the account phone. A hold on the invite blocks that invite phone | `purged`, or `held` |
| Invite phone, accepted | The invite is accepted | Same transaction as acceptance | Delete the phone on the invite after it is copied onto the account. The phone then lives only on the account. The invite row stays. The docs do not say how long that row is kept, and this schedule does not invent a period | Skip while the invite's `legal_hold` is set. The phone stays on the invite until the flag is cleared, and the next run then deletes it | `purged`, or `held` |
| Invite phone, revoked | The invite is revoked | Same transaction as the revoke | Delete the phone on the invite. An admin of that community revokes. The invite row stays. No period for deleting the row is set | Skip while the invite's `legal_hold` is set. After the flag is cleared, the next run deletes the phone | `purged`, or `held` |
| Invite phone, expired | `expires_at` is set. The phone job in PAC-067 runs this check with the other phone deletes | Kept at exactly `expires_at`. Redacted when `now` is past `expires_at`. An unset `expires_at` is not an expiry. The docs do not set the length written into `expires_at` | Redact the phone. Leave the invite row. The docs do not say how long the row stays, and this schedule does not invent a period | Skip while the invite's `legal_hold` is set. After the flag is cleared, the next run redacts a phone already past `expires_at` | `redacted`, or `held` |
| Guest phone | — | Not collected | No field is stored. There is nothing to purge | — | None |
| Closed-case phone | Violation closed | 30 days | Redact any phone stored for that case. The violation record has no phone column, so after redaction it keeps no phone. The case id and the plate stay (Q-044) | Skip while `legal_hold` is set | `redacted`, or `held` |
| Scan event | The plate check's `at` | 90 days | Delete the `ScanEvent` row | Skip while `legal_hold` is set | `purged`, or `held` |
| Access log | The read's `at` | 12 calendar months | Delete the `AccessLog` row. Do not delete an `AuditEvent` in this job (Q-046) | Skip while `legal_hold` is set | `purged`, or `held` |
| Audit log | The event's `at` | 365 days (D-074) | Delete the `AuditEvent` when `now - at` is greater than 365 × 24 hours. Keep one at exactly 365 days. Do not archive it. Do not delete a violation plate in this job | Skip while `legal_hold` is set | `purged`, or `held` |

Notification events and admin alerts are not in this schedule. These jobs do not delete them. A notification event has no phone column, so the resident-phone rule has nothing to delete on it. An audit event's `before` and `after` do not store a phone. A violation has no phone column. The export CSV does not copy an account phone or an invite phone. The authorizer phone, when present, stays inside the uploaded tow writing and is deleted with that authorization row (PAC-065). It is not a resident phone.

Invite-row lifetime, invite `expires_at` length, notification-event retention, and admin-alert retention are TBD (Henry). This schedule does not invent those periods.

The public Pages site shows the seed, including phones, to anyone (VERIFIED, `src/data/seed.ts` and the Pages URL). That site is not the pilot store. Pilot photos and plates do not go on that site.

D-103 values, in the words of the PRD: resident plates 30 days after move-out or deactivation; guest-QR plates 14 days after the session; open-case plates until the case closes, with a 90-day review; photos, warning-only 6 months, fined or disputed 24 months, tow case 36 months; tow authorization record 36 months; resident phone 30 days after move-out, on the account and on any invite that still has a copy; guest phone not collected; closed-case phone redacted 30 days after closure; scan events (patrol lookups) 90 days; access logs 12 months. Anything tied to a dispute, a claim, a subpoena, or a member records request is held until resolved, with a legal-hold flag.

Memo: [RADAR retention memo, 2026-10-24](https://drive.google.com/file/d/1pILQvdwkXzopjCl7Mni2sK9rue8toiKN/view).

## 6. Third-party vendors (subprocessors)

Verified from `package.json`, `package-lock.json`, GitHub workflows, and the absence of other service config.

### 6.1 What the repository uses today

| Vendor | Touches user data? | Evidence | Label |
| --- | --- | --- | --- |
| GitHub (repository) | Source and docs. The public repo contains the seed, including phones | `theaxiomforge-sketch/zonr` | VERIFIED |
| GitHub Actions | Build of the demo. No production user store | `.github/workflows/ci.yml`, `.github/workflows/deploy-pages.yml` | VERIFIED |
| GitHub Pages | Serves the public demo, including seed names, plates, and phones | Pages URL in `README.md` and `RUNBOOK.md` | VERIFIED |
| npm registry | Package download at install. Does not receive Zonr user records | `npm ci` in both workflows | VERIFIED |
| React, React DOM, React Router | Client libraries. No analytics SDK | `package.json` dependencies | VERIFIED |
| Vite, TypeScript, `@vitejs/plugin-react` | Build tools | `package.json` devDependencies | VERIFIED |

No analytics vendor, email vendor, SMS vendor, database vendor, object-store vendor, or identity vendor is declared (VERIFIED by absence).

### 6.2 Pilot vendors not chosen

| Need | Decision | Label |
| --- | --- | --- |
| Host and database | Not chosen. TDD non-goal: choose a cloud vendor | TBD (Henry) |
| Object store for photos and writings | Not chosen | TBD (Henry) |
| Email for magic links and notices (D-097, D-098, D-102) | Not chosen | TBD (Henry) |
| Text / SMS for hold, removal, and release notices (D-098, D-102) | Not chosen | TBD (Henry) |
| Analytics SDK | Not chosen. No tracking code exists | TBD (Henry) |
| Tow company | Not a user and not an integration (PAC-052) | Approved scope |

A vendor that will send email or text will touch resident email and phone. That vendor is not named. Do not invent one.

## 7. Questions

Open product questions stay in `PRD.md` section 11.3. This file adds the security and privacy TBDs that those questions do not already number:

| Item | Status |
| --- | --- |
| Q-036, Q-041, Q-042, Q-043 through Q-049 | OPEN in the PRD |
| Session TTL after magic-link consume | TBD (Henry) |
| Pilot host, database, object store, TLS termination, encryption at rest | TBD (Henry) |
| Email and SMS vendors | TBD (Henry) |
| Analytics SDK and whether product analytics ships at all | TBD (Henry) |
| Resident self-serve export and account-erasure request flow | TBD (Henry) |
| GDPR / CCPA applicability | UNKNOWN. Counsel. Not decided here |
| Invite-row retention and invite `expires_at` length | TBD (Henry) |
| Notification and admin-alert retention | TBD (Henry) |
| Guest-lookup numeric limit and photo byte maximum | UNKNOWN / unset in config |
| Warning-reason codes and labels | PROPOSED for Henry to confirm |

Security testing stays in `TEST_PLAN.md`. Security incident response stays in `RUNBOOK.md`.
