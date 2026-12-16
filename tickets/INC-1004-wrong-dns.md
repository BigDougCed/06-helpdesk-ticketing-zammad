# INC-1004 – Internet works, shares and intranet don't

| Field | Value |
|---|---|
| Opened | 2026-12-04 14:30 via portal (Zammad #21012)|
| Requester | Kwame Mensah, Accounting |
| Category | Network |
| Priority | **P3**: single user, colleagues' PCs work |
| SLA | ✅ response 14:35, resolved 15:20 |
| Group / agent | 1st-Level Service Desk / Cedric |
| Time spent | 60 min |

## Symptom
> „Google und YouTube gehen, aber Laufwerk A: ist rot durchgestrichen und das Intranet lädt nicht. Bei der Kollegin geht alles."

## Triage
Internet OK but internal names fail → classic **DNS** pattern. Only one PC → P3.

## Troubleshooting
1. Quick Assist session.
2. `ipconfig /all`: IP `10.10.10.134` (DHCP, OK), gateway OK, but **DNS servers: 8.8.8.8, 8.8.4.4** instead of `10.10.10.10`.
3. `nslookup nw-dc01.corp.northwind.internal` → `Non-existent domain` (Google DNS doesn't know our internal domain).
4. `ping 10.10.10.10` → OK, so the network path is fine and only name resolution fails.
5. Adapter properties: DNS set **manually**. He said a "YouTube tutorial to make the internet faster" told him to do it.

## Root cause
Manually configured public DNS servers override the DHCP option 006 → internal names (`nw-dc01`, `corp.northwind.internal`, intranet) can't be resolved.

**Resolution:**
> Guten Tag Herr Mensah,
> vielen Dank für Ihre Geduld. Die Ursache ist gefunden und behoben: An Ihrem PC war ein externer DNS-Server eingetragen. Dadurch hat Ihr PC zwar das Internet erreicht, aber unsere internen Server, also Laufwerk A: und das Intranet, nicht mehr gefunden.
> Wir haben die Einstellung wieder auf „automatisch" zurückgesetzt. Laufwerk A: und das Intranet sollten jetzt wieder funktionieren. Sie müssen nichts weiter tun.
> Eine kleine Bitte: Ändern Sie Netzwerkeinstellungen bitte nicht selbst, auch wenn eine Anleitung im Internet das empfiehlt. Wenn Ihnen das Internet langsam vorkommt, melden Sie sich gerne bei uns, wir schauen es uns gemeinsam an.
> Viele Grüße, Ihr IT-Service-Desk

Drive A: reconnects, intranet loads. ✅

## Customer communication
**Customer's report (via portal):**
> „Google und YouTube gehen, aber Laufwerk A: ist rot durchgestrichen und das Intranet lädt nicht. Bei der Kollegin geht alles."

**Resolution:**
> Guten Tag Herr Mensah,
> vielen Dank für Ihre Geduld. Die Ursache ist gefunden und behoben: An Ihrem PC war ein externer DNS-Server eingetragen. Dadurch hat Ihr PC zwar das Internet erreicht, aber unsere internen Server, also Laufwerk A: und das Intranet, nicht mehr gefunden.
> Wir haben die Einstellung wieder auf „automatisch" zurückgesetzt. Laufwerk A: und das Intranet sollten jetzt wieder funktionieren. Sie müssen nichts weiter tun.
> Eine kleine Bitte: Ändern Sie Netzwerkeinstellungen bitte nicht selbst, auch wenn eine Anleitung im Internet das empfiehlt. Wenn Ihnen das Internet langsam vorkommt, melden Sie sich gerne bei uns, wir schauen es uns gemeinsam an.
> Viele Grüße, Ihr IT-Service-Desk

## Prevention / follow-up
- Standard users shouldn't be able to change adapter settings → GPO `U_Control_Panel_Restrict` + "Prohibit access to properties of a LAN connection"; check that this user isn't a local admin (he was: removed, see `C_Local_Admins`).
- KB article [KB-DE-03 Netzlaufwerk nicht verbunden](https://github.com/BigDougCed/07-it-knowledge-base/blob/main/de/KB-DE-03-netzlaufwerk.md)

## Lab reproduction
✅ **Reproduced in full 2026-12-16**, now that the Northwind domain exists ([project 01](https://github.com/BigDougCed/01-homelab-build) / [project 02](https://github.com/BigDougCed/02-active-directory-gpo)).

| Step | Command (NW-WS-001, admin) | Result |
|---|---|---|
| Break | `Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 8.8.8.8, 8.8.4.4` | Same manual setting as in the ticket |
| "Internet works" | `Resolve-DnsName www.google.com` | Resolves (A and AAAA records) |
| Internal name | `nslookup nw-dc01.corp.northwind.internal` | *dns.google can't find …: Non-existent domain* |
| Network path | `ping 10.10.10.10` | Replies → network fine, only DNS is wrong |
| Share | `dir \\nw-dc01.corp.northwind.internal\Public` | *Cannot find path* → [screenshot](../screenshots/inc-1004-lab-broken.png) |
| Fix | `Set-DnsClientServerAddress … -ResetServerAddresses`, `ipconfig /flushdns` | DNS back to **10.10.10.10** from DHCP, nslookup answered by NW-DC01, share opens → [screenshot](../screenshots/inc-1004-lab-fixed.png) |

<details><summary>Earlier partial reproduction (2026-12-08, before the domain existed)</summary>

**Partially reproduced** on NW-WS-001 (the lab has no internal domain yet, so I reproduced the
"wrong DNS server" fault itself):
- Broke it: `Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.99.99.99`
- Diagnosed it: `ipconfig /all` (wrong DNS) → `Test-NetConnection 1.1.1.1 -Port 443` OK (network fine)
  → `Resolve-DnsName microsoft.com` fails → `Resolve-DnsName microsoft.com -Server 1.1.1.1` works (DNS server is the cause)
- Fixed it: `Set-DnsClientServerAddress -InterfaceAlias Ethernet -ResetServerAddresses`, `ipconfig /flushdns`

**Internal note in Zammad (#21012):**
> Fehleranalyse:
> 1. `ipconfig /all`: DNS-Server 10.99.99.99 (manuell eingetragen, falsch). IP und Gateway OK.
> 2. `Test-NetConnection 1.1.1.1 -Port 443`: erfolgreich → Netzwerk/Internet per IP funktioniert.
> 3. `Resolve-DnsName microsoft.com`: Timeout → Namensauflösung schlägt fehl.
> 4. `Resolve-DnsName microsoft.com -Server 1.1.1.1`: erfolgreich → Problem ist der eingetragene DNS-Server.
>
> Ursache: DNS-Server manuell gesetzt, überschreibt die automatische Einstellung (DHCP).
> Maßnahme: DNS auf automatisch zurücksetzen, DNS-Cache leeren.

![DNS broken](../screenshots/inc-1004-dns-broken.png)
![DNS fixed](../screenshots/inc-1004-dns-fixed.png)

Full reproduction with internal names (`nw-dc01`, file shares) follows once the domain is built in project 02.

</details>
