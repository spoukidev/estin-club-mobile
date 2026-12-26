# ESTIN Student Survey Findings (`n = 42`) & `US-36` Team Finder

> Summary of the anonymous Google Forms survey run with ESTIN Béjaïa students (1CP–3CS, updated **26 Dec 2026**). No personal respondent emails or identifying raw rows are stored in this public repo.

## Key Metrics (`n = 42`)

- **Overall interest in ClubHub:** **`4.26 / 5`** (`73.8%` rated 4–5; 1 response at 2/5, 0 at 1/5)
- **Year distribution:** 1CP `38.1%` (16) · 1CS `28.6%` (12) · 3CS `19.0%` (8) · 2CS `9.5%` (4) · 2CP `4.8%` (2)
- **Club involvement:** **`73.8%`** club members (`40.5%` active, `33.3%` bureau/organizers)
- **SUS (online form):** **`65.1 / 100`** (19 complete 10-item responses) · `64.6 / 100` item-level aggregate (`n = 19–23`) — to be complemented by moderated Android think-aloud sessions

## Top Pain Points

1. No centralized weekly calendar — **`50.0%`** (21/42)
2. Unknown spots left — **`40.5%`** (17/42)
3. Scattered announcements (Instagram `83.3%`, Email `81.0%`) — **`35.7%`** (15/42)
4. Hard to cancel or find confirmation — **`21.4%`** (9/42)
5. Long/repetitive sign-up forms — **`19.0%`** (8/42)

## Feature Ranking (Q7, /5)

| Rank | Feature | Avg | Useful + Essential (4–5) |
|:---:|---|:---:|:---:|
| 1 | 1-click sign-up with `@estin.dz` | **4.29** | **88.1%** (37/42) |
| 2 | Exportable participation history (CV) | **4.10** | **73.8%** (31/42) |
| 3 | Centralized catalog w/ filters & spots | **4.02** | **83.3%** (35/42) |
| 4 | 1-click cancellation | **3.98** | **73.8%** (31/42) |
| 5 | Weekly/monthly calendar | **3.95** | **78.6%** (33/42) |
| 6 | Follow favorite clubs & reminders | **3.79** | **71.4%** (30/42) |
| 7 | Mobile QR ticket for check-in | **3.55** | **54.8%** (23/42) |

## New Backlog Features Surfaced by Students (Q24)

1. **`US-34` — Online / Hybrid Links:** *"Links to attend the events online"* (1CP, active member)
2. **`US-35` — Excursion Pricing Upfront:** *"When there is excursions we'd like to see a price if it exits from the beginning"* (1CS, active member)
3. **`US-36` — Team Finder (`MOB-US-15`):**
   > *"I haven't tried the demo version yet, but I think it will be better if you add something to solve the problem of \"I want to participate but I didn't find a team\""* — **1CS, club organizer / bureau member** (25 Dec 2026)

### `US-36` Mobile Screens & Acceptance Criteria

Designed in Figma on **`Page 03`** ([open Figma](https://www.figma.com/design/L2z5ab5Xzm7IBbbj5Ksoxy)):
- **`S-33` Team Finder Board** (`/activities/:id/teams`) — `Open teams` / `Solo looking` tabs, skill filters (`AI/ML`, `Dev`, `Design`, `Pitch`), `Request to join`
- **`S-34` Post Team Listing** (`/activities/:id/teams/new`) — `I need a team` / `I have a team` mode, skill chips (up to 3), pitch, team size, privacy-safe contact banner (*revealed only after mutual match*)
- **`S-35` My Team & Requests** (`/activities/:id/teams/me`) — confirmed team roster, incoming requests w/ `Accept` / `Decline`, `Confirm team & lock roster`
