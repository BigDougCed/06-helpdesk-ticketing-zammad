# INC-1012 – C: drive full

| Field | Value |
|---|---|
| Opened | 2026-12-07 10:00 via phone (Zammad #21013) |
| Requester | Marek Nowak, Warehouse |
| Category | Client – Windows |
| Priority | **P3**: single user, PC slow but usable |
| SLA | Response 4 h / resolution 2 BD: ✅ met (responded 10:16, resolved 11:27) |
| Group / agent | 1st-Level Service Desk / Cedric |
| Time spent | 35 min |

## Symptom
> „Mein PC ist extrem langsam und Windows meldet ‚Wenig Speicherplatz'. Ich kann Excel-Dateien nicht mehr speichern."

## Troubleshooting
1. Quick Assist: C: 237 GB, **1.2 GB free**.
2. Found the large folders with `Get-ChildItem` sizes (or TreeSize Free from Company Portal):
   ```powershell
   Get-ChildItem C:\Users\marek.nowak -Directory | ForEach-Object {
     [pscustomobject]@{ Folder = $_.Name; GB = [math]::Round((Get-ChildItem $_.FullName -Recurse -File -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum / 1GB, 1) }
   } | Sort-Object GB -Descending
   ```
   → `Downloads` 96 GB (camera video exports of warehouse inspections), `OneDrive` 58 GB fully downloaded.
3. **OneDrive Files On-Demand** was off on this PC (installed before the Intune policy) → all OneDrive files stored locally.

## Resolution (with the user's agreement)
1. Turned on Files On-Demand, *Free up space* on the OneDrive root → +54 GB
2. Moved inspection videos to the Warehouse SharePoint/Teams library (team agreed), deleted local copies → +90 GB
3. Disk Cleanup incl. *Windows Update Cleanup* → +6 GB
4. Enabled **Storage Sense** (deletes Recycle Bin/temp after 30 days, makes unused OneDrive files online-only)
5. Result: **152 GB free**, PC responsive again. ✅

## Root cause
Local storage of large videos + OneDrive without Files On-Demand.

## Customer communication
**Customer's report (by phone):**
> „Mein PC ist extrem langsam und Windows meldet ‚Wenig Speicherplatz'. Ich kann Excel-Dateien nicht mehr speichern."

**First response:**
> Hallo Herr Nowak,
> vielen Dank für Ihren Anruf. Ihr Anliegen ist unter der Ticketnummer #21013 erfasst.
> Die Meldung „Wenig Speicherplatz" bedeutet, dass die Festplatte Ihres PCs fast voll ist. Deshalb ist er so langsam und kann keine Dateien mehr speichern.
> Damit Ihre aktuelle Arbeit nicht verloren geht: Speichern Sie wichtige Excel-Dateien bitte vorübergehend in Ihrem OneDrive oder auf dem Laufwerk des Lagers.
> Ich verbinde mich gleich per Fernwartung mit Ihrem PC, um nachzusehen, was den Platz belegt. Bevor ich etwas lösche, spreche ich das selbstverständlich mit Ihnen ab.
> Viele Grüße, IT-Service-Desk

**Asking permission before deleting the user's files:**
> Guten Tag Herr Nowak,
> ich habe die Ursache gefunden: In Ihrem Download-Ordner liegt eine sehr große Videodatei (inspection-video.mp4, ca. 20 GB). Sie belegt fast den ganzen freien Speicherplatz. Darf ich die Datei in die Teams-Ablage „Lager" verschieben und anschließend von Ihrem PC löschen? Dann ist sofort wieder genug Platz frei und Ihr PC läuft wieder normal.
> Viele Grüße, IT-Service-Desk

*Internal note:* Herr Nowak agreed by phone at 11:15.

**Resolution:**
> Guten Tag Herr Nowak,
> erledigt: Die Videodatei liegt jetzt in der Teams-Ablage „Lager" und ist für Ihr ganzes Team erreichbar. Auf Ihrem PC sind wieder über 22 GB frei. Er sollte jetzt wieder normal schnell sein, und Sie können Excel-Dateien wieder speichern.
> Damit das nicht wieder passiert, haben wir die automatische Speicheroptimierung eingeschaltet. Sie räumt temporäre Dateien und den Papierkorb regelmäßig auf.
> Tipp: Große Videos am besten direkt in Teams speichern statt im Download-Ordner.
> Viele Grüße, IT-Service-Desk

## Prevention / follow-up
- Intune Settings Catalog: Files On-Demand + Storage Sense for all devices (was only for new Autopilot devices) → change CHG-0011
- Proactive: compliance/report on devices with < 10 % free space

## Lab reproduction
**Partially reproduced** on NW-WS-001 (the OneDrive Files On-Demand part needs Microsoft 365 and follows in project 04):
- Broke it: filled the disk with a dummy "inspection video":
  `fsutil file createnew "$env:USERPROFILE\Downloads\inspection-video.mp4" <free space − 2 GB>`
- Diagnosed it: `Get-PSDrive C` → **2.43 GB free** of ~63 GB; folder sizes in the user profile → **Downloads 20 GB**, everything else < 1 GB
- Fixed it (after the user's agreement): deleted the file → **22.83 GB free**; turned on **Storage Sense** (Settings › System › Storage)

**Internal note in Zammad (#21013):**
> Fehleranalyse:
> 1. `Get-PSDrive C`: nur noch 2,43 GB frei von ca. 63 GB (60,49 GB belegt).
> 2. Ordnergrößen im Benutzerprofil: Downloads 20 GB, alle anderen Ordner unter 1 GB.
> 3. Größte Datei: `Downloads\inspection-video.mp4` (ca. 20 GB), Videodatei einer Lagerinspektion.
>
> Ursache: große Videodatei lokal im Download-Ordner, Festplatte fast voll.
> Geplante Maßnahme: nach Rücksprache mit dem Benutzer Datei in die Teams-Ablage „Lager" verschieben und lokal löschen, Speicheroptimierung aktivieren.

![Disk full](../screenshots/inc-1012-disk-full.png)
![Disk fixed and Storage Sense on](../screenshots/inc-1012-disk-fixed.png)
