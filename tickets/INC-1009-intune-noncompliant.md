# INC-1009 – "Device not compliant", no Outlook

| Field | Value |
|---|---|
| Opened | 2026-12-08 10:51 via phone (Zammad #21022) |
| Requester | Kwame Mensah, Accounting |
| Category | Endpoint – Intune |
| Priority | **P3**: single user, webmail from another device works |
| SLA | Response 4 h / resolution 2 BD: ✅ met (responded 10:53, status update 10:54, resolved 10:55*) |
| Group / agent | 2nd-Level M365 & Endpoint / Cedric |
| Time spent | 10 min (+ ~40 min waiting for encryption in the real scenario) |

## Symptom
> „Outlook und Teams sagen: ‚Sie können von hier aus nicht darauf zugreifen. Ihr Gerät erfüllt nicht die Anforderungen.' Gestern ging noch alles."

## Triage
Error text = Conditional Access **CA005 (require compliant device)**. Single user → P3.

## Troubleshooting
1. Intune › *Devices › NW-NB-002 › Device compliance* → `WIN-Compliance-Baseline`: **Require BitLocker: Not compliant**, everything else compliant.
2. Asked why: he got a **replacement SSD** from the vendor's warranty service yesterday, so the drive is new and unencrypted.
3. On the device: `manage-bde -status C:` → *Protection Off, Fully Decrypted*. BitLocker policy was pending because the device had not rebooted since.
4. Company Portal › *Check status* → sync; restarted → BitLocker started silently, recovery key escrowed to Entra (checked: new key ID under the device).
5. After encryption (~40 min), compliance re-evaluated → **Compliant** → Outlook and Teams work. ✅

## Root cause
New unencrypted disk after a hardware repair → compliance failed → Conditional Access blocked M365 access, as designed.

## Resolution
Triggered sync + reboot so the BitLocker policy applied; waited for compliance re-evaluation.

## Customer communication
**Customer's report (by phone):**
> „Outlook und Teams sagen: ‚Sie können von hier aus nicht darauf zugreifen. Ihr Gerät erfüllt nicht die Anforderungen.' Gestern ging noch alles."

**First response (acknowledge the frustration, explain without jargon, give a workaround):**
> Guten Tag Herr Mensah,
> vielen Dank für Ihren Anruf, Ihr Anliegen ist unter der Ticketnummer #21022 erfasst. Ich verstehe, dass das ärgerlich ist, wenn gestern noch alles funktioniert hat.
> Die Meldung bedeutet: Ihr Laptop erfüllt gerade eine unserer Sicherheitsvorgaben für den Zugriff auf Firmendaten nicht. Ihre Daten und Ihr Konto sind in Ordnung.
> Bis das behoben ist, können Sie Ihre E-Mails im Browser auf einem anderen Gerät oder auf Ihrem Diensthandy lesen.
> Ich prüfe jetzt, welche Vorgabe betroffen ist, und melde mich in Kürze wieder.
> Viele Grüße, IT-Service-Desk

**Status update (while encryption runs):**
> Guten Tag Herr Mensah,
> kurzes Update: Die Ursache ist gefunden. Bei der Reparatur gestern wurde eine neue Festplatte eingebaut, und diese ist noch nicht verschlüsselt. Ohne Verschlüsselung lässt unser System aus Sicherheitsgründen keinen Zugriff auf Firmendaten zu.
> Die Verschlüsselung läuft jetzt automatisch im Hintergrund und dauert etwa 40 Minuten. Sie können in der Zeit ganz normal weiterarbeiten, nur Outlook und Teams gehen erst danach wieder.
> Ich melde mich, sobald alles wieder funktioniert.
> Viele Grüße, IT-Service-Desk

**Resolution:**
> Guten Tag Herr Mensah,
> Outlook und Teams funktionieren wieder. Ihr Laptop ist jetzt verschlüsselt und erfüllt wieder alle Sicherheitsvorgaben.
> Eine kleine Bitte für die Zukunft: Wenn an Ihrem Laptop etwas repariert wird, melden Sie sich bitte kurz vorher bei uns. Dann bereiten wir alles vor und Sie können direkt danach weiterarbeiten.
> Viele Grüße, IT-Service-Desk

\* *In the lab the update and the resolution were sent back to back; in the real scenario they are about 40 minutes apart (encryption time).*

**Internal note in Zammad (#21022):**
> Fehleranalyse:
> 1. Fehlertext = Conditional Access CA005 (konformes Gerät erforderlich).
> 2. Intune → Geräte → NW-NB-002 → Gerätekonformität → WIN-Compliance-Baseline: „BitLocker erforderlich" = nicht konform, alles andere konform.
> 3. Rückfrage beim Benutzer: gestern neue SSD über den Garantieservice des Herstellers eingebaut → neue, unverschlüsselte Festplatte.
> 4. Am Gerät: `manage-bde -status C:` → Schutz aus, vollständig entschlüsselt. BitLocker-Richtlinie stand noch aus, da seit dem Tausch kein Neustart.
> 5. Unternehmensportal → Status überprüfen (Synchronisierung) + Neustart → BitLocker startet im Hintergrund, Wiederherstellungsschlüssel in Entra hinterlegt (neue Schlüssel-ID unter dem Gerät geprüft).
>
> Ursache: neue, unverschlüsselte Festplatte nach Hardware-Reparatur → Konformität fehlgeschlagen → Conditional Access blockiert M365-Zugriff (wie vorgesehen).

## Prevention / follow-up
- Hardware-repair checklist: after a disk replacement → reset/Autopilot or force BitLocker + sync before handing back
- Compliance grace period (1 day) is working as intended; documented in [project 05](https://github.com/BigDougCed/05-intune-endpoint-management)

## Lab reproduction
**Simulated.** Needs Intune and Conditional Access. The ticket was worked in Zammad (#21022) as a phone ticket. Planned in project 05: on the enrolled NW-WS-001 run `Disable-BitLocker C:` → after the next check-in the device becomes non-compliant → Microsoft 365 access is blocked by the compliant-device policy; re-enable BitLocker via policy + sync and watch compliance return.
