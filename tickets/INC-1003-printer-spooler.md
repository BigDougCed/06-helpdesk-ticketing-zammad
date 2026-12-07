# INC-1003 – Warehouse printer queue stuck

| Field | Value |
|---|---|
| Opened | 2026-12-07 11:41 via phone (Zammad #21014) |
| Requester | Marek Nowak, Warehouse lead |
| Category | Printing |
| Priority | **P2**: whole department can't print delivery notes, trucks are waiting |
| SLA | Response 1 h / resolution 8 h: ✅ met (responded 11:44, resolved 12:09) |
| Group / agent | 1st-Level Service Desk / Cedric |
| Time spent | 30 min |

## Symptom
> „Im Lager druckt gar nichts mehr. Die Lieferscheine hängen alle in der Warteschlange, der LKW wartet!"

## Triage
Department-wide, business impact (deliveries) → **P2**. First question: is the printer itself OK? Marek checked the display: "Ready", paper and toner OK, test page from the printer menu works → hardware fine, problem is the queue.

## Troubleshooting
1. Print Management on NW-DC01 (print server): queue `LAGER-MFP01` shows 23 jobs, first job "Error – Printing", 0 of 48 pages, 180 MB.
2. Pinged the printer IP: OK. Opened the web interface: OK → network fine.
3. Deleting the first job from the GUI hung in "Deleting".
4. Restarted the spooler and cleared the stuck spool files:
   ```powershell
   Stop-Service Spooler -Force
   Get-ChildItem C:\Windows\System32\spool\PRINTERS\* | Remove-Item -Force
   Start-Service Spooler
   ```
5. Asked the warehouse to resend delivery notes → printed within seconds.

## Root cause
A 48-page PDF with high-resolution scans (180 MB spool file) failed in the driver and blocked the queue. All jobs behind it waited.

## Resolution
Spooler restart + spool folder cleanup; the user re-printed the large PDF with *Print as image* off and fewer pages at a time.

## Customer communication
**Customer's report (by phone):**
> „Im Lager druckt gar nichts mehr. Die Lieferscheine hängen alle in der Warteschlange, der LKW wartet!"

**First response (3 minutes later, with a workaround and one diagnostic question):**
> Guten Tag Herr Nowak,
> vielen Dank für Ihren Anruf. Ihr Anliegen ist unter der Ticketnummer #21014 mit hoher Priorität erfasst, ich kümmere mich jetzt sofort darum.
> Damit der LKW nicht länger warten muss: Bitte drucken Sie die dringendsten Lieferscheine vorübergehend am Drucker im Büro aus.
> Eine kurze Frage: Zeigt das Display des Lagerdruckers „Bereit" an, und sind Papier und Toner in Ordnung?
> Ich melde mich spätestens in 15 Minuten wieder bei Ihnen.
> Viele Grüße, IT-Service-Desk

*Internal note:* Display shows "Ready", paper and toner OK, test page from the printer menu works → hardware fine, the problem is the queue.

**Resolution:**
> Guten Tag Herr Nowak,
> der Lagerdrucker druckt wieder. Ursache war ein hängender Druckauftrag, der die ganze Warteschlange blockiert hat. Alle Aufträge dahinter mussten warten.
> Wir haben die Warteschlange geleert und den Druckdienst neu gestartet. Bitte drucken Sie die noch fehlenden Lieferscheine einfach erneut aus. Sie sollten jetzt innerhalb weniger Sekunden herauskommen.
> Tipp: Sehr große PDF-Dateien (z. B. viele eingescannte Seiten) am besten in kleineren Teilen drucken.
> Vielen Dank für Ihre Geduld, und gute Fahrt für den LKW!
> Viele Grüße, IT-Service-Desk

## Prevention / follow-up
- Problem ticket PRB-0003: update the printer driver to the vendor's current PCL6 version; enable *"Print directly to printer"* off / *"Start printing after last page is spooled"* on.
- KB article [KB-EN-02 Clearing a stuck print queue](https://github.com/BigDougCed/07-it-knowledge-base/blob/main/en/KB-EN-02-stuck-print-queue.md)

## Lab reproduction
**Reproduced** on NW-WS-001 (local print queue instead of the print server on NW-DC01, which isn't built yet):
- Built a fake warehouse printer pointing to a non-existent IP and sent 5 "delivery notes":
  ```powershell
  Add-PrinterPort -Name "IP_10.10.10.50" -PrinterHostAddress "10.10.10.50"
  Add-Printer -Name "LAGER-MFP01" -DriverName "Microsoft Print To PDF" -PortName "IP_10.10.10.50"
  1..5 | ForEach-Object { "Lieferschein $_" | Out-Printer -Name "LAGER-MFP01" }
  ```
- Diagnosed it: `Get-PrintJob -PrinterName LAGER-MFP01` → **5 jobs**; job 2 stuck in **Printing**, jobs 3–6 waiting (**Normal**).
- Fixed it: stopped the spooler, cleared `C:\Windows\System32\spool\PRINTERS`, started the spooler → queue empty.
- **What didn't go to plan:** one `.TMP` spool file was still locked by another process (**PrintIsolationHost**, which runs printer drivers). After ending that process the folder emptied. Removing the test port afterwards also failed at first ("port is in use") until the printer was gone and the spooler restarted.

**Internal note in Zammad (#21014):**
> Fehleranalyse Warteschlange LAGER-MFP01:
> 1. `Get-PrintJob -PrinterName LAGER-MFP01`: 5 Aufträge in der Warteschlange.
> 2. Erster Auftrag (ID 2) hängt im Status „Printing" (Drucken), die 4 Aufträge dahinter warten („Normal").
> 3. Drucker selbst laut Benutzer bereit (Display „Bereit", Testseite OK).
>
> Ursache: ein hängender Druckauftrag blockiert die gesamte Warteschlange.
> Maßnahme: Druckwarteschlange (Spooler) neu starten, hängende Spool-Dateien löschen, Benutzer bitten, die Lieferscheine erneut zu drucken.

![Queue stuck](../screenshots/inc-1003-queue-stuck.png)
![Queue cleared](../screenshots/inc-1003-queue-cleared.png)
