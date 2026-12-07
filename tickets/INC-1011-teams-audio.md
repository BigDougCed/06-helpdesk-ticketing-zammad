# INC-1011 – No sound in Teams meetings

| Field | Value |
|---|---|
| Opened | 2026-12-07 14:57 via phone (Zammad #21018) |
| Requester | Anna Schmidt, Sales lead |
| Category | Client – Teams |
| Priority | **P3**: single user; customer call at 16:00, can join by phone as workaround |
| SLA | Response 4 h / resolution 2 BD: ✅ met (responded 14:58, resolved 15:00) |
| Group / agent | 1st-Level Service Desk / Cedric |
| Time spent | 25 min |

## Symptom
> „In Teams-Besprechungen höre ich niemanden und man hört mich nicht. YouTube hat Ton."

## Troubleshooting
1. YouTube works → Windows audio fine; problem is Teams' device selection.
2. Quick Assist: Teams › *Settings › Devices*: speaker = **"Dock Audio"** (new docking station, no speakers), microphone = the same dock. Her USB headset was connected but not selected.
3. Selected the headset for speaker + microphone → *Make a test call* → OK.
4. Still no microphone in a real meeting → Windows *Settings › Privacy & security › Microphone* → "Let desktop apps access your microphone" was **off** (she turned it off after a privacy article).
5. Switched it on → test call and meeting OK. ✅

## Root cause
Two settings: wrong default device after connecting a new dock, plus microphone access blocked for desktop apps in Windows privacy settings.

## Resolution
Correct devices in Teams, microphone permission enabled.

## Customer communication
**Customer's report (by phone):**
> „In Teams-Besprechungen höre ich niemanden und man hört mich nicht. YouTube hat Ton."

**First response (with a workaround for her customer call):**
> Guten Tag Frau Schmidt,
> vielen Dank für Ihre Meldung. Ihr Anliegen ist unter der Ticketnummer #21018 erfasst.
> Für Ihr Kundengespräch um 16:00 Uhr: Sie können sich über die Einwahlnummer in der Teams-Einladung auch per Telefon zuschalten.
> Ich verbinde mich jetzt per Fernwartung mit Ihrem PC und prüfe die Audioeinstellungen.
> Viele Grüße, IT-Service-Desk

**Resolution:**
> Guten Tag Frau Schmidt,
> der Ton in Teams funktioniert wieder. Es gab zwei Ursachen: Teams hatte nach dem Anschluss Ihrer neuen Dockingstation die falschen Audiogeräte ausgewählt, und der Mikrofonzugriff war in den Windows-Datenschutzeinstellungen deaktiviert. Beides ist korrigiert.
> Tipp: Vor wichtigen Terminen können Sie in Teams unter Einstellungen → Geräte → „Testanruf durchführen" kurz prüfen, ob alles klappt.
> Viele Grüße, IT-Service-Desk

**Internal note in Zammad (#21018):**
> Fehleranalyse (Fernwartung):
> 1. YouTube hat Ton → Windows-Audio funktioniert, Problem liegt bei der Geräteauswahl in Teams.
> 2. Teams → Einstellungen → Geräte: Lautsprecher und Mikrofon = „Dock Audio" (neue Dockingstation, ohne Lautsprecher). USB-Headset angeschlossen, aber nicht ausgewählt.
> 3. Headset für Lautsprecher und Mikrofon ausgewählt → Testanruf: Ton OK.
> 4. In echter Besprechung weiterhin kein Mikrofon → Windows-Einstellungen → Datenschutz und Sicherheit → Mikrofon: „Desktop-Apps Zugriff auf das Mikrofon erlauben" war AUS (nach einem Datenschutz-Artikel selbst deaktiviert).
> 5. Eingeschaltet → Testanruf und Besprechung OK.
>
> Ursache: falsches Standardgerät nach Anschluss der neuen Dockingstation + Mikrofonzugriff für Desktop-Apps blockiert.

## Prevention / follow-up
- KB article [KB-DE-06 Kein Ton in Teams](https://github.com/BigDougCed/07-it-knowledge-base/blob/main/de/KB-DE-06-teams-ton.md)
- If it happens to several users: Teams cache reset (`%APPDATA%\Microsoft\Teams` classic / new Teams: *Settings › Apps › Teams › Reset*)

## Lab reproduction
**Simulated.** No Teams in the lab yet. The ticket was worked in Zammad (#21018) as a phone ticket. Planned with Microsoft 365 in project 04: turn off "Let desktop apps access your microphone" on NW-WS-001 and select a wrong audio device in Teams → test call fails; restore both settings.
