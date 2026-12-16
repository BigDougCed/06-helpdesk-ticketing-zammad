# INC-1005 – Drive S: missing for new colleague

| Field | Value |
|---|---|
| Opened | 2026-12-07 14:02 via phone (Zammad #21016) |
| Requester | Anna Schmidt, Sales lead (for new hire Leyla Yılmaz) |
| Category | Access – File share |
| Priority | **P3**: single user, can get files from colleagues meanwhile |
| SLA | Response 4 h / resolution 2 BD: ✅ met (responded 14:03, resolved 14:05) |
| Group / agent | 1st-Level Service Desk / Cedric |
| Time spent | 15 min |

## Symptom
> „Frau Yılmaz hat heute ihren ersten Tag, aber sie sieht das Vertriebslaufwerk S: nicht. Alle anderen im Team haben es."

## Triage
Single user, new account → likely group membership or a GPO/logon issue.

## Troubleshooting
1. `Get-ADPrincipalGroupMembership leyla.yilmaz | Select Name` → only `Domain Users`. **Not in `GG_Sales`.**
2. Onboarding log (`logs/2026-11-06.log`) showed: `FAILED ... Add-ADGroupMember: The specified group does not exist` → in the CSV the department was typed `Vertrieb` instead of `Sales` → user was created in the right OU manually by a colleague, but the group step was skipped.
3. Added her: `Add-ADGroupMember GG_Sales -Members leyla.yilmaz`.
4. On her PC: `gpupdate /force` → S: still missing. Reason: **group memberships are part of the Kerberos ticket, which is only created at logon**. `whoami /groups` didn't list `GG_Sales` yet.
5. Sign out / sign in → `whoami /groups` shows `GG_Sales`, S: mapped. ✅

## Root cause
Wrong department value in the HR CSV → onboarding skipped the group membership. No AGDLP chain → no drive mapping (item-level targeting) and no NTFS access.

## Resolution
Added to `GG_Sales`; user signed out and in again.

## Customer communication
**Report from the team lead (by phone):**
> „Frau Yılmaz hat heute ihren ersten Tag, aber sie sieht das Vertriebslaufwerk S: nicht. Alle anderen im Team haben es."

**First response (with a workaround for the new colleague):**
> Guten Tag Frau Schmidt,
> vielen Dank für Ihre Meldung. Ihr Anliegen ist unter der Ticketnummer #21016 erfasst.
> Bis das Laufwerk da ist, kann Frau Yılmaz benötigte Dateien gerne von Kolleginnen und Kollegen per Teams erhalten.
> Ich prüfe jetzt die Berechtigungen ihres neuen Kontos und melde mich spätestens heute um 16:00 Uhr bei Ihnen.
> Viele Grüße, IT-Service-Desk

**Resolution (with the one step the user must do herself):**
> Guten Tag Frau Schmidt,
> das Laufwerk S: ist für Frau Yılmaz jetzt freigeschaltet. Bei der Einrichtung ihres Kontos wurde die Vertriebsgruppe versehentlich nicht zugewiesen. Das haben wir nachgeholt.
> Wichtig: Frau Yılmaz muss sich einmal an ihrem PC abmelden und wieder anmelden (Start → Profilbild → Abmelden). Erst dann erscheint das Laufwerk S:.
> Wir sorgen außerdem dafür, dass das bei künftigen neuen Kolleginnen und Kollegen nicht mehr passiert.
> Ein guter Start für Frau Yılmaz!
> Viele Grüße, IT-Service-Desk

**Internal note in Zammad (#21016):**
> Fehleranalyse:
> 1. `Get-ADPrincipalGroupMembership leyla.yilmaz` → nur „Domain Users", NICHT in `GG_Sales`.
> 2. Onboarding-Log: „FAILED ... Add-ADGroupMember: The specified group does not exist". In der HR-CSV stand als Abteilung „Vertrieb" statt „Sales" → Gruppenschritt wurde übersprungen.
> 3. Behoben: `Add-ADGroupMember GG_Sales -Members leyla.yilmaz`.
> 4. `gpupdate /force` → S: fehlt weiterhin. Grund: Gruppenmitgliedschaften stehen im Kerberos-Ticket, das nur bei der Anmeldung erstellt wird. `whoami /groups` zeigt `GG_Sales` noch nicht.
>
> Maßnahme: Benutzerin muss sich einmal ab- und wieder anmelden.
> Folgeaufgabe: HR bitten, in der CSV die englischen Abteilungsnamen zu verwenden.

## Prevention / follow-up
- Improvement for `New-UserOnboarding.ps1`: validate the `Department` column against the list of OUs **before** creating anything → validation function `Test-NLNewHireRow` prepared in [project 03](https://github.com/BigDougCed/03-powershell-ad-automation) (the whole CSV is checked first; nothing is created if one row is wrong). To be tested in the lab once the domain is built.
- KB: "Why do I have to sign out after getting new permissions?"

## Lab reproduction
✅ **Reproduced 2026-12-16** in the Northwind domain ([project 02](https://github.com/BigDougCed/02-active-directory-gpo): drive S: is a Group Policy Preference with item-level targeting on `GG_Sales`).

| Step | What I did | Result |
|---|---|---|
| 1 | Created `leyla.yilmaz` in `OU=Sales`, but **without** `GG_Sales` (like the colleague in the ticket) | Member of *Domain Users* only |
| 2 | Leyla signs in on NW-WS-001 | Only **P:**, no S: → [screenshot](../screenshots/inc-1005-no-s-drive.png); `whoami /groups \| findstr GG_` finds nothing |
| 3 | `Add-ADGroupMember GG_Sales -Members leyla.yilmaz` on NW-DC01 | Group membership correct in AD |
| 4 | Still in the same session: `gpupdate /force` | Both policy updates succeed, **but `whoami /groups` still shows no GG_ group** → [screenshot](../screenshots/inc-1005-gpupdate-not-enough.png) |
| 5 | Sign out and in again | `whoami /groups` lists **GG_Sales** and **GG_AllStaff** → [screenshot](../screenshots/inc-1005-token-after-relogin.png); **S:** is mapped → [screenshot](../screenshots/inc-1005-fixed.png) |

**Lessons from the lab:**
- Group membership lives in the Kerberos ticket that is created at sign-in. `gpupdate` re-applies policies, but it evaluates the targeting against the **old** ticket.
- `whoami /groups` only shows the groups of the account running that window. My first check was in an administrator window, so it showed the wrong user; run it in the user's own session.
- The onboarding-script part of the root cause (CSV department `Vertrieb` instead of `Sales`) is tested in [project 03](https://github.com/BigDougCed/03-powershell-ad-automation).
