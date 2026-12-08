# REQ-1010 – Software request: PDF editor

| Field | Value |
|---|---|
| Opened | 2026-12-08 13:20 via phone (Zammad #21024) |
| Requester | Sabine Weiß, Accounting |
| Category | Request – Software |
| Priority | **P4**: request, no outage |
| SLA | Resolution 5 BD: ✅ met (responded 13:21, resolved 13:22) |
| Group / agent | Requests / Cedric |
| Time spent | 10 min |

## Request
> „Ich muss PDF-Rechnungen zusammenfügen und Seiten drehen. Können Sie mir ein PDF-Programm installieren? Eine Kollegin nutzt eine kostenlose Software aus dem Internet."

## Steps
1. **Clarified the need**: merge, rotate, delete pages; no editing of text, no e-signatures.
2. Checked existing tools: Adobe Acrobat **Reader** (already available in Company Portal) can't merge. "Free software from the internet" = not approved, licence and security unclear (many free PDF tools contain adware). The colleague's unapproved tool → follow-up ticket to check and remove it.
3. Options presented to the manager:
   | Option | Cost | Note |
   |---|---|---|
   | Adobe Acrobat Standard | Licence per user/year | Full feature set |
   | **PDF24 Creator** (free, also for businesses) | 0 € | Merge/rotate/compress, packaged as Win32 app |
4. Manager approved PDF24 for Accounting.
5. Packaged it as a Win32 app (same method as 7-Zip in project 05), assigned **Available** to `GG_Accounting` → she installed it from **Company Portal** herself.

## Customer communication
**Request (by phone):**
> „Ich muss PDF-Rechnungen zusammenfügen und Seiten drehen. Können Sie mir ein PDF-Programm installieren? Eine Kollegin nutzt eine kostenlose Software aus dem Internet."

**First response (clarify the need, explain the rule without lecturing):**
> Guten Tag Frau Weiß,
> vielen Dank für Ihre Anfrage, sie ist unter der Ticketnummer #21024 erfasst.
> Damit wir das passende Programm auswählen, eine kurze Rückfrage: Brauchen Sie nur Zusammenfügen, Drehen und Löschen von Seiten, oder auch das Bearbeiten von Text oder elektronische Unterschriften?
> Software aus dem Internet installieren wir aus Sicherheits- und Lizenzgründen nicht ungeprüft. Wir suchen Ihnen aber gerne eine geprüfte Lösung heraus.
> Viele Grüße, IT-Service-Desk

**Resolution (self-service install):**
> Guten Tag Frau Weiß,
> das Programm „PDF24 Creator" steht für die Buchhaltung jetzt im Unternehmensportal bereit: Startmenü → „Unternehmensportal" → PDF24 → Installieren. Damit können Sie PDFs zusammenfügen und Seiten drehen und löschen.
> Eine Bitte: Wenn Sie oder Ihre Kolleginnen ein Programm brauchen, melden Sie sich einfach bei uns. Wir prüfen es und stellen es Ihnen bereit.
> Viele Grüße, IT-Service-Desk

**Internal note in Zammad (#21024):**
> Klärung und Auswahl:
> 1. Bedarf laut Frau Weiß: nur Zusammenfügen, Drehen, Löschen von Seiten. Kein Textbearbeiten, keine E-Signatur.
> 2. Vorhandene Software: Adobe Acrobat Reader (im Unternehmensportal) kann nicht zusammenfügen. „Kostenlose Software aus dem Internet" = nicht freigegeben, Lizenz und Sicherheit unklar (viele kostenlose PDF-Tools enthalten Adware).
> 3. Optionen an die Abteilungsleitung Buchhaltung: Adobe Acrobat Standard (Lizenz pro Benutzer/Jahr) oder PDF24 Creator (kostenlos, auch für Firmen).
> 4. Abteilungsleitung hat PDF24 für die Buchhaltung freigegeben.
> 5. PDF24 als Win32-App paketiert (wie 7-Zip in Projekt 05), als „Verfügbar" für `GG_Accounting` zugewiesen → Installation durch die Benutzerin selbst über das Unternehmensportal.
>
> Folgeaufgabe: nicht freigegebenes PDF-Tool am PC der Kollegin prüfen und entfernen (eigenes Ticket).

## Prevention / follow-up
- Added PDF24 to the software catalogue (approved software list)
- Follow-up ticket: check and remove the unapproved tool on the colleague's PC
- Idea: Defender for Endpoint / Intune report of discovered apps to find shadow IT

## Lab reproduction
**Simulated.** Needs Intune. The request was worked in Zammad (#21024). Planned in project 05: package PDF24 as a Win32 app, assign it as *Available* to the Accounting group, and install it as a standard user from the Company Portal on NW-WS-001.
