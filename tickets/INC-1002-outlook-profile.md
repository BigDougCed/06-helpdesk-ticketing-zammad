# INC-1002 – Outlook crashes on start

| Field | Value |
|---|---|
| Opened | 2026-12-07 13:30 via phone (Zammad #21015) |
| Requester | Sabine Weiß, Accounting |
| Category | Client – Outlook |
| Priority | **P3**: single user, Outlook on the web works as a workaround |
| SLA | Response 4 h / resolution 2 BD: ✅ met (responded 13:32, resolved 13:37) |
| Group / agent | 1st-Level Service Desk / Cedric |
| Time spent | 30 min |

## Symptom
> „Outlook öffnet sich kurz und schließt sich sofort wieder. Ich brauche dringend meine E-Mails für den Monatsabschluss."

## Triage
Gave her the workaround first: **outlook.office.com** in the browser, so she could keep working right away. Then remote session via Quick Assist.

## Troubleshooting
1. `outlook.exe /safe` → **starts** in safe mode → suspicion: add-in or profile.
2. *File › Options › Add-ins › COM add-ins*: disabled the PDF add-in installed last week → normal start still crashes → not the add-in.
3. Event Viewer › Application: event 1000, `OUTLOOK.EXE`, faulting module `mso*.dll`, during profile load.
4. Created a **new profile**: *Control Panel › Mail (Microsoft Outlook) › Show Profiles › Add* → "Sabine-neu", set as default.
5. Outlook starts, Autodiscover configured Exchange Online automatically, OST synced in ~10 min (Cached Exchange Mode, 12 months).

## Root cause
Corrupted Outlook profile / OST after a forced shutdown (she held the power button on Friday when the laptop froze).

## Resolution
New Outlook profile; old profile deleted after she confirmed that all mail, calendar and shared mailbox `buchhaltung@` were back. Signatures copied from `%APPDATA%\Microsoft\Signatures`.

## Customer communication
**Customer's report (by phone):**
> „Outlook öffnet sich kurz und schließt sich sofort wieder. Ich brauche dringend meine E-Mails für den Monatsabschluss."

**First response (workaround first, so she can keep working):**
> Guten Tag Frau Weiß,
> vielen Dank für Ihren Anruf. Ihr Anliegen ist unter der Ticketnummer #21015 erfasst.
> Damit Sie sofort mit dem Monatsabschluss weiterarbeiten können: Öffnen Sie bitte im Browser outlook.office.com und melden Sie sich mit Ihrem gewohnten Konto an. Dort finden Sie alle Ihre E-Mails, Ihren Kalender und das Postfach „buchhaltung@".
> Parallel verbinde ich mich per Fernwartung mit Ihrem PC und kümmere mich um das Outlook-Programm. Ich melde mich spätestens heute um 14:30 Uhr wieder.
> Viele Grüße, IT-Service-Desk

**Resolution:**
> Guten Tag Frau Weiß,
> Outlook funktioniert wieder. Ursache war ein beschädigtes Outlook-Profil, wahrscheinlich durch das harte Ausschalten des Laptops am Freitag.
> Wir haben ein neues Profil eingerichtet. Ihre E-Mails, Ihr Kalender, das Postfach „buchhaltung@" und Ihre Signaturen sind wieder da. Beim ersten Start kann es etwa 10 Minuten dauern, bis alle E-Mails geladen sind.
> Tipp: Wenn der Laptop einmal hängt, halten Sie die Ein/Aus-Taste bitte nur als letzte Möglichkeit gedrückt. Rufen Sie uns gerne vorher an, dann schauen wir gemeinsam.
> Viel Erfolg beim Monatsabschluss!
> Viele Grüße, IT-Service-Desk

**Internal note in Zammad (#21015):**
> Fehleranalyse (Fernwartung):
> 1. `outlook.exe /safe` → startet im abgesicherten Modus → Verdacht: Add-in oder Profil.
> 2. COM-Add-ins: PDF-Add-in (letzte Woche installiert) deaktiviert → normaler Start stürzt weiterhin ab → nicht das Add-in.
> 3. Ereignisanzeige → Anwendung: Ereignis 1000, `OUTLOOK.EXE`, fehlerhaftes Modul `mso*.dll` beim Laden des Profils.
> 4. Benutzerin hat am Freitag den Laptop per Ein/Aus-Taste hart ausgeschaltet → Profil/OST vermutlich beschädigt.
>
> Maßnahme: neues Outlook-Profil anlegen (Systemsteuerung → E-Mail → Profile anzeigen → Hinzufügen), als Standard setzen, Signaturen aus `%APPDATA%\Microsoft\Signatures` übernehmen.

**Lesson learned:** my first reply went out with an unfilled `[Uhrzeit]` placeholder. I corrected it, and I now re-read every customer message for leftover placeholders, and check internal vs. public, before sending.

## Prevention / follow-up
- KB article [KB-DE-02 Outlook startet nicht](https://github.com/BigDougCed/07-it-knowledge-base/blob/main/de/KB-DE-02-outlook-startet-nicht.md)

## Lab reproduction
**Simulated.** There is no Outlook in the lab yet. The ticket was worked in Zammad (#21015) as a phone ticket. Reproduction (corrupting the OST/profile of a Microsoft 365 user on NW-WS-001, then fixing it with a new profile) follows with Microsoft 365 in project 04.
