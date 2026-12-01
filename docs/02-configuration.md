# 2 – Zammad configuration

Everything below is configured in **Admin** (German UI: **Verwaltung**). German menu names are in brackets.

## Business hours (Calendars › Kalender)
| Setting | Value |
|---|---|
| Name | `Northwind business hours` (default calendar) |
| Time zone | Europe/Berlin |
| Hours | Mon–Fri 07:00–17:00 |
| Holidays | Germany |

SLA timers only run inside these hours.

## Groups (Groups › Gruppen)
| Group | Handles |
|---|---|
| `1st-Level Service Desk` | Every new ticket lands here: intake, triage, standard fixes |
| `2nd-Level Systems` | AD, servers, network, printing infrastructure |
| `2nd-Level M365 & Endpoint` | Entra ID, Exchange Online, Intune |
| `Requests` | Onboarding, offboarding, software and hardware requests |

## Agents (Users › Benutzer)
Group access is set per user (built-in role *Agent*):

| Agent | Groups (full access) |
|---|---|
| Me (Admin) | All four groups |
| Lena Vogel (fictional colleague) | 1st-Level Service Desk, Requests |
| Tom Becker (fictional colleague) | 2nd-Level Systems, 2nd-Level M365 & Endpoint |

## Custom ticket fields (System › Objects › Objekte › Ticket)
| Name | Display | Format | Values (key → display) |
|---|---|---|---|
| `priority_level` | Priority level | Single selection (Einfachauswahl) | `p1` P1 Critical · `p2` P2 High · `p3` P3 Normal · `p4` P4 Low |
| `impact` | Impact | Single selection | `company` Company · `department` Department · `single_user` Single user |
| `ticket_category` | Category | Single selection | see list below |

**Why a custom priority field?** Zammad has only three built-in priorities (low, normal, high); a service desk needs four. Triggers keep the built-in priority in sync (see below).

**Why a flat category list instead of a tree?** Same reporting value, quicker for agents to pick, and simpler to maintain.

| Key | Display |
|---|---|
| `identity_lockout` | Identity – Lockout |
| `identity_password` | Identity – Password |
| `identity_mfa` | Identity – MFA |
| `access_fileshare` | Access – File share |
| `client_windows` | Client – Windows |
| `client_outlook` | Client – Outlook |
| `client_teams` | Client – Teams |
| `network` | Network |
| `printing` | Printing |
| `endpoint_intune` | Endpoint – Intune |
| `endpoint_bitlocker` | Endpoint – BitLocker |
| `security_phishing` | Security – Phishing |
| `request_joiner` | Request – Joiner |
| `request_leaver` | Request – Leaver |
| `request_software` | Request – Software |
| `meeting_room` | Meeting room |

After adding fields: apply the pending changes on the Objects page (or `docker compose restart`), then check that the fields appear on a new ticket.

*Optional next step:* make the three fields mandatory for agents with a **Core Workflow** (Verwaltung › Core Workflows).

## SLAs (SLAs)
One SLA per priority level, calendar *Northwind business hours*:

| SLA | Condition | First response | Update | Solution |
|---|---|---|---|---|
| `SLA-P1` | Priority level = P1 Critical | 15 min | 30 min | 4 h |
| `SLA-P2` | Priority level = P2 High | 1 h | 2 h | 8 h |
| `SLA-P3` | Priority level = P3 Normal | 4 h | 8 h | 20 h (2 business days) |
| `SLA-P4` | Priority level = P4 Low | 8 h | – | 50 h (5 business days) |

## Triggers (Trigger)
| Trigger | Condition | Action |
|---|---|---|
| `Sync priority P1/P2` | Priority level is P1 Critical or P2 High | Priority → 3 high |
| `Sync priority P3` | Priority level is P3 Normal | Priority → 2 normal |
| `Sync priority P4` | Priority level is P4 Low | Priority → 1 low |
| `Phishing fast lane` | Title contains `phishing` | Priority level → P2 High · Category → Security – Phishing · Group → 2nd-Level Systems |

**Not set up yet (needs an e-mail channel):** an auto-reply with the ticket number on new tickets, and a P1 alert to all agents. Both are the next improvement once a test mailbox from [project 04](https://github.com/BigDougCed/04-m365-entra-id) is connected.

## Macros (Macros › Makros)
| Macro | Actions |
|---|---|
| `Waiting for customer` | State → pending reminder, +2 days |
| `Resolved – waiting for confirmation` | State → pending close, +3 days |
| `Escalate to 2nd level` | Group → 2nd-Level Systems · Owner → none |
| `Password reset done` | Category → Identity – Password · State → closed |

## Text modules (Text modules › Textbausteine)
Type `::` plus the keyword in a reply: `::hallo`, `::rueckfrage`, `::fernwartung`, `::geloest`, `::passwort`.
Texts: [templates/communication-de-en.md](../templates/communication-de-en.md).

## Test
Create a ticket titled "Test phishing email". Expected: it moves to 2nd-Level Systems, gets P2 High (built-in priority 3 high) and shows the SLA-P2 countdown.

📸 `screenshots/groups.png`, `screenshots/sla.png`, `screenshots/triggers.png`, `screenshots/macro.png`
