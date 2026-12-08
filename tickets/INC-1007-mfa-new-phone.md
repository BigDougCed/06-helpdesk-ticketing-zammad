# INC-1007 – New phone, Authenticator gone

| Field | Value |
|---|---|
| Opened | 2026-12-08 10:01 via phone (Zammad #21020) |
| Requester | Thomas Becker, IT (yes, IT has tickets too) |
| Category | Identity – MFA |
| Priority | **P3**: single user; urgent for him, but webmail on his old phone still works |
| SLA | Response 4 h / resolution 2 BD: ✅ met (responded 10:02, resolved 10:05) |
| Group / agent | 2nd-Level M365 & Endpoint / Cedric |
| Time spent | 25 min |

## Symptom
> "I set up my new iPhone over the weekend. The Authenticator app is empty and I can't approve sign-ins anymore."

## Triage
Admin account affected → **identity verification is mandatory**, even though I know him: MFA resets are a favourite social-engineering target.

## Troubleshooting / steps
1. **Verified identity**: called him back on the number in the HR system, and he confirmed a detail only he knows (asset tag of his laptop).
2. Entra admin center › *Users › Thomas Becker › Authentication methods*: old *Microsoft Authenticator (iPhone 12)* still registered, no other method.
3. Deleted the old Authenticator registration and clicked *Revoke multifactor authentication sessions*.
4. Created a **Temporary Access Pass**: one-time use, valid 60 min. Told him the code by phone (not by e-mail or chat).
5. He signed in at **aka.ms/mysecurityinfo** with the TAP → added Authenticator on the new iPhone → test sign-in with number matching ✅
6. Advised him to also register a **FIDO2 key / passkey** as a second method (admins: CA003 requires phishing-resistant MFA).

## Root cause
Authenticator accounts are bound to the device; the iCloud restore didn't move the MFA keys. Expected behaviour, not a fault.

## Resolution
Old method removed, TAP issued, new device registered.

## Customer communication
Messages in German with the informal „du", as usual between colleagues in the IT team.

**Report (by phone):**
> „Ich habe am Wochenende mein neues iPhone eingerichtet. Die Authenticator-App ist leer und ich kann keine Anmeldungen mehr bestätigen."

**First response (announcing the identity check, even for a colleague):**
> Hallo Tom,
> danke für deinen Anruf, ist als Ticket #21020 erfasst.
> Bevor ich deine MFA zurücksetze, rufe ich dich wie bei allen MFA-Resets kurz auf deiner Nummer aus dem HR-System zurück, auch wenn wir uns kennen. Sicherheitsregel für Admin-Konten.
> Bis gleich, IT-Service-Desk

**Resolution:**
> Hallo Tom,
> dein neues iPhone ist jetzt für MFA eingerichtet. Die alte Registrierung ist gelöscht, dein altes Handy kann also keine Anmeldungen mehr bestätigen.
> Bitte richte diese Woche noch einen Passkey oder FIDO2-Schlüssel als zweite Methode ein. Dann sperrt dich ein verlorenes Handy nicht mehr aus.
> Viele Grüße, IT-Service-Desk

**Internal note in Zammad (#21020):**
> Ablauf:
> 1. Identität geprüft: Rückruf auf die Nummer aus dem HR-System, zusätzlich Kontrollfrage (Inventarnummer seines Laptops) korrekt beantwortet.
> 2. Entra Admin Center → Benutzer → Thomas Becker → Authentifizierungsmethoden: nur altes Microsoft Authenticator (iPhone 12) registriert.
> 3. Alte Authenticator-Registrierung gelöscht, „MFA-Sitzungen widerrufen" ausgeführt.
> 4. Temporary Access Pass erstellt (einmalig, 60 Minuten gültig), Code telefonisch durchgegeben, **nicht** per Mail oder Chat.
> 5. Benutzer hat sich mit dem TAP unter aka.ms/mysecurityinfo angemeldet und Authenticator auf dem neuen iPhone eingerichtet → Testanmeldung mit Nummernabgleich OK.
>
> Ursache: Authenticator-Konten sind an das Gerät gebunden, die iCloud-Wiederherstellung überträgt die MFA-Schlüssel nicht. Erwartetes Verhalten, kein Fehler.
> Empfehlung: zusätzlich FIDO2-Schlüssel/Passkey als zweite Methode registrieren.

## Prevention / follow-up
- KB article [KB-DE-04 Neues Handy: Authenticator umziehen](https://github.com/BigDougCed/07-it-knowledge-base/blob/main/de/KB-DE-04-authenticator-neues-handy.md): explains that users should move the app *before* wiping the old phone, or enable cloud backup in Authenticator.
- Every user should have **two** MFA methods.

## Lab reproduction
**Simulated.** Needs Microsoft 365 / Entra ID. The ticket was worked in Zammad (#21020) as a phone ticket. Planned in project 04: register Authenticator for a test user, delete the registration → user can't complete MFA; recover with a Temporary Access Pass at aka.ms/mysecurityinfo.
