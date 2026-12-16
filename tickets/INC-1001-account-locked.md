# INC-1001 – Account locked every morning

| Field | Value |
|---|---|
| Opened | 2026-12-03 16:30 via phone (Zammad #21011)|
| Requester | Jürgen Müller, Sales |
| Category | Identity – Lockout |
| Priority | **P3**: single user, workaround (unlock) possible |
| SLA | Response 4 h / resolution 2 BD: ✅ met (responded 16:35, resolved 17:20) |
| Group / agent | 1st-Level Service Desk / Cedric |
| Time spent | 45 min |

## Symptom
> „Ich bin schon wieder gesperrt! Das passiert jetzt den dritten Morgen in Folge, seit ich mein Passwort geändert habe."

## Triage
Single user, can't work, but an unlock helps immediately → P3. Pattern "since the password change" → old password cached somewhere.

## Troubleshooting
1. Verified identity (callback on the desk phone number from the directory).
2. `Get-ADUser juergen.mueller -Properties LockedOut, BadLogonCount, LastBadPasswordAttempt` → `LockedOut: True`, `BadLogonCount: 5`, last bad password at 07:31.
3. Looked for the **lockout source** on the PDC emulator (NW-DC01): Security log, **event ID 4740**:
   ```powershell
   Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 20 |
     Where-Object { $_.Properties[0].Value -eq 'juergen.mueller' } |
     Select-Object TimeCreated, @{n='Source';e={$_.Properties[1].Value}}
   ```
   → *Caller Computer Name*: **NW-WS-001**, the shared PC at the Sales counter, not his laptop.
4. On NW-WS-001: *Credential Manager* had a saved Windows credential `\\NW-DC01\Sales` with his **old** password (he once mapped the share there with "remember credentials"). Every morning a scheduled sync on that PC retried it 5× → lockout.

## Root cause
Stale saved credential on another computer kept authenticating with the old password.

## Resolution
- Removed the credential on NW-WS-001 (`cmdkey /list`, `cmdkey /delete:NW-DC01`), unlocked the account.
- Next morning checked again: no new 4740 events. ✅

## Customer communication
**Customer's report (by phone):**
> „Ich bin schon wieder gesperrt! Das passiert jetzt den dritten Morgen in Folge, seit ich mein Passwort geändert habe."

**First response:**
> Guten Tag Herr Müller,
> vielen Dank für Ihren Anruf. Ihr Anliegen ist unter der Ticketnummer INC-1001 erfasst. Ich habe Ihr Konto soeben entsperrt, Sie können sich wieder anmelden. Da die Sperre jeden Morgen erneut auftritt, suche ich jetzt nach der Ursache und melde mich spätestens heute bis 18:00 Uhr bei Ihnen.
> Viele Grüße, IT-Service-Desk

**Resolution:**
> Guten Tag Herr Müller,
> die Ursache war ein alter, gespeicherter Zugang mit Ihrem früheren Kennwort am Thekenrechner im Vertrieb. Dieser hat jeden Morgen automatisch versucht, sich anzumelden, und Ihr Konto dadurch gesperrt. Wir haben den Eintrag entfernt. Sie müssen nichts weiter tun.
> Viele Grüße, IT-Service-Desk

## Prevention / follow-up
- KB article [KB-EN-01 Finding the source of an account lockout](https://github.com/BigDougCed/07-it-knowledge-base/blob/main/en/KB-EN-01-account-lockout-source.md)
- Shared PCs: GPO "Network access: Do not allow storage of passwords and credentials for network authentication" → change request CHG-0007

## Lab reproduction
✅ **Reproduced 2026-12-16** in the Northwind domain built in [project 01](https://github.com/BigDougCed/01-homelab-build) / [project 02](https://github.com/BigDougCed/02-active-directory-gpo).

| Step | What I did | Result |
|---|---|---|
| Stale credential | On NW-WS-001: `cmdkey /add:NW-DC01 /user:NORTHWIND\juergen.mueller /pass:<old password>` | Saved "Domain Password" entry for NW-DC01, like in the ticket |
| Bad logons | Repeated logons with the old password from NW-WS-001 (`net use`, then LDAP binds) instead of the scheduled sync | Lockout policy (5 attempts / 15 min, set in project 02) locked the account |
| Diagnosis on NW-DC01 | `Get-ADUser … LockedOut, BadLogonCount` and event **4740** | **LockedOut: True**, BadLogonCount 5, event 4740 → *Source*: **NW-WS-001** → [screenshot](../screenshots/inc-1001-lockout-source.png) |
| Fix | `cmdkey /delete:NW-DC01` on NW-WS-001 → [screenshot](../screenshots/inc-1001-cmdkey-removed.png); `Unlock-ADAccount juergen.mueller` → [screenshot](../screenshots/inc-1001-unlocked.png) | LockedOut: False; Jürgen logs in on NW-WS-001 |

**What the lab taught me beyond the ticket:**
- `net use` repeated with the same wrong password only reached the DC 3 times out of 6: the SMB client stops resending identical failed credentials. LDAP binds counted every time.
- Event 4740 is logged on the **PDC emulator**, so that is the DC to search. The audit setting *User Account Management* must be on, otherwise there is no lockout source to find.
- The DC still had the US time zone of the evaluation image: the event showed 2:56 AM for a lockout at 11:56 in Berlin. Fixed with `Set-TimeZone -Id "W. Europe Standard Time"`. Wrong time zones make log correlation across machines confusing.
- Generic Microsoft account entries in the screenshot are blacked out.
