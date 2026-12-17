# REQ-1006 – New hire: Leyla Yılmaz (Sales)

| Field | Value |
|---|---|
| Opened | 2026-12-08 13:12 via phone (Zammad #21023); start date 2026-12-14 |
| Requester | HR (on behalf of Anna Schmidt, Sales lead) |
| Category | Request – Joiner |
| Priority | **P4**: planned, start date 2026-12-14 |
| SLA | Resolution 5 BD: ✅ met (responded 13:12, ready 13:15, promised by Fri 2026-12-11) |
| Group / agent | Requests / Cedric |
| Time spent | 15 min |

## Request
> Neue Mitarbeiterin: Leyla Yılmaz, Vertriebsassistentin, Start 09.11.2026, Vorgesetzte: Anna Schmidt. Benötigt: Laptop, E-Mail, Zugriff Vertriebslaufwerk, Teams-Kanal Vertrieb.

## Checklist
| # | Task | How | Done |
|---|---|---|---|
| 1 | Manager approval for access | Approved by Anna Schmidt by phone, noted in the ticket | ✅ |
| 2 | AD account + group `GG_Sales` | `New-UserOnboarding.ps1` ([project 03](https://github.com/BigDougCed/03-powershell-ad-automation)) → user `leyla.yilmaz` | ✅ (group step failed, see INC-1005) |
| 3 | M365 account + licence | `New-M365User.ps1` / Entra Connect sync → `LIC_M365_BusinessPremium` | ✅ |
| 4 | Laptop | Autopilot device `NW-NB-003` assigned to her ([project 05](https://github.com/BigDougCed/05-intune-endpoint-management)), ESP completed in test | ✅ |
| 5 | Teams | Added to team *Vertrieb* | ✅ |
| 6 | Shared mailbox `info@` | FullAccess + SendAs | ✅ |
| 7 | Credentials | Temporary password given **by phone** to Anna Schmidt; MFA registration on day 1 with a Temporary Access Pass | ✅ |
| 8 | Welcome sheet | KB-DE-01 "Erste Schritte" printed and placed on the laptop | ✅ |
| 9 | **Day-1 check (new)** | Visit on the first day: S:, Outlook and Teams open? (lesson from INC-1005) | planned |

## Customer communication
**Request (from HR):**
> „Neue Mitarbeiterin: Leyla Yılmaz, Vertriebsassistentin, Start 14.12.2026, Vorgesetzte: Anna Schmidt. Benötigt: Laptop, E-Mail, Zugriff Vertriebslaufwerk, Teams-Kanal Vertrieb."

**First response (deadline + manager approval before any access):**
> Guten Tag,
> vielen Dank für die Meldung, die Anfrage ist unter der Ticketnummer #21023 erfasst.
> Wir richten den Arbeitsplatz für Frau Yılmaz bis spätestens Freitag, 11.12.2026, ein. Für die Zugriffsrechte benötigen wir noch eine kurze Freigabe von Frau Schmidt als Vorgesetzter. Wir haben sie dazu direkt angefragt.
> Viele Grüße, IT-Service-Desk

**Resolution:**
> Guten Tag,
> der Arbeitsplatz für Frau Yılmaz ist vorbereitet: Benutzerkonto, E-Mail, Laptop, Teams-Kanal Vertrieb und Zugriff auf das Vertriebslaufwerk.
> Das vorläufige Kennwort haben wir Frau Schmidt telefonisch mitgeteilt. Am ersten Tag richtet Frau Yılmaz bei der Anmeldung die Microsoft-Authenticator-App ein. Wir kommen dazu gerne kurz vorbei und prüfen gemeinsam, ob Laufwerk, Outlook und Teams funktionieren.
> Einen guten Start für Frau Yılmaz!
> Viele Grüße, IT-Service-Desk

*The checklist above was kept as an internal note in Zammad (#21023).*

## Lessons learned
The automatic group assignment failed silently from the user's point of view (see INC-1005). A **day-1 check** ("can the user open S:, Outlook, Teams?") is now part of the checklist.

## Lab reproduction
✅ **AD part reproduced 2026-12-17** with [`New-UserOnboarding.ps1`](https://github.com/BigDougCed/03-powershell-ad-automation/blob/main/scripts/New-UserOnboarding.ps1): a CSV with the department typed as `Vertrieb` is now rejected before anything is created ([screenshot](https://github.com/BigDougCed/03-powershell-ad-automation/blob/main/screenshots/validation.png)); with a correct CSV Leyla is recognised as already existing and skipped, the other new hires are created in their OU and `GG_` group ([screenshot](https://github.com/BigDougCed/03-powershell-ad-automation/blob/main/screenshots/users-created.png)).
Still simulated: Microsoft 365 licence and mailbox (project 04) and Autopilot (project 05).

*Timeline note:* in the scenario this request comes first and INC-1005 (missing drive on her first day) follows. In the lab I worked INC-1005 a day earlier, so the dates are in reverse order.
