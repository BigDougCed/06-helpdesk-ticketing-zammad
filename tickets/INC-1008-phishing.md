# INC-1008 – Phishing e-mail, link clicked

| Field | Value |
|---|---|
| Opened | 2026-12-08 10:22 via phone (Zammad #21021) |
| Requester | Sophie Krüger, Warehouse |
| Category | Security – Phishing |
| Priority | **P2**: security incident, a password may be compromised |
| SLA | Response 1 h / resolution 8 h: ✅ met (responded 10:25, resolved 10:27) |
| Group / agent | 1st-Level intake → **2nd-Level Systems** (routed automatically by the *Phishing fast lane* trigger) / Cedric |
| Time spent | 20 min |

## Symptom
> „Ich habe eine Mail von ‚DHL' bekommen, dass ein Paket nicht zugestellt werden kann. Ich habe auf den Link geklickt und mein Passwort eingegeben. Danach kam nur eine weiße Seite. War das schlimm?"

## Triage
Credentials entered on a fake page = **assume compromise**. Thanked her for calling immediately (people who report quickly must never be blamed).

## Containment (first 20 minutes)
1. **Reset password** + `Revoke-MgUserSignInSession` (kills all existing tokens).
2. Checked **sign-in logs** (last 24 h): one sign-in attempt from an IP in another country at 09:06 → **blocked by CA004** (outside EU) and would also have needed MFA (CA001). ✅ No successful foreign sign-in.
3. Checked her mailbox for attacker persistence: **inbox rules** (`Get-InboxRule -Mailbox sophie.krueger`), forwarding (`Get-Mailbox | fl ForwardingSmtpAddress`), new MFA methods → nothing suspicious.

## Investigation & cleanup
4. **Message trace**: the same e-mail went to 14 Northwind users.
5. Microsoft Defender › *Explorer* (Threat Explorer; or Content Search + `New-ComplianceSearchAction -Purge` without Defender P2) → **soft-deleted** the message from all 14 mailboxes.
6. Blocked the sender domain and the URL (*Tenant Allow/Block List*), submitted the mail to Microsoft as phishing.
7. Asked the other 13 recipients by short e-mail: "Did you click?" → nobody else did.

## Root cause
Convincing parcel-delivery phishing; the user entered her password. **MFA + Conditional Access prevented the account takeover.**

## Customer communication
**Customer's report (by phone):**
> „Ich habe eine Mail von ‚DHL' bekommen, dass ein Paket nicht zugestellt werden kann. Ich habe auf den Link geklickt und mein Passwort eingegeben. Danach kam nur eine weiße Seite. War das schlimm?"

**First response (thank her, act immediately, one clear instruction):**
> Guten Tag Frau Krüger,
> vielen Dank, dass Sie sich sofort gemeldet haben. Das war genau richtig! Ihr Anliegen ist unter der Ticketnummer #21021 mit hoher Priorität erfasst.
> Zur Sicherheit setze ich Ihr Kennwort jetzt sofort zurück. Sie werden dafür kurz abgemeldet. Ich rufe Sie gleich an und gebe Ihnen telefonisch ein vorläufiges Kennwort.
> Bitte klicken Sie bis dahin keine weiteren Links in dieser E-Mail an und löschen Sie sie noch nicht. Wir brauchen sie für die Prüfung.
> Viele Grüße, IT-Service-Desk

**Resolution (reassure, thank again, teach one thing):**
> Guten Tag Frau Krüger,
> gute Nachricht: Der Angreifer konnte sich nicht in Ihr Konto anmelden. Die Mehrfaktor-Anmeldung hat ihn gestoppt. Ihr Kennwort ist zurückgesetzt, und die E-Mail haben wir bei allen Kolleginnen und Kollegen entfernt.
> Nochmals danke, dass Sie sich so schnell gemeldet haben. Damit haben Sie dem ganzen Team geholfen.
> Erkennungsmerkmal für das nächste Mal: Der Link führte nicht zu dhl.de, sondern zu einer fremden Adresse. Wenn Sie mit der Maus über einen Link fahren (ohne zu klicken), sehen Sie unten im Fenster, wohin er wirklich führt.
> Viele Grüße, IT-Service-Desk

**Internal note in Zammad (#21021):**
> Sofortmaßnahmen (Eindämmung):
> 1. Kennwort zurückgesetzt + `Revoke-MgUserSignInSession` (alle bestehenden Sitzungen/Tokens beendet).
> 2. Anmeldeprotokolle (letzte 24 h): ein Anmeldeversuch von einer IP im Ausland um 09:06 → durch Conditional Access CA004 (außerhalb der EU) blockiert, MFA wäre ebenfalls erforderlich gewesen. Keine erfolgreiche Fremdanmeldung.
> 3. Postfach auf Persistenz geprüft: Posteingangsregeln (`Get-InboxRule -Mailbox sophie.krueger`), Weiterleitung (`ForwardingSmtpAddress`), neue MFA-Methoden → nichts Verdächtiges.
>
> Untersuchung und Bereinigung:
> 4. Nachrichtenverfolgung: dieselbe Mail ging an 14 Northwind-Benutzer.
> 5. Mail aus allen 14 Postfächern entfernt (Defender Threat Explorer / Inhaltssuche + Purge).
> 6. Absender-Domain und URL in der Tenant Allow/Block List gesperrt, Mail als Phishing an Microsoft gemeldet.
> 7. Die anderen 13 Empfänger kurz per Mail gefragt, ob sie geklickt haben → niemand.
>
> Ergebnis: MFA + Conditional Access haben die Kontoübernahme verhindert.

## Prevention / follow-up
- Short phishing awareness reminder to all staff (with this example, anonymised)
- "Report phishing" button in Outlook for all users
- Problem ticket: why did the mail pass the filter? → stricter anti-phishing policy (impersonation protection)
- KB article [KB-DE-05 Verdächtige E-Mail: was tun?](https://github.com/BigDougCed/07-it-knowledge-base/blob/main/de/KB-DE-05-verdaechtige-email.md)

## Lab reproduction
**Zammad automation: reproduced.** The ticket was created as P3 / 1st-Level / *Client – Outlook* on purpose. The **Phishing fast lane** trigger (title contains "phishing") immediately changed it to **2nd-Level Systems, P2 High, Security – Phishing**, and the priority-sync trigger set Zammad's built-in priority to **3 high**:

```text
Ticket #21021 | Phishing-Mail: Link geklickt und Passwort eingegeben
Gruppe: 2nd-Level Systems | Prio: 3 high | Level: p2 | Kategorie: security_phishing
```

![Trigger result](../screenshots/ticket-trigger.png)
![Full ticket](../screenshots/ticket-detail.png)

**Microsoft 365 part: simulated.** Password reset, session revocation, sign-in log review, inbox-rule check, message trace and purge need Microsoft 365. Planned in project 04: send a harmless "fake DHL" test mail to two lab users and practise each containment step on it.
