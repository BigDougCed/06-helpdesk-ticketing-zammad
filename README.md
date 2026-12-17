<p align="center"><img src="assets/banner.svg" alt="Help Desk Ticketing" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Zammad-E16E2C?style=flat-square" alt="Zammad"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/ITIL_4-4B2C83?style=flat-square" alt="ITIL 4"> <img src="https://img.shields.io/badge/Deutsch-000000?style=flat-square" alt="Deutsch"> <img src="https://img.shields.io/badge/English-012169?style=flat-square" alt="English"></p>

> [!NOTE]
> **Kurzfassung (DE):** Aufbau eines Service Desks mit dem Open-Source-Ticketsystem **Zammad** (Docker) für die fiktive *Northwind Handel GmbH*: Gruppen, Rollen, Prioritäten P1–P4 mit **SLAs**, Makros, Textbausteine und Eskalationsregeln nach ITIL. Dazu **15 vollständig dokumentierte Tickets**, von Kontosperre über Phishing bis BitLocker-Wiederherstellung, jeweils mit Analyse, Lösung, Kundenkommunikation (Deutsch) und Präventionsmaßnahme. Alle 15 Tickets wurden in Zammad bearbeitet; 4 davon habe ich im Lab nachgestellt, die übrigen folgen in den Projekten 02, 04 und 05.

## Goals
- Run a realistic 1st/2nd-level service desk: intake → triage → troubleshooting → resolution → documentation
- Measure work against **SLAs** and escalate in a structured way
- Write clear tickets that a colleague (or auditor) can follow without asking me

## Setup
| Component | Value |
|---|---|
| Ticket system | Zammad 7.3 (official Docker Compose stack, 10 containers) on Docker Desktop, Windows 11 laptop |
| URL | `http://127.0.0.1:8080` (only nginx exposed; database and search stay internal) |
| Channels | Phone (logged as *Eingehender Anruf*), customer portal. E-mail channel: not set up yet |
| Groups | `1st-Level Service Desk`, `2nd-Level Systems`, `2nd-Level M365 & Endpoint`, `Requests` |
| Agents | Me (admin) + two fictional colleagues: Lena Vogel (1st level, requests), Tom Becker (2nd level) |
| Business hours | Mon–Fri 07:00–17:00 (Europe/Berlin), German public holidays |
| Custom fields | Priority level P1–P4, Impact, Category (16 values) |
| Automation | 4 triggers (priority sync, phishing fast lane), 4 macros, 5 text modules |

![Zammad containers](screenshots/docker-ps.png)

Install and configuration steps: [docs/01-setup.md](docs/01-setup.md) · [docs/02-configuration.md](docs/02-configuration.md)

## Ticket flow
```mermaid
flowchart LR
    U(["User: phone · e-mail · portal"]) --> I["1st level<br/>intake & triage"]
    I --> P{"Priority<br/>impact × urgency"}
    P -->|"standard fix"| R["Resolve & document"]
    P -->|"needs admin rights<br/>or > 30 min"| L2["2nd level<br/>Systems · M365 & Endpoint"]
    P -->|"P1: many users"| MI["Major incident<br/>IM + tech lead"]
    L2 --> R
    L2 -->|"vendor / provider"| L3["3rd level / vendor"] --> R
    MI --> R
    R --> C["Customer confirms<br/>or auto-close after 3 days"] --> KB["KB article /<br/>problem ticket"]
    classDef box fill:#0B1F3A,stroke:#5FB3FF,color:#fff
    class I,L2,L3,R,C,KB box
    style MI fill:#B42318,stroke:#F04438,color:#fff
```

## Priorities & SLAs
| Priority | Definition | Example | First response | Resolution |
|---|---|---|---|---|
| **P1 – Critical** | Many users or a business-critical service down, no workaround | E-mail down for everyone, DC unreachable | 15 min | 4 h |
| **P2 – High** | One department or a VIP blocked, or security incident | Warehouse printer down, phishing clicked | 1 h | 8 h |
| **P3 – Normal** | One user affected, workaround possible | Outlook profile broken, account locked | 4 h | 2 business days |
| **P4 – Low** | Request, question, planned change | New hire, software request | 8 h | 5 business days |

Priority = **impact × urgency**; details and the escalation path are in [docs/03-sla-escalation.md](docs/03-sla-escalation.md).

## The 15 tickets
All 15 were worked in Zammad between 3 and 8 December 2026: first response, internal troubleshooting note, resolution message to the user, SLA check.

| # | Ticket | Zammad | Prio | Lab status | Skills |
|---|---|---|---|---|---|
| 01 | [INC-1001 Account locked every morning](tickets/INC-1001-account-locked.md) | #21011 | P3 | ✅ **Reproduced** | AD lockout source, event 4740 |
| 02 | [INC-1002 Outlook crashes on start](tickets/INC-1002-outlook-profile.md) | #21015 | P3 | Simulated → project 04 | Workaround first, safe mode, new profile |
| 03 | [INC-1003 Warehouse printer queue stuck](tickets/INC-1003-printer-spooler.md) | #21014 | P2 | ✅ **Reproduced** | Print spooler, locked spool file |
| 04 | [INC-1004 Internet works, shares and intranet don't](tickets/INC-1004-wrong-dns.md) | #21012 | P3 | ✅ **Reproduced** | DNS, layered troubleshooting |
| 05 | [INC-1005 Drive S: missing for new colleague](tickets/INC-1005-drive-mapping.md) | #21016 | P3 | ✅ **Reproduced** (CSV part → project 03) | AGDLP, Kerberos token, sign-out |
| 06 | [REQ-1006 New hire: Leyla Yılmaz (Sales)](tickets/REQ-1006-onboarding.md) | #21023 | P4 | ✅ **AD part reproduced**, M365/Intune → projects 04–05 | Approval, onboarding checklist |
| 07 | [INC-1007 New phone, Authenticator gone](tickets/INC-1007-mfa-new-phone.md) | #21020 | P3 | Simulated → project 04 | Identity check, TAP, MFA |
| 08 | [INC-1008 Phishing e-mail, link clicked](tickets/INC-1008-phishing.md) | #21021 | P2 | ✅ **Trigger reproduced**, M365 part → project 04 | Containment, no-blame communication |
| 09 | [INC-1009 "Device not compliant", no Outlook](tickets/INC-1009-intune-noncompliant.md) | #21022 | P3 | Simulated → project 05 | Compliance, BitLocker, status updates |
| 10 | [REQ-1010 Software request: PDF editor](tickets/REQ-1010-software-request.md) | #21024 | P4 | Simulated → project 05 | Clarify need, approval, Company Portal |
| 11 | [INC-1011 No sound in Teams meetings](tickets/INC-1011-teams-audio.md) | #21018 | P3 | Simulated → project 04 | Audio devices, mic privacy setting |
| 12 | [INC-1012 C: drive full](tickets/INC-1012-disk-full.md) | #21013 | P3 | ✅ **Partially reproduced** | Ask before deleting, Storage Sense |
| 13 | [INC-1013 BitLocker recovery screen](tickets/INC-1013-bitlocker-recovery.md) | #21019 | P2 | Simulated → project 05 | VIP, identity check, key rotation |
| 14 | [REQ-1014 Leaver: René Lefèvre](tickets/REQ-1014-offboarding.md) | #21025 | P4 | ✅ **AD part reproduced**, M365/Intune → projects 04–05 | Offboarding timing, shared secrets |
| 15 | [INC-1015 Projector: no signal, meeting in 10 min](tickets/INC-1015-projector.md) | #21017 | P2 | Simulated (hardware) | On-site, fastest checks first |

> ℹ️ All tickets are **lab scenarios** for the fictional Northwind company: no real customer data. *Simulated* means the ticket was worked in Zammad, but the fault itself can only be reproduced once the domain, Microsoft 365 or Intune is built in the linked project; each ticket's *Lab reproduction* section says exactly what was and wasn't done.

Each ticket follows the same [template](templates/ticket-template.md): symptoms → triage → troubleshooting → root cause → resolution → communication → prevention → **lab reproduction**.

## Communication templates
[`templates/communication-de-en.md`](templates/communication-de-en.md) has text modules in German and English for first response, asking for information, resolution, closing, and major-incident status updates.

## Lab evidence
| What | Screenshot |
|---|---|
| Groups | ![Groups](screenshots/groups.png) |
| SLAs P1–P4 | ![SLAs](screenshots/sla.png) |
| Triggers | ![Triggers](screenshots/triggers.png) |
| Phishing trigger in action (INC-1008: P3 → P2, rerouted to 2nd level) | ![Trigger result](screenshots/ticket-trigger.png) |
| Macro "Resolved – waiting for confirmation" | ![Macro](screenshots/macro.png) |
| A full ticket: first response, internal note, resolution | ![Ticket detail](screenshots/ticket-detail.png) |
| Customer portal view | ![Customer portal](screenshots/customer-portal.png) |
| Ticket overview | ![Dashboard](screenshots/dashboard.png) |

## What I learned running it
- **Internal vs. public:** Zammad keeps the visibility of the last message, so a resolution typed after an internal note stays internal unless you switch it. I now check the lock before every customer message.
- **Re-read before sending:** one reply went out with an unfilled `[Uhrzeit]` placeholder (INC-1002); another mentioned a meeting time that had already passed (INC-1011). Both corrected and noted in the tickets.
- **Trigger order matters:** Zammad runs triggers alphabetically, so *Phishing fast lane* sets P2 before *Sync priority* maps it to the built-in priority.
- **Group access is per agent:** the *Requests* group existed but my own account had no access to it, so it didn't appear when creating tickets.

## Skills shown
ITIL incident/request management · SLAs & escalation · Zammad administration (groups, agents, custom fields, SLAs, triggers, macros, text modules) · Docker Compose · structured troubleshooting · customer communication in German and English · documentation

---

<p align="center"><sub><a href="https://github.com/BigDougCed/05-intune-endpoint-management">05 Intune</a> &nbsp;·&nbsp; <a href="https://github.com/BigDougCed">Portfolio</a> &nbsp;·&nbsp; <a href="https://github.com/BigDougCed/07-it-knowledge-base">07 Knowledge base</a></sub></p>
