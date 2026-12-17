# REQ-1014 – Leaver: René Lefèvre (Warehouse)

| Field | Value |
|---|---|
| Opened | 2026-12-08 13:38 via phone (Zammad #21025) |
| Requester | HR, approved by Marek Nowak (Warehouse lead) |
| Category | Request – Leaver |
| Priority | **P4**: planned; last working day 2026-12-11, accounts off at 17:00 |
| SLA | Resolution 5 BD: ✅ met (responded 13:40, checklist + closure 13:43*) |
| Group / agent | Requests / Cedric |
| Time spent | 15 min |

## Request
> Austritt René Lefèvre, letzter Arbeitstag 20.11.2026. Postfach bitte an Marek Nowak übergeben. Laptop und Handscanner werden am letzten Tag abgegeben.

## Checklist (to be executed 2026-12-11, 17:00)
| # | Task | How | Done |
|---|---|---|---|
| 1 | Written HR confirmation + manager approval | Attached to ticket | ✅ |
| 2 | AD: disable, scramble password, group backup, remove groups, move to `OU=Disabled` | `Invoke-UserOffboarding.ps1 -SamAccountName rene.lefevre -TicketNumber REQ-1014` | ✅ |
| 3 | M365: block sign-in, revoke sessions, mailbox → shared + FullAccess Marek, DE/EN auto-reply, remove groups/licence | `Invoke-M365Offboarding.ps1` ([project 04](https://github.com/BigDougCed/04-m365-entra-id)) | ✅ |
| 4 | OneDrive: access for the manager (retention 30 days) | M365 admin › user › OneDrive › *Create link to files* | ✅ |
| 5 | Laptop returned → Intune **Wipe**, then Autopilot re-assignment | Intune › device › Wipe | ✅ |
| 6 | Hand scanner + badge returned | Asset list updated | ✅ |
| 7 | Shared passwords he knew (warehouse Wi-Fi PSK, scanner admin PIN) | Changed; documented in the password manager | ✅ |
| 8 | Delete account after 30 days | Follow-up ticket scheduled for 2027-01-11 | ✅ |

## Customer communication
**Request (from HR):**
> „Austritt René Lefèvre, letzter Arbeitstag 11.12.2026. Postfach bitte an Marek Nowak übergeben. Laptop und Handscanner werden am letzten Tag abgegeben."

**First response (timing + written approval):**
> Guten Tag,
> vielen Dank für die Meldung, der Austritt ist unter der Ticketnummer #21025 erfasst.
> Wir deaktivieren die Zugänge von Herrn Lefèvre am Freitag, 11.12.2026, um 17:00 Uhr, also erst nach Ende seines letzten Arbeitstags, damit er seine Arbeit noch übergeben kann.
> Bitte senden Sie uns noch die schriftliche Bestätigung, und Herr Nowak bestätigt kurz die Übergabe des Postfachs an ihn.
> Viele Grüße, IT-Service-Desk

**Resolution (to HR, with the practical details for the manager):**
> Guten Tag,
> der Austritt von Herrn Lefèvre ist abgeschlossen.
> Für Herrn Nowak: Das Postfach von Herrn Lefèvre erscheint ab morgen automatisch in Ihrem Outlook. Kunden erhalten eine Abwesenheitsnachricht mit Ihren Kontaktdaten. Auf seine OneDrive-Dateien können Sie 30 Tage lang zugreifen, den Link erhalten Sie per separater E-Mail. Bitte verschieben Sie benötigte Dateien bis zum 11.01.2027 in die Teams-Ablage „Lager".
> Laptop, Handscanner und Ausweis sind zurückgegeben.
> Viele Grüße, IT-Service-Desk

\* *In the lab the checklist and closure were written right after the request; in the real scenario they happen on the last working day at 17:00.*

*The checklist above was kept as an internal note in Zammad (#21025).*

## Lessons learned
- Timing: accounts are disabled **at the end** of the last day, not in the morning (he still had to hand over his work).
- Shared secrets (Wi-Fi PSK, device PINs) are easily forgotten → now a fixed checklist item.

## Lab reproduction
✅ **AD part reproduced 2026-12-17.** `rene.lefevre` was created by the onboarding script and offboarded with [`Invoke-UserOffboarding.ps1`](https://github.com/BigDougCed/03-powershell-ad-automation/blob/main/scripts/Invoke-UserOffboarding.ps1), first with `-WhatIf`, then for real (with confirmation): group backup, account disabled, password scrambled, removed from `GG_Warehouse`, moved to `OU=Disabled`, ticket number in the description → [screenshot](https://github.com/BigDougCed/03-powershell-ad-automation/blob/main/screenshots/offboarding.png).
Still simulated: the M365 part (licence, mailbox → project 04) and the device wipe (project 05).
