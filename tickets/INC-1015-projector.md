# INC-1015 – Projector: no signal, meeting in 10 minutes

| Field | Value |
|---|---|
| Opened | 2026-12-07 14:53 via phone (Zammad #21017) |
| Requester | Anna Schmidt, Sales lead |
| Category | Meeting room |
| Priority | **P2**: customer presentation at 10:00, external visitors waiting |
| SLA | Response 1 h / resolution 8 h: ✅ met (responded 14:54, resolved 14:55, on site before the visitors arrived) |
| Group / agent | 1st-Level Service Desk / Cedric (on-site) |
| Time spent | 20 min |

## Symptom
> „Der Beamer im Besprechungsraum zeigt ‚Kein Signal'. Der Kunde kommt in zehn Minuten!"

## Triage
Time-critical external meeting → went **on site** immediately instead of troubleshooting by phone.

## Steps (in this order, fastest checks first)
1. Projector input source → was on *HDMI 2*, cable in *HDMI 1* → switched → still no signal.
2. **Win + P** on the laptop → was set to *PC screen only* (after last use at home with a monitor) → *Duplicate* → image appears, but flickering.
3. Flickering → cable goes through a USB-C-to-HDMI adapter. Swapped to the spare adapter from the meeting-room kit → stable image. ✅
4. Resolution: set the laptop to 1920×1080 (projector native), *Duplicate*; audio through HDMI checked for the customer video.
5. Done at 09:57, before the visitors arrived.

## Root cause
Wrong display mode on the laptop + a faulty USB-C adapter.

## Resolution
Display mode Duplicate, adapter replaced, faulty adapter labelled "defekt" and removed.

## Customer communication
**Customer's report (by phone):**
> „Der Beamer im Besprechungsraum zeigt ‚Kein Signal'. Der Kunde kommt in zehn Minuten!"

**First response (short, because she's under time pressure):**
> Guten Tag Frau Schmidt,
> ich bin in 2 Minuten bei Ihnen im Besprechungsraum. Ihr Anliegen ist unter der Ticketnummer #21017 erfasst.
> Viele Grüße, IT-Service-Desk

**Resolution (after the fix on site):**
> Guten Tag Frau Schmidt,
> viel Erfolg bei Ihrem Kundentermin! Kurz zur Info: Ihr Laptop war auf „Nur PC-Bildschirm" eingestellt, und der USB-C-Adapter im Raum war defekt. Ein Ersatzadapter liegt jetzt im Raum.
> Tipp für das nächste Mal: Mit der Tastenkombination Windows + P können Sie die Anzeige jederzeit selbst auf „Duplizieren" stellen.
> Viele Grüße, IT-Service-Desk

**Internal note in Zammad (#21017):**
> Vor Ort, schnellste Prüfungen zuerst:
> 1. Eingang am Beamer stand auf HDMI 2, Kabel steckt in HDMI 1 → umgeschaltet → weiterhin kein Signal.
> 2. Windows + P am Laptop: „Nur PC-Bildschirm" (zuletzt zu Hause mit Monitor genutzt) → „Duplizieren" → Bild da, aber flackert.
> 3. Flackern → USB-C-auf-HDMI-Adapter getauscht (Ersatz aus dem Raumkoffer) → Bild stabil.
> 4. Auflösung auf 1920×1080 (native Auflösung des Beamers), Ton über HDMI für das Kundenvideo geprüft.
>
> Ursache: falscher Anzeigemodus am Laptop + defekter USB-C-Adapter. Defekten Adapter als „defekt" beschriftet und entfernt. Erledigt vor Eintreffen der Besucher.

## Prevention / follow-up
- Meeting-room kit check every Monday (adapters, batteries of the presenter, HDMI cable)
- Laminated quick guide on the table: "Präsentieren in 3 Schritten" → KB article [KB-DE-07 Beamer / Bildschirm verbinden](https://github.com/BigDougCed/07-it-knowledge-base/blob/main/de/KB-DE-07-beamer-verbinden.md)
- Background: I did this regularly for events with up to 150 participants at Hochschule Schmalkalden

## Lab reproduction
**Simulated.** Hardware problem, not reproducible in a VM. The ticket was worked in Zammad (#21017) as a phone ticket with an on-site visit. The display-mode part can be shown on any laptop with an external monitor and **Win + P**.
