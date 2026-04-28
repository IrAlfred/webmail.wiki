# Test Plan — Issue [#1031](https://github.com/cypht-org/cypht/issues/1031)

## Environment

| Field              | Value |
|--------------------|-------|
| **Cypht version**  |       |
| **PHP version**    |       |
| **Mail server**    |       |
| **OS (tester)**    |       |
| **Browser**        |       |
| **Date**           |       |

## Status Legend

| Symbol | Meaning    |
|--------|------------|
| ✅     | Pass       |
| ❌     | Fail       |
| ⚠️     | Partial    |
| 🔵     | Blocked    |
| ⬜     | Not Tested |

## Severity Legend

| Label    | Meaning                                  |
|----------|------------------------------------------|
| Critical | Data loss, auth bypass, crash            |
| Major    | Feature broken, no workaround            |
| Minor    | Feature broken, workaround exists        |
| Low      | Cosmetic or edge-case issue              |

## Prerequisites

- Attachments folder must be owned by the web server user:
  ```bash
  sudo chown -R www-data /path/to/attachments/
  ```
- User settings folder must be owned by the web server user:
  ```bash
  sudo chown -R www-data /path/to/user/settings/
  ```
- EWS requires [`garethp/php-ews#v0.11.0-beta`](https://packagist.org/packages/garethp/php-ews#v0.11.0-beta).

---

# IMAP / SMTP

## Server Setup

| Feature                         | Status | Severity | Environment | Notes |
|---------------------------------|--------|----------|-------------|-------|
| Add IMAP_AUTH server in `.env` | ⬜     | Critical |             |       |
| Add IMAP server from Settings| ⬜     | Critical |             |       |
| Add SMTP server                 | ⬜     | Critical |             |       |
| Remove IMAP server              | ⬜     | Major    |             |       |
| Remove SMTP server              | ⬜     | Major    |             |       |


## Authentication

| Feature                        | Status | Severity | Environment | Notes |
|--------------------------------|--------|----------|-------------|-------|
| Login with valid credentials   | ⬜     | Critical |             |       |
| Login with invalid credentials | ⬜     | Critical |             |       |
| Session expiry / auto-logout   | ⬜     | Major    |             |       |
| Logout                         | ⬜     | Major    |             |       |
| 2FA — setup (enable/scan QR)   | ⬜     | Critical |             |       |
| 2FA — login with valid code    | ⬜     | Critical |             |       |
| 2FA — login with invalid code  | ⬜     | Critical |             |       |
| 2FA — disable                  | ⬜     | Major    |             |       |
| Change password (correct current password)        | ⬜     | Critical |             | Expect: success message |
| Change password (wrong current password)          | ⬜     | Major    |             | Expect: "Current password is incorrect" warning |
| Change password (new passwords do not match)      | ⬜     | Major    |             | Expect: "New passwords don't match" warning |

## Profile

> In Cypht, a **Profile** (under Settings → Profiles) groups a name, email address, reply-to, signature, and linked IMAP/SMTP servers into a single sender configuration.

| Feature                                              | Status | Severity | Environment | Notes |
|------------------------------------------------------|--------|----------|-------------|-------|
| Create profile                                       | ✅     | Major    | Windows     |       |
| Edit profile (name, address, reply-to, signature)    | ✅     | Major    | Windows     |       |
| Set profile as default                               | ⬜     | Major    |             |       |
| Delete profile                                       | ✅     | Major    | Windows     |       |
| Delete auto-created profile (expect: warning, profile kept) | ⬜     | Minor    |             | Should show a warning message |
| Duplicate profile rejected (same address + SMTP)     | ⬜     | Minor    |             | Should show a warning message |
| Profile auto-deleted when linked IMAP server removed | ⬜     | Major    |             |       |
| Profile auto-deleted when linked SMTP server removed | ⬜     | Major    |             |       |
| Correct profile shown in compose "From" dropdown     | ⬜     | Major    |             |       |
| Profile signature inserted on compose                | ⬜     | Minor    |             |       |

## Folders

| Feature                                  | Status | Severity | Environment             | Notes |
|------------------------------------------|--------|----------|-------------------------|-------|
| Create top-level folder                  | ✅     | Major    | Windows, Ubuntu, Debian |       |
| Create subfolder (depth 1)               | ✅     | Major    | Windows, Ubuntu, Debian |       |
| Create subfolder (depth 2+)              | ❌     | Major    | Windows, Ubuntu, Debian | Subfolder of a subfolder fails |
| Rename folder                            | ✅     | Minor    | Windows, Ubuntu, Debian |       |
| Rename subfolder                         | ⬜     | Minor    |                         |       |
| Delete empty folder                      | ✅     | Major    | Windows, Ubuntu, Debian |       |
| Delete folder containing subfolders      | ❌     | Major    | Windows, Ubuntu, Debian |       |
| Expand / collapse folder tree            | ⬜     | Minor    |                         |       |
| Folder ACL / permissions                 | ⬜     | Minor    |                         |       |

## Emails

| Feature                              | Status | Severity | Environment             | Notes |
|--------------------------------------|--------|----------|-------------------------|-------|
| Receive emails                       | ✅     | Critical | Windows                 |       |
| Send email (profile exists)          | ✅     | Critical | Windows                 |       |
| Send email (no profile configured)   | ⬜     | Major    |                         |       |
| Reply                                | ⬜     | Critical |                         |       |
| Reply All                            | ⬜     | Critical |                         |       |
| Forward — edit as new message        | ✅     | Major    | Windows, Ubuntu, Debian | See Prerequisites for attachment folder ownership |
| Forward — as message attachment      | ✅     | Major    | Windows, Ubuntu, Debian | See Prerequisites |
| Compose with attachment              | ✅     | Major    | Windows, Ubuntu, Debian | See Prerequisites |
| Save draft                           | ✅     | Major    | Windows                 |       |
| Save draft with attachment           | ⬜     | Major    |                         | See Prerequisites for attachment folder ownership |
| Auto-save draft (compose page)       | ⬜     | Minor    |                         |       |
| Mark as read                         | ✅     | Minor    | Windows                 |       |
| Mark as unread                       | ⬜     | Minor    |                         |       |
| Flag / star message                  | ⬜     | Minor    |                         |       |
| Unflag / unstar message              | ⬜     | Minor    |                         |       |
| Delete message (to trash)            | ⬜     | Major    |                         |       |
| Delete message (permanent)           | ⬜     | Major    |                         |       |
| Move message (same server)           | ⬜     | Major    |                         |       |
| Move message (cross-server)          | ⬜     | Major    |                         |       |
| Copy message                         | ⬜     | Minor    |                         |       |
| Archive message                      | ⬜     | Minor    |                         |       |
| Snooze message                       | ⬜     | Minor    |                         |       |
| Unsnooze message                     | ⬜     | Minor    |                         |       |
| Download message as .eml             | ⬜     | Minor    |                         |       |
| Download attachment                  | ⬜     | Minor    |                         |       |
| Inline message preview               | ⬜     | Minor    |                         |       |
| Search messages                      | ⬜     | Major    |                         |       |
| Block sender (from message headers)  | ⚠️     | Minor    | Windows                 | Requires Sieve support; button click does not block |
| Screen email / Dislike               | ⚠️     | Minor    | Windows                 | Document actual vs expected result |
| Pagination (large mailbox)           | ⬜     | Minor    |                         |       |

## Tags

| Feature                    | Status | Severity | Environment | Notes |
|----------------------------|--------|----------|-------------|-------|
| Add tag to message         | ⬜     | Minor    |             |       |
| Remove tag from message    | ⬜     | Minor    |             |       |
| Edit tag (rename)          | ⬜     | Minor    |             |       |
| Delete tag                 | ⬜     | Minor    |             | Expect: confirmation prompt before deletion |
| Filter message list by tag | ⬜     | Minor    |             |       |

## Sieve Filters

| Feature                           | Status | Severity | Environment                  | Notes |
|-----------------------------------|--------|----------|------------------------------|-------|
| Access Block List page            | ❌     | Major    | Windows                      | HTTP 500 — enable Sieve in Settings → General first |
| Access Block List page            | ✅     | Major    | Ubuntu (server: Debian)      |       |
| Create Sieve filter rule          | ⬜     | Major    |                              |       |
| Edit Sieve filter rule            | ⬜     | Major    |                              |       |
| Delete Sieve filter rule          | ⬜     | Major    |                              |       |
| Block sender via filter           | ⬜     | Major    |                              |       |

## Quota

| Feature                              | Status | Severity | Environment | Notes |
|--------------------------------------|--------|----------|-------------|-------|
| Add quota                            | ✅     | Minor    | Windows     |       |
| Edit quota                           | ✅     | Minor    | Windows     |       |
| Quota enforced (send when over limit)| ✅     | Minor    | Windows     |       |

---

# JMAP / SMTP

## Server Setup

| Feature             | Status | Severity | Environment | Notes |
|---------------------|--------|----------|-------------|-------|
| Add JMAP server     | ⬜     | Critical |             |       |
| Remove JMAP server  | ⬜     | Major    |             |       |

## Profile

> Same profile system as IMAP/SMTP (`modules/profiles/`). See the IMAP/SMTP Profile section for the full definition.

| Feature                                              | Status | Severity | Environment | Notes |
|------------------------------------------------------|--------|----------|-------------|-------|
| Create profile                                       | ✅     | Major    | Windows     |       |
| Edit profile (name, address, reply-to, signature)    | ✅     | Major    | Windows     |       |
| Set profile as default                               | ⬜     | Major    |             |       |
| Delete profile                                       | ✅     | Major    | Windows     |       |
| Delete auto-created profile (expect: warning, profile kept) | ⬜     | Minor    |             |       |
| Duplicate profile rejected (same address + SMTP)     | ⬜     | Minor    |             |       |
| Profile auto-deleted when linked IMAP server removed | ⬜     | Major    |             |       |
| Profile auto-deleted when linked SMTP server removed | ⬜     | Major    |             |       |
| Correct profile shown in compose "From" dropdown     | ⬜     | Major    |             |       |
| Profile signature inserted on compose                | ⬜     | Minor    |             |       |

## Folders

| Feature                             | Status | Severity | Environment | Notes |
|-------------------------------------|--------|----------|-------------|-------|
| Create folder                       | ✅     | Major    | Windows     |       |
| Create subfolder (depth 2+)         | ⬜     | Major    |             |       |
| Rename folder                       | ✅     | Minor    | Windows     |       |
| Rename subfolder                    | ⬜     | Minor    |             |       |
| Delete folder                       | ✅     | Major    | Windows     |       |
| Delete folder containing subfolders | ⬜     | Major    |             |       |

## Emails

| Feature                              | Status | Severity | Environment | Notes |
|--------------------------------------|--------|----------|-------------|-------|
| Receive emails                       | ✅     | Critical | Windows     |       |
| Send email (profile exists)          | ✅     | Critical | Windows     |       |
| Reply                                | ⬜     | Critical |             |       |
| Reply All                            | ⬜     | Critical |             |       |
| Forward — edit as new message        | ❌     | Major    | Windows     | Document actual error / HTTP response |
| Forward — as message attachment      | ⬜     | Major    |             |       |
| Compose with attachment              | ❌     | Major    | Windows     | Document actual error / HTTP response. See Prerequisites |
| Save draft                           | ✅     | Major    | Windows     |       |
| Save draft with attachment           | ⬜     | Major    |             | See Prerequisites for attachment folder ownership |
| Auto-save draft (compose page)       | ⬜     | Minor    |             |       |
| Mark as read / unread                | ✅     | Minor    | Windows     |       |
| Flag / Unflag                        | ⬜     | Minor    |             |       |
| Delete message                       | ⬜     | Major    |             |       |
| Move message                         | ⬜     | Major    |             |       |
| Copy message                         | ⬜     | Minor    |             |       |
| Archive message                      | ⬜     | Minor    |             |       |
| Snooze message                       | ⬜     | Minor    |             |       |
| Download message as .eml             | ⬜     | Minor    |             |       |
| Download attachment                  | ⬜     | Minor    |             |       |
| Search messages                      | ⬜     | Major    |             |       |
| Add to block list                    | ✅     | Minor    | Windows     |       |

## Tags

| Feature                  | Status | Severity | Environment | Notes |
|--------------------------|--------|----------|-------------|-------|
| Add tag to message       | ⬜     | Minor    |             |       |
| Remove tag from message  | ⬜     | Minor    |             |       |
| Edit / delete tag        | ⬜     | Minor    |             |       |

## Block List / Sieve

| Feature                     | Status | Severity | Environment | Notes |
|-----------------------------|--------|----------|-------------|-------|
| Access Block List page      | ❌     | Major    | Windows     | HTTP 500 — same root cause as IMAP Block List on Windows |
| Create / edit / delete rule | ⬜     | Major    |             |       |

## Quota

| Feature           | Status | Severity | Environment | Notes |
|-------------------|--------|----------|-------------|-------|
| Add quota         | ✅     | Minor    | Windows     |       |
| Edit quota        | ✅     | Minor    | Windows     |       |
| Quota enforced    | ✅     | Minor    | Windows     |       |

---

# EWS

> All EWS tests use [`garethp/php-ews#v0.11.0-beta`](https://packagist.org/packages/garethp/php-ews#v0.11.0-beta).

## Server Setup

| Feature           | Status | Severity | Environment | Notes |
|-------------------|--------|----------|-------------|-------|
| Add EWS server    | ⬜     | Critical |             |       |
| Remove EWS server | ⬜     | Major    |             |       |

## Profile

> EWS profiles are created via `Hm_Handler_save_ews_server` and stored using the same `Hm_Profiles` system as IMAP/SMTP. Fields include: profile name, email, reply-to, signature, and default flag.

| Feature                                              | Status | Severity | Environment            | Notes |
|------------------------------------------------------|--------|----------|------------------------|-----------|
| Create profile                                       | ✅     | Major    | Brave / Debian, Ubuntu |       |
| Edit profile (name, reply-to, signature)             | ✅     | Major    | Brave / Debian, Ubuntu |       |
| Set profile as default                               | ⬜     | Major    |                        |       |
| Delete profile                                       | ✅     | Major    | Brave / Debian, Ubuntu |       |
| Delete auto-created profile (expect: warning, profile kept) | ⬜     | Minor    |                        |       |
| Correct profile shown in compose "From" dropdown     | ⬜     | Major    |                        |       |
| Profile signature inserted on compose                | ⬜     | Minor    |                        |       |

## Folders

| Feature                             | Status | Severity | Environment            | Notes |
|-------------------------------------|--------|----------|------------------------|-------|
| Create folder                       | ✅     | Major    | Brave / Debian, Ubuntu |       |
| Rename folder                       | ✅     | Minor    | Brave / Debian, Ubuntu |       |
| Rename subfolder                    | ⬜     | Minor    |                        |       |
| Delete folder                       | ✅     | Major    | Brave / Debian, Ubuntu |       |
| Delete folder containing subfolders | ⬜     | Major    |                        |       |

## Emails

| Feature                              | Status | Severity | Environment            | Notes |
|--------------------------------------|--------|----------|------------------------|-------|
| Send message                         | ✅     | Critical | Brave / Debian, Ubuntu |       |
| Receive messages                     | ✅     | Critical | Brave / Debian, Ubuntu |       |
| Reply                                | ⬜     | Critical |                        |       |
| Reply All                            | ⬜     | Critical |                        |       |
| Forward — edit as new message        | ✅     | Major    | Brave / Debian, Ubuntu | See Prerequisites for attachment folder ownership |
| Forward — as message attachment      | ✅     | Major    | Brave / Debian, Ubuntu | See Prerequisites |
| Compose with attachment              | ✅     | Major    | Brave / Debian, Ubuntu | See Prerequisites |
| Receive with attachments (download)  | ✅     | Major    | Brave / Debian, Ubuntu |       |
| Save draft / auto-save               | ✅     | Major    | Brave / Debian, Ubuntu |       |
| Save draft with attachment           | ⬜     | Major    |                        | See Prerequisites for attachment folder ownership |
| Mark as read / unread                | ✅     | Minor    | Brave / Debian, Ubuntu |       |
| Flag / Unflag                        | ✅     | Minor    | Brave / Debian, Ubuntu |       |
| Delete message                       | ✅     | Major    | Brave / Debian, Ubuntu |       |
| Move message                         | ❌     | Major    | Brave / Debian, Ubuntu | Destination folder selected but message not moved; no visible error — needs console / network log |
| Copy message                         | ✅     | Minor    | Brave / Debian, Ubuntu |       |
| Archive message                      | ✅     | Minor    | Brave / Debian, Ubuntu |       |
| Snooze message                       | ⚠️     | Minor    | Brave / Debian, Ubuntu | Basic snooze works; "pick a date" picker non-functional — file as separate issue |
| Search messages                      | ✅     | Major    | Brave / Debian, Ubuntu |       |
| Download message as .eml             | ⬜     | Minor    |                        |       |

## Tags

| Feature                  | Status | Severity | Environment | Notes |
|--------------------------|--------|----------|-------------|-------|
| Add tag to message       | ⬜     | Minor    |             |       |
| Remove tag from message  | ⬜     | Minor    |             |       |
| Edit / delete tag        | ⬜     | Minor    |             |       |

## Block List / Sieve

| Feature                     | Status | Severity | Environment | Notes |
|-----------------------------|--------|----------|-------------|-------|
| Access Block List page      | ⬜     | Major    |             |       |
| Create / edit / delete rule | ⬜     | Major    |             |       |

## Quota

| Feature        | Status | Severity | Environment | Notes |
|----------------|--------|----------|-------------|-------|
| Add quota      | ⬜     | Minor    |             |       |
| Edit quota     | ⬜     | Minor    |             |       |
| Quota enforced | ⬜     | Minor    |             |       |

---

# Cross-Protocol / General

## Compose Format & Signature

> Outbound mail format is set globally in **Settings → General → Outbound mail format**. Options: Plain text (0), HTML (1), Markdown (2). Markdown is converted to `text/html` before sending via `GithubFlavoredMarkdownConverter`.

| Feature                                                                  | Status | Severity | Environment | Notes |
|--------------------------------------------------------------------------|--------|----------|-------------|-------|
| Set outbound format to Plain text (Settings → General)                   | ⬜     | Major    |             |       |
| Set outbound format to HTML (Settings → General)                         | ⬜     | Major    |             |       |
| Set outbound format to Markdown (Settings → General)                     | ⬜     | Major    |             |       |
| Format setting persists after logout / login                             | ⬜     | Major    |             |       |
| Compose in Plain text — plain text editor shown                          | ⬜     | Major    |             |       |
| Compose in Plain text — received as `text/plain`                         | ⬜     | Major    |             |       |
| Compose in HTML — rich (WYSIWYG) editor shown                            | ⬜     | Major    |             |       |
| Compose in HTML — received as `text/html`                                | ⬜     | Major    |             |       |
| Compose in Markdown — Markdown editor shown                              | ⬜     | Major    |             |       |
| Compose in Markdown — received as `text/html` (converted from Markdown)  | ⬜     | Major    |             |       |
| Signature inserted when composing in Plain text format                   | ⬜     | Minor    |             | Profile must have a signature set |
| Signature inserted when composing in HTML format                         | ⬜     | Minor    |             | Profile must have a signature set |
| Signature inserted when composing in Markdown format                     | ⬜     | Minor    |             | Profile must have a signature set |

## Multi-Account

| Feature                                     | Status | Severity | Environment | Notes |
|---------------------------------------------|--------|----------|-------------|-------|
| Add 2+ accounts of the same protocol        | ⬜     | Major    |             |       |
| Combined inbox shows mail from all accounts | ⬜     | Major    |             |       |
| Compose from correct sender per account     | ⬜     | Major    |             |       |

## Settings Persistence

| Feature                        | Status | Severity | Environment | Notes |
|--------------------------------|--------|----------|-------------|-------|
| Settings survive page reload   | ⬜     | Major    |             |       |
| Settings survive logout/login  | ⬜     | Major    |             |       |

## reCAPTCHA

> Google reCAPTCHA v2 (checkbox) on the login page. Requires `recaptcha` module enabled in app config and `RECAPTCHA_SITE_KEY` / `RECAPTCHA_SECRET` set in `config/recaptcha.php`. Verification is done server-side via `https://www.google.com/recaptcha/api/siteverify`.

| Feature                                                                         | Status | Severity | Environment | Notes |
|---------------------------------------------------------------------------------|--------|----------|-------------|-------|
| reCAPTCHA widget shown on login page when module is configured                  | ⬜     | Major    |             | Both `RECAPTCHA_SITE_KEY` and `RECAPTCHA_SECRET` must be set |
| Login blocked when captcha not completed — "Recaptcha failed" shown             | ⬜     | Major    |             | POST is cleared server-side; credentials are not processed |
| Login succeeds after completing captcha challenge correctly                     | ⬜     | Major    |             |       |
| Module enabled but keys missing — widget absent, login proceeds normally        | ⬜     | Minor    |             | Cypht logs a warning and skips verification — graceful degradation |

## Error States

| Feature                                 | Status | Severity | Environment | Notes |
|-----------------------------------------|--------|----------|-------------|-------|
| Send with invalid SMTP credentials      | ⬜     | Major    |             | Cypht saves SMTP servers without testing credentials — errors only appear at send time. Two scenarios: (1) add server with wrong credentials then send; (2) credentials become stale after saving (revoked app password, changed mail server password). Expect: user-readable error message. |
| Load mail with IMAP server unreachable  | ⬜     | Major    |             | To reproduce: edit the saved IMAP server and change the hostname to a non-existent address, or change the port to a closed one. Changing the password causes an auth error, not an unreachable error — these are distinct failure modes. |
| Send when over quota                    | ⬜     | Major    |             |       |
| Upload attachment over size limit       | ⬜     | Minor    |             |       |

## Contacts

> Cypht supports multiple contact sources: **local** (built-in), **CardDAV**, **LDAP**, **Gmail** (read-only), and auto-collected sent-to addresses. All sources feed into the compose autocomplete.

| Feature                                                          | Status | Severity | Environment | Notes |
|------------------------------------------------------------------|--------|----------|-------------|-------|
| Add contact manually (local contacts)                            | ⬜     | Major    |             |       |
| Edit local contact (name, email, phone, group)                   | ⬜     | Minor    |             |       |
| Delete local contact                                             | ⬜     | Minor    |             |       |
| Add contact from email message header (From / To)                | ⬜     | Minor    |             |       |
| Import contacts via CSV file                                     | ⬜     | Minor    |             | Header must be: `display_name,email_address,phone_number` |
| Import CSV with invalid email row — valid rows still imported    | ⬜     | Minor    |             | Expect: invalid rows flagged by count, valid rows proceed |
| Compose autocomplete suggests contacts on partial name / email   | ⬜     | Major    |             |       |
| Auto-collect contacts — send email, address added automatically  | ⬜     | Minor    |             | Requires "Auto-collect contacts" enabled in Settings |
| CardDAV — add contact                                            | ⬜     | Major    |             | Requires a configured CardDAV server |
| CardDAV — edit contact                                           | ⬜     | Minor    |             |       |
| CardDAV — delete contact                                         | ⬜     | Minor    |             |       |
| LDAP — contact search / autocomplete in compose                  | ⬜     | Major    |             | Requires a configured LDAP server; LDAP contacts are read from directory on search |
| LDAP — add contact from email message header (From / To)         | ⬜     | Minor    |             | Adds a new entry to the LDAP directory under the configured `base_dn` |
| LDAP — add contact with invalid email — rejected with error      | ⬜     | Minor    |             | Expect: "Invalid email address" warning; entry not added |
| LDAP — delete contact                                            | ⬜     | Minor    |             | Requires write access to the LDAP directory |
| LDAP — delete contact with insufficient permissions              | ⬜     | Minor    |             | Expect: "Permission denied" error (LDAP error 50) |
| LDAP — server unreachable — graceful error shown                 | ⬜     | Minor    |             | Expect: "Could not connect to LDAP server" message |

## Advanced Search

> Advanced search targets IMAP accounts and allows field-specific, flag-filtered, date-ranged queries scoped to a single folder or all folders.

| Feature                                                             | Status | Severity | Environment | Notes |
|---------------------------------------------------------------------|--------|----------|-------------|-------|
| Search by keyword in Subject and Body with date range               | ⬜     | Major    |             |       |
| Scope search to a single folder vs. all folders                     | ⬜     | Major    |             |       |
| Filter by message flag (e.g., Unseen) and verify only matches shown | ⬜     | Minor    |             |       |
| Set result limit and confirm result count is respected              | ⬜     | Minor    |             |       |

## Saved Searches

| Feature                                                     | Status | Severity | Environment | Notes |
|-------------------------------------------------------------|--------|----------|-------------|-------|
| Save a search query with a name                             | ⬜     | Minor    |             |       |
| Run saved search from sidebar — correct results returned    | ⬜     | Minor    |             |       |
| Delete a saved search                                       | ⬜     | Minor    |             |       |

## Calendar

| Feature                                                    | Status | Severity | Environment | Notes |
|------------------------------------------------------------|--------|----------|-------------|-------|
| Create event (title, date, time, repeat interval)          | ⬜     | Major    |             |       |
| Delete event                                               | ⬜     | Major    |             |       |
| Navigate month / week / year views                         | ⬜     | Minor    |             |       |
| Open email with `.ics` attachment — "Add to calendar" link shown | ⬜  | Minor    |             |       |

## Feeds (RSS / Atom)

| Feature                                                | Status | Severity | Environment | Notes |
|--------------------------------------------------------|--------|----------|-------------|-------|
| Add valid RSS/Atom feed URL via Settings → Servers     | ⬜     | Major    |             |       |
| View feed item list                                    | ⬜     | Major    |             |       |
| Delete feed                                            | ⬜     | Major    |             |       |
| Import OPML file with multiple subscriptions           | ⬜     | Minor    |             |       |
| Import OPML with duplicate feed URL — no duplicate created | ⬜  | Minor    |             |       |
| Feed items appear in combined Unread view              | ⬜     | Minor    |             |       |

## Themes

| Feature                                          | Status | Severity | Environment | Notes |
|--------------------------------------------------|--------|----------|-------------|-------|
| Select a non-default theme in Settings → General | ⬜     | Minor    |             |       |
| Selected theme CSS is loaded after save          | ⬜     | Minor    |             |       |
| Switch back to default theme                     | ⬜     | Minor    |             |       |
| Theme persists after logout / login              | ⬜     | Minor    |             |       |

## Idle Timer

| Feature                                                                | Status | Severity | Environment | Notes |
|------------------------------------------------------------------------|--------|----------|-------------|-------|
| Set idle timeout in Settings and verify it is saved                    | ⬜     | Major    |             | Accepted values: 0 (disabled), 1, 2, 3, 24 hours |
| Set idle timeout to 0 (disabled) — no auto-logout occurs               | ⬜     | Major    |             |       |
| Idle period exceeds timeout — session destroyed, redirected to login   | ⬜     | Major    |             |       |

## Highlights

> Highlight rules apply color coding to message list rows based on account, source, or flag conditions.

| Feature                                                                | Status | Severity | Environment | Notes |
|------------------------------------------------------------------------|--------|----------|-------------|-------|
| Create highlight rule (account, flag, background color)                | ⬜     | Minor    |             |       |
| Verify unseen messages from targeted account are highlighted           | ⬜     | Minor    |             |       |
| Delete highlight rule — highlighting no longer applied                 | ⬜     | Minor    |             |       |

## Inline Message

| Feature                                                               | Status | Severity | Environment | Notes |
|-----------------------------------------------------------------------|--------|----------|-------------|-------|
| Enable "Show messages inline" — message content appears in list panel | ⬜     | Minor    |             |       |
| Disable inline mode — standard full-page message view is used         | ⬜     | Minor    |             |       |
| Switch inline display style (right panel vs. inline)                  | ⬜     | Minor    |             |       |

## Keyboard Shortcuts

| Feature                                                              | Status | Severity | Environment | Notes |
|----------------------------------------------------------------------|--------|----------|-------------|-------|
| Enable keyboard shortcuts in Settings                                | ⬜     | Minor    |             |       |
| Disable keyboard shortcuts — shortcut keys no longer trigger actions | ⬜     | Minor    |             |       |
| Edit a shortcut binding in Settings → Shortcuts                      | ⬜     | Minor    |             |       |

## History

> Session-scoped only — history is cleared on logout.

| Feature                                                   | Status | Severity | Environment | Notes |
|-----------------------------------------------------------|--------|----------|-------------|-------|
| Read an email — it appears in History page                | ⬜     | Minor    |             |       |
| View a feed article — it appears in History page          | ⬜     | Minor    |             |       |
| Logout and login — history is cleared                     | ⬜     | Minor    |             |       |

## Desktop Notifications

| Feature                                                                      | Status | Severity | Environment | Notes |
|------------------------------------------------------------------------------|--------|----------|-------------|-------|
| Grant browser notification permission — accepted without errors              | ⬜     | Minor    |             |       |
| Deny permission — UI degrades gracefully, no JS errors                       | ⬜     | Minor    |             |       |
| New content arrives on Unread page — desktop notification fires (if granted) | ⬜     | Minor    |             |       |

## Recover Settings

> Used when a password change outside Cypht causes settings decryption to fail. User provides old + new password to re-encrypt.

| Feature                                                                  | Status | Severity | Environment | Notes |
|--------------------------------------------------------------------------|--------|----------|-------------|-------|
| Recover Settings form is accessible from menu after decryption failure   | ⬜     | Major    |             |       |
| Submit with correct old and new passwords — settings successfully restored | ⬜    | Major    |             |       |
| Submit with incorrect old password — decryption fails with clear error    | ⬜     | Major    |             |       |


---

*Inspired by [TMail Flutter PR #2315](https://github.com/linagora/tmail-flutter/pull/2315).*
