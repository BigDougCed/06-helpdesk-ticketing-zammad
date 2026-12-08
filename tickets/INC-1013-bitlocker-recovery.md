# INC-1013 – BitLocker recovery screen

| Field | Value |
|---|---|
| Opened | 2026-12-08 09:34 via phone (Zammad #21019) |
| Requester | Katrin Hoffmann, Managing Director |
| Category | Endpoint – BitLocker |
| Priority | **P2**: VIP, laptop unusable, board meeting at 09:00 |
| SLA | Response 1 h / resolution 8 h: ✅ met (responded 09:35, resolved 09:37) |
| Group / agent | 1st-Level Service Desk / Cedric |
| Time spent | 20 min |

## Symptom
> „Mein Laptop zeigt einen blauen Bildschirm und will einen BitLocker-Wiederherstellungsschlüssel. Was ist das? Ich habe in einer Stunde eine wichtige Sitzung."

## Triage
VIP + time pressure → P2. Calm explanation: the data is safe, this is a security feature, it takes 5 minutes.

## Steps
1. **Identity check** even for the managing director (a recovery key unlocks the whole disk): callback on her mobile number from the HR system.
2. She read me the **Key ID** (first 8 characters) shown on the recovery screen.
3. Intune › *Devices › NW-NB-001 › Recovery keys* (or Entra › Devices › BitLocker keys) → matched the Key ID → read her the **48-digit recovery key** in blocks of 6 digits.
4. Laptop booted normally. ✅
5. Asked what happened before: she accepted a **BIOS/firmware update** from the vendor's update tool yesterday evening → TPM measurements changed → BitLocker asked for recovery. Expected behaviour.

## Follow-up on the device (same day, remote)
- `manage-bde -protectors -get C:` → protectors OK
- Because the recovery key was disclosed by phone, **rotated the key**: Intune › device › *BitLocker key rotation* (new key escrowed automatically)

## Customer communication
**Customer's report (by phone):**
> „Mein Laptop zeigt einen blauen Bildschirm und will einen BitLocker-Wiederherstellungsschlüssel. Was ist das? Ich habe in einer Stunde eine wichtige Sitzung."

**First response (calm, and announcing the identity check):**
> Guten Tag Frau Hoffmann,
> keine Sorge: Ihre Daten sind sicher. Die Abfrage ist eine Schutzfunktion von Windows, und wir haben Sie in etwa 5 Minuten wieder arbeitsfähig. Ihr Anliegen ist unter der Ticketnummer #21019 erfasst.
> Da der Schlüssel Zugriff auf Ihre gesamte Festplatte gibt, rufe ich Sie zur Sicherheit gleich auf Ihrer hinterlegten Mobilnummer zurück. Halten Sie bitte den Laptop mit dem blauen Bildschirm bereit.
> Viele Grüße, IT-Service-Desk

**Resolution:**
> Guten Tag Frau Hoffmann,
> schön, dass Ihr Laptop wieder läuft, und viel Erfolg in Ihrer Sitzung!
> Kurz zur Erklärung: Die Abfrage kam durch das BIOS-Update von gestern Abend. Das ist eine normale Schutzfunktion, Ihre Daten waren jederzeit sicher. Da wir Ihnen den Schlüssel telefonisch durchgegeben haben, haben wir ihn zur Sicherheit anschließend erneuert.
> Künftig verteilen wir BIOS-Updates zentral und setzen BitLocker dabei vorher automatisch kurz aus, dann erscheint diese Abfrage nicht mehr.
> Viele Grüße, IT-Service-Desk

**Internal note in Zammad (#21019):**
> Ablauf:
> 1. Identitätsprüfung (auch bei der Geschäftsführung, da der Schlüssel die gesamte Festplatte entsperrt): Rückruf auf die Mobilnummer aus dem HR-System.
> 2. Frau Hoffmann hat die Schlüssel-ID (erste 8 Zeichen) vom Wiederherstellungsbildschirm vorgelesen.
> 3. Intune → Geräte → NW-NB-001 → Wiederherstellungsschlüssel: Schlüssel-ID abgeglichen, 48-stelligen Wiederherstellungsschlüssel telefonisch in 6er-Blöcken durchgegeben. **Schlüssel NICHT im Ticket dokumentiert.**
> 4. Laptop startet normal.
> 5. Ursache: gestern Abend BIOS-/Firmware-Update über das Hersteller-Tool installiert → TPM-Messwerte geändert → BitLocker verlangt Wiederherstellung (erwartetes Verhalten).
>
> Nacharbeit: `manage-bde -protectors -get C:` → Schutzvorrichtungen OK. Da der Schlüssel telefonisch weitergegeben wurde: BitLocker-Schlüsselrotation über Intune ausgelöst (neuer Schlüssel automatisch hinterlegt).

## Prevention / follow-up
- Problem ticket PRB-0005: firmware updates via Intune/Windows Update drivers only, with BitLocker suspend (`Suspend-BitLocker -RebootCount 1`) before the update; block the vendor's self-service update tool for standard users
- KB article [KB-EN-03 BitLocker recovery key lookup](https://github.com/BigDougCed/07-it-knowledge-base/blob/main/en/KB-EN-03-bitlocker-recovery.md)

## Lab reproduction
**Simulated.** BitLocker key escrow and rotation need Intune. The ticket was worked in Zammad (#21019) as a phone ticket. Planned in project 05: enable BitLocker on NW-WS-001 via Intune, shut the VM down, change its Secure Boot template in Hyper-V (VM settings › Security) → next boot shows the recovery screen → look up the key in Intune by Key ID, unlock, then rotate the key.
